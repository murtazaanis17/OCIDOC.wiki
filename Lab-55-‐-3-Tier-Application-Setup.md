## Introduction

This lab demonstrates the deployment of an application on Oracle Cloud Infrastructure (OCI), starting with a simple single-tier architecture and gradually extending it into a three-tier architecture using a Hub-and-Spoke network design.

The lab will be completed in two phases.

**Phase 1 – Single-Tier Application:**

A basic application will be deployed on a compute instance located in the public subnet of the Hub VCN. The instance will be accessible from the internet through an Internet Gateway. This phase will help validate the application installation, web server configuration, networking, routing, and security rules before moving the application to a private architecture.

**Phase 2 – Three-Tier Application:**

The architecture will be extended into a three-tier setup consisting of Web, Application, and Database tiers. The application server will be deployed in the private subnet of the Spoke VCN, so it will not be directly accessible from the internet. The Hub-and-Spoke connectivity will be used to establish communication between the required components while controlling traffic through route tables and security rules.

**Objective:** The main objective of this lab is to understand how an application can be moved from a simple publicly accessible deployment to a more secure and scalable multi-tier architecture where backend resources remain private.

