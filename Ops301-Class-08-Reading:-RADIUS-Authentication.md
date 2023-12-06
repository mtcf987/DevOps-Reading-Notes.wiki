## Why this topic matters:
RADIUS Authentication prevents bad actors from accessing your network. This protocol matters because it provides the level of security needed to protect data sufficiently as opposed to only VPNs or standard Wi-Fi networks.

## Assigned Materials:
1. https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/
1. https://archive.is/27Y19
1. https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/
1. https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/
1. https://www.professormesser.com/security-plus/sy0-401/radius-and-tacacs-2/
1. https://www.professormesser.com/security-plus/sy0-401/kerberos-2/

## Questions and Responses:
1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
> Authentication: Using a username and password to access the network/account.
> Authorization: Present what level of access a client has.
> Accounting: Client activities are logged here.
2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
> The administrator should do consider the following when the ACS server fails; verify sign-in credentials, check the network connection, check the ACS server status, confirm the ACS configuration is accurate, see if there are any accounts locked out from, confirm the authentication protocol is the same for the ACS server, run a test with different user account, look to see if there has been a software update or if one is needed, view logs, review network traffic, be sure the private information between the server and client match, and last but not least, contact the vendor for support.
3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
> The NAS is where users enter to access the network which is the main role for implementation. 
4. What are the benefits of using RADIUS for authentication and authorization?
> The RADIUS is secure, can be scaled to fit a company's needs, and is low-cost for such a robust security measure.
5. What is RADIUS and what does it stand for?
> RADIUS is an acronym for Remote Authentication Dial-In User Service. Information passed within this protocol is secure and kept private as Radius manages user access to the network.
6. Research: What encryption algorithms does RADIUS use?
> RADIUS uses both PAP and EAP. PAP is basically the use of passwords to help secure access. And EAP can manage a number of authentication measures.
## Things I would like to know more about: