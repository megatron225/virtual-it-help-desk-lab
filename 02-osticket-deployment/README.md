# Deploying osTicket on CentOS

I deployed osTicket v1.18.5 on Apache with a MariaDB database. I verified the installer locally over HTTP before testing access from a Windows client.

## Bringing up HTTPS

Apache initially failed its configuration check because the configured TLS certificate was missing. After configuring the lab certificate, the check returned `Syntax OK` with a hostname warning. From Windows, I compared the self-signed certificate’s SHA-256 fingerprint with the value on the server before proceeding over HTTPS. The client still showed a trust warning.

## Validating the installation

The installer reported success, and a database query returned 72 tables.

![Installer success message](screenshots/installation-success.png)

![Database query result showing 72 tables](screenshots/database-table-count.png)

I signed into the staff panel and found the default installation ticket in the open queue.

![Default installation ticket in the staff queue](screenshots/staff-queue.png)

## Securing the deployed instance

I removed the web server’s write access to the configuration file, verified mode `0640` and the restored SELinux context, and moved the setup directory outside the web root. I checked both its absence from the web root and its presence at the backup location.

This milestone covers deployment and staff access. The next help desk case will follow a fictional request from creation through handling and closure.
