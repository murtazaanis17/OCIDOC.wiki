## TCP vs UDP

TCP (Transmission Control Protocol) is connection-oriented. Before it sends a single byte of data, it insists on a formal "handshake" to ensure the recipient is ready and listening. It’s like a phone call: you dial, they pick up, you say "Hello," they say "Hello" back, and then you start talking.

**Key Features:**

Reliability: If a packet gets lost in transit, TCP notices and resends it.

Ordering: It ensures data arrives in the exact order it was sent. If packet #3 arrives before packet #2, TCP holds it until #2 shows up.

Error Checking: It meticulously checks for corrupted data.

Heavyweight: All this checking and re-sending requires more "overhead" (extra data and time).


UDP (User Datagram Protocol) is connectionless. It doesn’t care if the recipient is there or if the data actually arrives. It just fires the data out as fast as possible. It’s like shouting a message into a crowded room or throwing letters at a house from a moving car.

**Key Features:**

Speed: Because there’s no handshake or constant checking, it’s incredibly fast.

Best-Effort Delivery: It doesn't track if data was received. If a packet is lost, it's gone forever.

No Ordering: Packets can arrive in any order, and UDP won't fix it.

Lightweight: Minimal overhead makes it ideal for real-time communication.

**Difference between TCP and UDP**

<img width="774" height="336" alt="image" src="https://github.com/user-attachments/assets/687a567e-869d-4fa4-9130-28eef5167cc2" />

<img width="854" height="492" alt="image" src="https://github.com/user-attachments/assets/67de2183-a9d8-45cf-ac58-48dcd372e767" />


## Trust & Untrust networks

1. The Untrust Network -

The Untrust network refers to any network that is outside your immediate control and security perimeter. In a cloud context, this is almost always the Public Internet.

Characteristics: It is considered inherently hostile. You assume that malicious actors, bots, and unauthorized users are present here.

Access: Traffic originating from here is usually blocked by default unless you explicitly "open a door" (like a web port) to let people in.

2. The Trust Network -

The Trust network is your internal cloud environment—your Virtual Private Cloud (VPC) or Virtual Network (VNet). These are the private subnets where your databases, application servers, and sensitive data live.

Characteristics: Resources here are managed by you. Traffic moving within this zone is often treated as safer (though modern security practices are changing this).

Access: You generally allow free communication between services in this zone, or at least use much more relaxed rules than you would for external 
traffic.

<img width="974" height="296" alt="image" src="https://github.com/user-attachments/assets/1d679d30-b53d-4ec3-844a-23e34354ba03" />


## Firewall 


A firewall is the digital security guard of your network. Its primary job is to monitor incoming and outgoing traffic and decide whether to allow or block specific data based on a defined set of security rules.

It acts as the barrier between a "trusted" network (like your home or office Wi-Fi) and an "untrusted" network (the Wild West of the public internet).

How a Firewall Works

A firewall doesn’t just block everything; it inspects "packets" of data. Every time you visit a website or send an email, data is broken into small pieces. The firewall looks at these pieces and checks their "ID badge," which includes:

Source: Where is the data coming from?

Destination: Where is it trying to go?

Content: What kind of data is it (web traffic, file transfer, etc.)?

If the data matches the "Allowed" list, it passes through. If it looks suspicious or comes from a blocked source, the firewall drops it.

<img width="1000" height="502" alt="image" src="https://github.com/user-attachments/assets/7c298705-6d6d-4922-9b00-e0d8f7775cf3" />


## Route

In networking, a route is the specific path that data takes to get from its source to its destination across a network or multiple networks.

<img width="999" height="504" alt="image" src="https://github.com/user-attachments/assets/98689b14-a40c-4716-861d-38e8c7239652" />


## Gateway

A gateway is a network node that serves as an entrance to another network. While a router connects similar networks (like joining two offices), a gateway acts as a translator that allows two completely different network systems—often using different protocols—to communicate.

If you think of a router as a "traffic cop" directing cars on a highway, a gateway is more like an international border crossing where you might need to change languages, currency, and rules of the road to continue your journey.

<img width="1281" height="589" alt="image" src="https://github.com/user-attachments/assets/0a5f3a74-cb89-42f5-8099-1272183398d4" />


## Protocols

Think of protocols as the "rules of the road" for the internet. Without them, computers wouldn't know how to talk to each other.

The Most Common Protocols

IP (Internet Protocol): The Address. It makes sure data gets to the right "house" (computer).

TCP: The Reliable Mover. It checks that every piece of data arrived and puts it in the right order.

HTTP/HTTPS: The Web Language. This is what your browser uses to request and load websites.

DNS: The Phonebook. It turns names like google.com into the numbers (IP addresses) computers actually use.

UDP: The Speedster. It sends data fast without checking for errors (perfect for gaming or video calls).

