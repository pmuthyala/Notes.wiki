1. VPC - Virtual data center in the cloud
2. AWS VPC lets you provision a logical isolated section of AWS cloud where you can launch AWS resources in a virtual network that you define. You have complete control over your virtual networking environment, including selection of your own IP address range, creation of subnets, and configure of route table and network gateways.
3. You can easily customize the network config for your AWS VPC. By creating public facing subnet for your webservers that has access to the internet, and place your backend systems such as databases or application servers in a private facing subnets with no internet access. You can leverage multiple levels of security, including security groups and network access control lists,to help control access to Amazon EC2 instances in each subnet.

4.You can create Hardware VPN connection between corporate datacenter and VPC and leverage AWS cloud as an extension of your corporate datacenter.

5. Soft limit of 5 VPC's but can have more than 5 VPC's in a region

6. Can have only one internet Gateway per VPC.

7. Configure route tables between subnets.

8. Internet Gateways are highly available, if it is out in one AZ does not bring down other AZ's.

9. Security Groups can span multiple AZ's

10. Subnet Network Access Control Lists (NACL's ) allow you to block IPs.