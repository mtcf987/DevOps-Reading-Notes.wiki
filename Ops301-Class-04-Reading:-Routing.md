## Why this topic matters:
### VirtualBox Network Settings
#### Settings are accessed through the VM and is essential parts of utilizing VirtualBox. After creating the VM and it's proven to run, adjusting the settings helps with providing the adaptability the VM needs to fully engage multiple OSs at once; this is a common practice for cybersecurity professionals.

## Reading Material:
* https://www.nakivo.com/blog/virtualbox-network-setting-guide/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/

## Additional Resources:
* https://www.virtualbox.org/manual/ch06.html

## Questions and Responses:
* Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
> The NAT Network mode is comparable to unplugging the Ethernet and is useful for testing.
* Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
> Configuring the Bridge Adapter would be best in this instance because it basically fully participates in the network of the hosted machine and acts as a sort of LAN.
* What are the three options of promiscuous mode and what does each do?
> 1. _Deny_: The virtual network adapter is not allowed to make captures not directed toward it which also includes the traffic. This option can be considered a security measure.
> 2. _Allow Virtual Machines_: The virtual network adapter can capture and receive traffic for machines on the host which enables the VMs to communicate with each other.
> 3. Allow All: This speaks for itself as the adapter is now allowed to capture and receive all traffic on the network connected to the host machine. This option is best utilized when a professional needs to analyze all interactions with and outside of the VM though possibly pertaining to it.
* What is Port Forwarding?
> 4. I believe I mentioned in my last reading notes 'post forwarding' was something I wanted to learn more about. I am glad we are touching on this topic. This is a method which redirects identified requests from an address and port configuration used in association with firewalls and routers, especially. 

## Things I would like to know more about:
