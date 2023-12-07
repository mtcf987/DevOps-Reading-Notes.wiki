## Why this topic matters:
Utilizing a Virtual Private Cloud (VPC) is a security measure as it allows companies to have main control over their their network which makes bad actors more easily identifiable. 

## Assigned Material:
* https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/
## Additional Resources:
* https://aws.amazon.com/vpc/
* https://www.wallarm.com/what/what-is-virtual-private-cloud-vpc

## Questions and Responses:
* How can one host within a VPC any services that need to be public?
> There are elastic IP addresses which that extend to certain instances. These instances can be defined to accommodate a company's needs.
* What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
> Examples of the publicly-accessible part services include API gateways, CDNs, web servers, jump boxes and balancers. Examples of the privately-accessible services include the following; data servers, caching servers, queues, internal APIs, and application servers.
* What are the trade-offs of using a VPC vs traditional infrastructure?
> ***VPCs*** have a global capacity. A company does not have to be located in a specific city/distance to utilize the resource. And along with this resource there are many services which can accommodate the an organizations needs; i.e.: the variety of databases and no need for servers. However; do to this seemingly 'limitless' resource one of the drawbacks is the need for internet connectivity. ***Traditional Infrastructure*** is fairly standard as it is more cost transparent, the level of security needed can be more efficiently monitored, and because it is not cloud-based; the company can mind configurations to the network in a more controlled environment.

## Things I would like to know more about:
* VPC Peering
* VPC Regional Isolation
* VPC FLow Logs