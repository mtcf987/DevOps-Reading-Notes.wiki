## Why this topic matters:
* The domain controller is essential as it consolidates user verification, access, and directory services in the Windows domain, which  provides the security and organization to manage network resources which ensures consistent and effective user/computer administration.

## Assigned Material:
* https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/
* https://cybersecuritynews.com/dns-attacks/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/an-overview-of-dns-n10-008/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/dns-record-types-n10-008/

## Additional Resources:
* https://www.atera.com/blog/what-is-a-domain-controller/
* https://www.reddit.com/r/AZURE/comments/14bxkpx/what_does_a_domain_controller_vm_actually_do/?rdt=58591
* https://girl-germs.com/?p=941

## Questions and Responses:
1. Explain the role of a Domain Controller?
> Please refer to the, "Why this topic matters," (above) for a response to this question.
2. What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?
> Being able to utilize the same username and password is very convenient for the user as it is less difficult to keep up with two authentication measures, however; though it makes things simple this is not recommended. Only having two measures of authentication which are the same across platforms means once a "bad actor" has your information they would have access to all of the individual's accounts.
3. Describe how group policies are used in domains?
> These group policies are utilized as a point to implement security measures/settings, configurations, and controls across a number of  devices within the network, minding compliance with company standards. Group policies can be adjusted per user by the organization's administrator(s). 
4. In what other ways can you think of that domains could be used beyond what was presented in the reading?
> There are Read-Only Domain Controllers (RODC) which can be considered as a security measure. RODCs only provide readability access but no modifications/changes can be done at this level. 

## Things I would like to know more about:
* Global Catalog Servers
* SYSVOL Share
