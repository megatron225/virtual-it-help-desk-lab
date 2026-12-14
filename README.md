# Building a virtual IT help desk

**Progress report · December 14, 2026 · Ongoing**

I can now sign in to the osTicket staff panel from my lab and manage fictional employee accounts in Active Directory. My next test brings those two tasks together. Can I take an onboarding request from the ticket queue through a successful first sign-in?

[Deployment walkthrough — osTicket on CentOS](02-osticket-deployment/README.md)

## Project objective

I’m building a virtual help desk where I can practice taking a support request from intake through resolution. My first scenario is a new HR employee who needs to sign in on day one. It brings together three parts of the job I’ve been practicing separately — documenting the request in osTicket, managing the account in Active Directory and testing access from a Windows workstation.

I’ll use the ticket to record the employee’s department, requested access and expected result. I’ll then compare the account’s location, group memberships and password settings with the request. For example, I’ve already verified that the HR test account must change its password at the next sign-in. The next test is to see whether the employee receives that prompt and can sign in successfully afterward.

I’ll consider the request resolved when I can reproduce the expected result from the employee’s workstation and explain how I verified it. My closing notes will include the original request, changes made, checks performed and any remaining issues so another technician can pick up the case.

## Initial setup

I used three VirtualBox virtual machines (VMs) to separate directory administration, ticketing and future reporting. Each machine gave me a different starting point for troubleshooting.

### Windows Server 2022 — directory services

I took a baseline snapshot and organized Active Directory into organizational units (OUs) for departments, security groups and workstations. I checked that the core directory services were running and that the domain controller published the SYSVOL and NETLOGON shares used for policy and sign-in resources.

I created fictional employee accounts in the HR and IT OUs. For the HR account, I checked membership in Domain Users and SG-HR-Employees, then used PowerShell to verify that `pwdLastSet` was zero. For the IT account, I checked the department and job title and left the first-sign-in password change option disabled. I treated the job title as profile information. Elevated access remains unverified.

### CentOS Stream 10 — ticketing

I opened the Apache test page from Windows and checked the osTicket setup address locally on CentOS. The first test confirmed that a browser on another VM could reach Apache. The second returned HTTP 200 and showed the osTicket 1.18.5 installer title. With both checks passing, I could investigate the HTTPS configuration separately.

After checking the certificate, I completed the installation and signed in to the staff panel. I also checked the MariaDB table count and secured the installation files. The deployment evidence below shows what I verified at each step.

### Ubuntu — reporting preparation

I confirmed that Ubuntu recognized two virtual CPUs and had an active network interface. I tested outbound connectivity by IP address, then checked DNS separately by resolving a public hostname. I also verified that OpenSSH was active locally. A remote SSH session remains untested.

After two boots, I saved a baseline snapshot so I could return to this configuration before adding reporting software. The snapshot notes record recurring clocksource and watchdog warnings. I deferred Docker and Metabase while I investigate those warnings.

## Technologies and their roles

| Technology | How I use it in the lab |
| --- | --- |
| Oracle VirtualBox | Run three virtual machines, configure network adapters and save recovery snapshots. |
| Windows Server 2022 and Active Directory Domain Services | Organize departments, create test accounts and manage security groups. |
| PowerShell | Check account properties such as `pwdLastSet` to verify the first-sign-in policy. |
| Microsoft Edge and OpenSSL | Compare the browser’s certificate fingerprint with the server’s copy. |
| CentOS Stream 10 and Apache | Host the osTicket web application and serve it over HTTPS. |
| osTicket 1.18.5 and MariaDB | Manage requests in the staff queue and store application data in a relational database. |
| SELinux and Linux file permissions | Control the web server’s access to the application configuration. |
| Ubuntu and OpenSSH | Prepare a VM for reporting. I verified the SSH service locally. Remote login remains untested. |
| Docker and Metabase | Planned for running the reporting application in a container and building dashboards. |

## Project infrastructure

![Edge on Windows Server reaches Apache on CentOS over HTTPS. Ubuntu uses VirtualBox NAT for outbound connectivity.](images/infrastructure.png)

*The upper panel shows the internal web connection. The lower panel shows Ubuntu’s outbound network tests. This diagram illustrates the tested paths. The deployment screenshots below are cropped lab captures.*

### How a request reaches osTicket

1. **Windows Server initiates the connection.** I used Microsoft Edge on the domain controller as the browser for this test. A separate domain-joined employee workstation is still a planned step.
2. **The request crosses the internal VirtualBox network.** Edge connects to Apache on the CentOS VM over HTTPS using TCP port 443. I manually compared the self-signed certificate’s fingerprint with the server copy. Windows continued to display a trust warning.
3. **CentOS serves the application.** Apache handles the web connection, osTicket manages the staff queue and MariaDB stores the application records. The browser receives the resulting page from Apache.

Active Directory and osTicket have separate roles in this workflow. I’ll record the onboarding request in osTicket and make the account changes in Active Directory. I haven’t verified that osTicket can authenticate staff using domain accounts.

### Where Ubuntu fits

Ubuntu uses VirtualBox network address translation (NAT) to reach external services through the host. I received four replies from a public IP address and successfully resolved a hostname. Direct connections from Ubuntu to Windows Server or CentOS remain unverified.

Before adding a reporting dashboard, I’ll identify which ticket data the dashboard needs and test whether Ubuntu can reach the intended data source. That check will determine what additional network configuration the reporting phase requires.

## Key milestones

| Area | What I verified |
| --- | --- |
| Active Directory | Core services were running and SYSVOL and NETLOGON were available. After a VM freeze, the domain controller passed its connectivity check. |
| Employee accounts | I enabled a fictional HR account, checked its group memberships and verified that a password change was required at next sign-in. I also created an IT account and checked its department and job title. |
| Ticketing | I installed osTicket 1.18.5, verified 72 MariaDB tables and signed in to the staff queue. |
| Post-installation cleanup | I removed web-server write access to the configuration file, verified mode `0640` and the SELinux context, and moved setup files outside the web root. |

## Troubleshooting HTTPS

The Apache test page loaded over HTTP, but the configuration check failed because the TLS certificate was missing. After configuring a self-signed lab certificate, I ran `httpd -t` again. It returned `Syntax OK` alongside a hostname warning.

Windows still displayed a trust warning. I compared the certificate’s SHA-256 fingerprint in the browser with the one on the server before continuing over HTTPS. This gave me a way to check the certificate manually while the client still lacked automatic trust.

## Deployment evidence

The installer reported success. I checked the database separately and then signed in to confirm that the staff queue loaded.

![osTicket installation success message](02-osticket-deployment/screenshots/installation-success.png)

![MariaDB query returning 72 tables](02-osticket-deployment/screenshots/database-table-count.png)

![Default installation ticket in the staff queue with its number hidden](02-osticket-deployment/screenshots/staff-queue.png)

The default ticket confirmed that I could see the queue. I still need to work a request of my own through closure.

## Next milestone — a first-day support request

- [ ] Open a fictional onboarding ticket and record the requested access.
- [ ] Join a Windows workstation to the domain and verify the employee’s group membership.
- [ ] Test the first sign-in and required password change from the workstation.
- [ ] Document the result in osTicket and close the request after verifying access.

I’ll add the outcome here, including any failed checks and how I resolved them. On the Ubuntu VM, I’ll revisit the clocksource and watchdog warnings before moving ahead with Docker and Metabase.
