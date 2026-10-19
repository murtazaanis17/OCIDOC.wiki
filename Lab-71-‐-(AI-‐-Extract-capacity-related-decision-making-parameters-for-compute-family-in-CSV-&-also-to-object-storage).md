**objective -** In this lab, we will use a Python script executed directly within the OCI Cloud Shell / Code Editor to extract compartment-level compute capacity and resource parameters. The script exports this data into a CSV file and automatically uploads it to an OCI Object Storage bucket. Below is the step-by-step implementation guide.


Step 1 - Prepare the prompt and generate the script

```
import oci
import csv
import logging
import sys
from datetime import datetime
from typing import List, Dict, Any

# ---------------------------------------------------------
# Configuration Variables - Update these before running
# ---------------------------------------------------------
PARENT_COMPARTMENT_ID = "ocid1.compartment.oc1..xxxxxx"
BUCKET_NAME = "compute-inventory-bucket"
NAMESPACE = "your_object_storage_namespace"

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[logging.StreamHandler(sys.stdout)]
)

def get_oci_clients() -> tuple:
    """Initialize and return OCI clients, falling back to Instance Principals if needed."""
    try:
        logging.info("Attempting to authenticate using local OCI config file...")
        config = oci.config.from_file()
        identity_client = oci.identity.IdentityClient(config)
        compute_client = oci.core.ComputeClient(config)
        network_client = oci.core.VirtualNetworkClient(config)
        os_client = oci.object_storage.ObjectStorageClient(config)
        return identity_client, compute_client, network_client, os_client
    except oci.exceptions.ConfigFileNotFound:
        logging.info("Config file not found. Falling back to Instance Principals...")
        try:
            signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
            identity_client = oci.identity.IdentityClient(config={}, signer=signer)
            compute_client = oci.core.ComputeClient(config={}, signer=signer)
            network_client = oci.core.VirtualNetworkClient(config={}, signer=signer)
            os_client = oci.object_storage.ObjectStorageClient(config={}, signer=signer)
            return identity_client, compute_client, network_client, os_client
        except Exception as e:
            logging.error(f"Failed to authenticate via Instance Principals: {e}")
            sys.exit(1)

def get_all_compartments(identity_client: oci.identity.IdentityClient, parent_id: str) -> List[oci.identity.models.Compartment]:
    """Retrieve the parent compartment and all nested child compartments."""
    logging.info(f"Fetching compartment hierarchy for parent: {parent_id}")
    compartments = []
    try:
        # Fetch the parent compartment itself
        parent_comp = identity_client.get_compartment(parent_id).data
        if parent_comp.lifecycle_state == 'ACTIVE':
            compartments.append(parent_comp)

        # Fetch all child compartments in the subtree
        response = oci.pagination.list_call_get_all_results(
            identity_client.list_compartments,
            compartment_id=parent_id,
            compartment_id_in_subtree=True,
            access_level="ACCESSIBLE"
        )
        
        for comp in response.data:
            if comp.lifecycle_state == 'ACTIVE':
                compartments.append(comp)
                
        logging.info(f"Discovered {len(compartments)} active compartments.")
        return compartments
    except oci.exceptions.ServiceError as e:
        logging.error(f"Error fetching compartments: {e.message}")
        sys.exit(1)

def get_instance_inventory(
    compute_client: oci.core.ComputeClient, 
    network_client: oci.core.VirtualNetworkClient, 
    compartments: List[oci.identity.models.Compartment]
) -> List[Dict[str, Any]]:
    """Iterate through compartments and extract compute instance metadata."""
    inventory = []
    
    for comp in compartments:
        logging.info(f"Scanning compartment: {comp.name}...")
        try:
            # Paginate through all instances in the compartment
            instances = oci.pagination.list_call_get_all_results(
                compute_client.list_instances,
                compartment_id=comp.id
            ).data

            for instance in instances:
                if instance.lifecycle_state == 'TERMINATED':
                    continue  # Skip terminated instances
                
                # Fetch IPs via VNIC attachments
                private_ip = "N/A"
                public_ip = "N/A"
                try:
                    vnic_attachments = oci.pagination.list_call_get_all_results(
                        compute_client.list_vnic_attachments,
                        compartment_id=comp.id,
                        instance_id=instance.id
                    ).data
                    
                    if vnic_attachments:
                        # Grab the primary VNIC (usually the first one attached)
                        vnic = network_client.get_vnic(vnic_attachments[0].vnic_id).data
                        private_ip = vnic.private_ip or "N/A"
                        public_ip = vnic.public_ip or "N/A"
                except oci.exceptions.ServiceError as e:
                    logging.warning(f"Could not fetch VNIC for instance {instance.name}: {e.message}")

                inventory.append({
                    "Instance Name": instance.display_name,
                    "Instance OCID": instance.id,
                    "Compartment Name": comp.name,
                    "Compartment OCID": comp.id,
                    "Availability Domain": instance.availability_domain,
                    "Fault Domain": instance.fault_domain,
                    "Lifecycle State": instance.lifecycle_state,
                    "Shape": instance.shape,
                    "Time Created": instance.time_created.strftime("%Y-%m-%d %H:%M:%S") if instance.time_created else "N/A",
                    "Primary Private IP": private_ip,
                    "Primary Public IP": public_ip
                })
        except oci.exceptions.ServiceError as e:
            logging.error(f"Error fetching instances for compartment {comp.name}: {e.message}")

    logging.info(f"Completed scan. Found {len(inventory)} total active instances.")
    return inventory

def export_to_csv(data: List[Dict[str, Any]]) -> str:
    """Export the inventory list to a local CSV file."""
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    filename = f"oci_compute_inventory_{timestamp}.csv"
    
    if not data:
        logging.warning("No instances found. Creating an empty CSV.")
        return filename

    logging.info(f"Writing data to local CSV: {filename}")
    headers = data[0].keys()
    
    with open(filename, mode='w', newline='', encoding='utf-8') as file:
        writer = csv.DictWriter(file, fieldnames=headers)
        writer.writeheader()
        writer.writerows(data)
        
    return filename

def upload_to_object_storage(os_client: oci.object_storage.ObjectStorageClient, filename: str, namespace: str, bucket_name: str):
    """Upload the generated CSV file to OCI Object Storage."""
    logging.info(f"Uploading {filename} to bucket {bucket_name} in namespace {namespace}...")
    try:
        with open(filename, 'rb') as file_content:
            os_client.put_object(
                namespace_name=namespace,
                bucket_name=bucket_name,
                object_name=filename,
                put_object_body=file_content
            )
        logging.info("Upload completed successfully.")
    except oci.exceptions.ServiceError as e:
        logging.error(f"Failed to upload to Object Storage: {e.message}")
    except Exception as e:
        logging.error(f"An unexpected error occurred during upload: {e}")

def main():
    # 1. Initialize clients
    identity_client, compute_client, network_client, os_client = get_oci_clients()
    
    # 2. Traverse compartment hierarchy
    compartments = get_all_compartments(identity_client, PARENT_COMPARTMENT_ID)
    
    # 3. Inventory instances and extract metadata
    inventory_data = get_instance_inventory(compute_client, network_client, compartments)
    
    # 4. Export to CSV
    csv_filename = export_to_csv(inventory_data)
    
    # 5. Upload to Object Storage
    upload_to_object_storage(os_client, csv_filename, NAMESPACE, BUCKET_NAME)

if __name__ == "__main__":
    main()
```
---

