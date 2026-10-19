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

Step 2 - Go to object storage and create a bucket where the CSV file needs to be saved.




