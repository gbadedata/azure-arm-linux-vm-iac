
Deployment Notes

This project demonstrates Infrastructure-as-Code deployment of a Linux Virtual Machine using Azure ARM templates.

The template provisions:

Virtual Machine
Virtual Network
Subnet
Network Security Group
Public IP Address
Network Interface

Deployment errors encountered:

1. Public IP quota error

Cannot create more than 0 IPv4 Basic SKU public IP addresses.

Resolution:
Changed Public IP SKU to Standard.

2. Static Allocation Requirement

StandardSkuPublicIPAddressesMustBeStatic

Resolution:
Changed Public IP allocation from Dynamic to Static.

Deployment then succeeded.
