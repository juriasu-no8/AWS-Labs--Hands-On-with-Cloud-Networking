<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Get Hands on with Cloud Networking!

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-intro)

**Author:** Julius Jaramillo  
**Email:** juliusjaramillo08@gmail.com

---
# Executive Summary

Cloud networks control which systems can communicate, which are exposed to the internet, and which stay private. Mistakes here can leave internal systems open to attack or stop services from working.

This training series covers building, securing and troubleshooting networks in Amazon Web Services (AWS). Across five completed labs, I set up traffic routing and firewall rules, separated private resources from internet-facing ones, and launched a private server that accepts traffic only from a designated public server. I also connected two private networks, and diagnosed and fixed blocked connections between servers.

Together, these labs show practical skills in network segmentation, access control and fault-finding, which support cloud support, network operations and security analyst work.

Tools: AWS VPC, EC2, AWS CLI, security groups, network ACLs, route tables, VPC peering

---

## I'm starting the AWS Networking Series!

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-intro_ba6d42ae)

---

## I'm building a cloud networking architecture

In this hands-on networking series, I’m learning AWS cloud networking because it’s a core skill behind every secure, reliable, and scalable cloud system. As someone pursuing a career in cybersecurity and cloud engineering, I want to fully understand how traffic flows, how networks are segmented, and how security controls are applied at the network level. Cloud networking helps me see why systems behave the way they do, not just how to deploy them. By mastering VPCs, routing, and network security, I’m building the foundation needed to design secure architectures, troubleshoot real-world issues, and confidently work in cloud and security-focused roles.

Cloud networking is the use of networking concepts and technologies within cloud environments to connect and manage virtual resources such as servers, databases, and applications. Instead of using physical routers, switches, and cables, cloud networking relies on software-defined components like virtual private clouds (VPCs), subnets, route tables, and security rules. It allows organizations to securely control traffic flow, isolate resources, enable internet or private connectivity, and scale networks on demand. Cloud networking is essential for building secure, flexible, and highly available cloud-based systems.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-intro_a1b2c3d4)

---

## Excited to share my progress - build a VPC with me!

My goal for completing this series is to build a strong, hands-on understanding of AWS cloud networking from the ground up. I want to confidently design and deploy VPC architectures, connect resources securely, and control traffic using routing and network security components. By the end of the series, I aim to document each project clearly, strengthen my troubleshooting skills, and create portfolio-ready work that demonstrates my readiness for cloud and cybersecurity roles.

### What are networks?

Networks are systems that connect computers, servers, and other devices so they can communicate and share data with each other. They allow information to move from one point to another using defined rules called protocols. Networks can be small, like a home Wi-Fi network, or very large, like the internet or cloud provider networks. In cloud computing, networks control how resources connect, who can access them, and how data is protected. Understanding networks is essential because they form the foundation for communication, security, and reliable system operation.

### What is a VPC?

A Virtual Private Cloud (VPC) is a logically isolated virtual network within a cloud provider’s infrastructure where you can launch and manage cloud resources securely. It allows you to define your own IP address range, create subnets, configure routing, and control inbound and outbound traffic using security groups and network access control lists. A VPC gives you full control over your cloud networking environment while benefiting from the scalability and reliability of the cloud, making it the foundation for secure and well-architected cloud applications.

---
# Conclusion

This series took me from basic networking concepts to building and troubleshooting networks in AWS. The main lesson was that a working connection depends on several layers agreeing with each other: routing, security groups, network ACLs and addressing. One wrong setting in any layer can block legitimate traffic or expose a system that should be private.

Troubleshooting taught me the most. When traffic between servers failed, checking each layer in order was more reliable than changing settings and hoping for a result. The same method applies to security work, where understanding how traffic should flow makes unusual activity easier to recognise.

My next step would be to turn on VPC Flow Logs and send them to a monitoring tool, so that I can see which connections are allowed or rejected. This would link the networks I built with the log analysis and investigation skills I'm developing for a security operations role.

---