Step 2 - Go to object storage and create a bucket where the CSV file needs to be saved.

<img width="1237" height="549" alt="image" src="https://github.com/user-attachments/assets/52870e5a-6c59-4258-8c47-deeb22b64e13" />

---

Step 3 - Go to Code Editor. Create a file for script and paste it there. 

<img width="1074" height="410" alt="image" src="https://github.com/user-attachments/assets/4e9ae60e-ffa6-4f4e-9562-b2dfbc60fcae" />

---

Step 4 - Replace the dummy values for PARENT_COMPARTMENT_ID, BUCKET_NAME, and NAMESPACE at the top of the script.

<img width="1033" height="322" alt="image" src="https://github.com/user-attachments/assets/aa462cd9-4a3b-4a4e-bdca-0ce2ee56d87c" />

---

Step 5 - Now run the below command to run the script

```
python3 script.py
```

<img width="849" height="300" alt="image" src="https://github.com/user-attachments/assets/21bbeb0b-e11d-4a81-94a7-0c70e07d629b" />

---

Step 6 - Go to Buckets >> compute_inventory_bucket >> Objects >> Download it

<img width="1211" height="357" alt="image" src="https://github.com/user-attachments/assets/2f561997-f390-4538-b65c-2027bc369e92" />

Step 7 - Open the CSV file 

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/murta/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/murta/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl64
	{mso-number-format:"General Date";
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Instance   Name | Instance OCID | Compartment Name | Compartment OCID | Availability Domain | Fault Domain | Lifecycle State | Shape | Time Created | Primary Private IP | Primary Public IP
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
apple_app_instance | ocid1.instance.oc1.iad.anuwcljtrtr4eiqcfbsovp4uuookwav7krdpeqwclsvzyuttyv7mm2rczsra | apple_compute_and_storage_compartment | ocid1.compartment.oc1..aaaaaaaaz24ymxc7lzyh4jfmjuar6zf2okehx46yvajzori5wua3zzhvrdfa | WvQM:US-ASHBURN-AD-2 | FAULT-DOMAIN-1 | STOPPED | VM.Standard.E5.Flex | 12-09-2026 04:14 | 10.0.1.33 | N/A
bastion_server1 | ocid1.instance.oc1.iad.anuwcljrrtr4eiqciymfpmui6t3kv7l4s5mseyieeduvqg4mhundmka7zxja | hub_compute_and_storage_compartment | ocid1.compartment.oc1..aaaaaaaa4zguv5s7453yfwj5fvsfplf6rdvnuqbh4vndj2sux4ieq7jwr67a | WvQM:US-ASHBURN-AD-1 | FAULT-DOMAIN-3 | STOPPED | VM.Standard.E5.Flex | 03-10-2026 18:34 | 10.0.0.102 | 129.213.27.101



</body>

</html>
