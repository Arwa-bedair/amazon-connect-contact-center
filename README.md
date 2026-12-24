# Building a Cloud-Based Contact Center with Amazon Connect

## Project Overview

This project demonstrates the setup and configuration of a cloud-based contact center using **Amazon Connect**, an AWS service that enables businesses to provide customer support through cloud-based communication.

The project covers the creation of an Amazon Connect instance, phone number configuration, inbound contact flow design, call routing, and agent call handling.

As part of this hands-on implementation, I successfully placed a real inbound call, heard the welcome prompt, and received the call through the Agent Workspace.

## Project Objectives

- Understand the fundamentals of Amazon Connect.
- Create and configure an Amazon Connect instance.
- Claim a phone number for inbound calls.
- Design and configure an inbound contact flow.
- Set up a queue and configure call routing.
- Test the contact center using a real inbound phone call.
- Explore call handling through the Agent Workspace.

## AWS Services and Components

- **Amazon Connect:** Used to create and manage the cloud-based contact center.
- **Phone Number (DID):** Used to receive inbound calls.
- **Contact Flow:** Defines the customer interaction, welcome prompt, and call routing.
- **Queue:** Manages incoming calls before they are handled by an agent.
- **Agent Workspace:** Provides the interface for agents to receive and handle calls.

## Architecture

The following diagram illustrates the main components and inbound call flow implemented in this project.

![Amazon Connect Architecture](architecture/architecture-diagram.png)

## Implementation Steps

### 1. Create an Amazon Connect Instance
Created an Amazon Connect instance in the AWS US East (N. Virginia) region (`us-east-1`).

### 2. Configure the Instance
Completed the initial instance setup and explored the Amazon Connect management interface and Agent Workspace.

### 3. Claim a Phone Number
Claimed a Direct Inward Dialing (DID) phone number to receive inbound calls.

### 4. Create an Inbound Contact Flow
Designed an inbound contact flow that includes a welcome prompt and call routing configuration.

### 5. Configure the Queue
Created and configured a queue to manage incoming customer calls.

### 6. Associate the Contact Flow with the Phone Number
Published the contact flow and associated it with the claimed phone number to handle incoming calls.

### 7. Test the Contact Center
Placed a real inbound call to the configured phone number, successfully heard the welcome prompt, and received the call through the Agent Workspace.

## Screenshots

The following screenshots document the implementation and configuration process.

### Amazon Connect Instance
![Amazon Connect Instance](screenshots/instance-setup.png)

### Inbound Contact Flow
![Inbound Contact Flow](screenshots/contact-flow.png)

### Claimed Phone Number
![Claimed Phone Number](screenshots/phone-number.png)

### Agent Workspace
![Agent Workspace](screenshots/agent-workspace.png)

## Final Result

Successfully configured and tested a cloud-based contact center using Amazon Connect.

The implementation included:

- A configured Amazon Connect instance.
- A claimed phone number for inbound calls.
- A published inbound contact flow.
- A configured queue and call routing.
- A successful real inbound call test.
- Call reception through the Agent Workspace.

## AWS Cost Awareness and Cleanup

Amazon Connect usage may incur charges depending on the phone number type, call duration, and other enabled features.

After completing the lab, review the resources created in your AWS account and remove any resources that are no longer needed.

Recommended cleanup steps:

1. Release the claimed phone number.
2. Delete the Amazon Connect instance when it is no longer required.
3. Review related resources and configurations.
4. Check AWS Billing and Cost Explorer for any remaining charges.

Always verify that resources have been successfully removed.

[Building Your First Cloud Contact Center with Amazon Connect – Hashnode]([PASTE_YOUR_HASHNODE_LINK_HERE](https://arwa-abosada.hashnode.dev/building-your-first-cloud-contact-center-with-amazon-connect-a-step-by-step-guide))

## Learning Resources

1. [Amazon Connect Hands-on Tutorial – YouTube](https://www.youtube.com/watch?v=s-xPC__7ld0)
2. [Amazon Connect Documentation](https://docs.aws.amazon.com/connect/)
3. [Amazon Connect Pricing](https://aws.amazon.com/connect/pricing/)
4. [AWS Management Console](https://console.aws.amazon.com/)

## Conclusion

This project provided practical experience with Amazon Connect and demonstrated how to build and test a basic cloud-based contact center.

It helped strengthen my understanding of cloud-based customer communication, inbound call flows, queue configuration, and agent call handling.
