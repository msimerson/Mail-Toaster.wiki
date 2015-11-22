{{MT6 Install Upgrade}}

= Mail Toaster 6 Install =

This installer incorporates lessons learned from administrating email systems since 1995. The principal difference between Mail::Toaster 5 and MT6 is the segregation of components into virtual machines:

* Host OS
** 127.0.0.3 - DNS
** 127.0.0.4 - MySQL (database)
** 127.0.0.5 - ClamAV (anti-virus)
** 127.0.0.6 - SpamAssassin (anti-spam)
** 127.0.0.7 - dspam (anti-spam)
** 127.0.0.8 - vpopmail (virtual domain manager, imap, pop3, web admin)
** 127.0.0.9 - Haraka (a high performance MTA with power filtering abilities)
** 127.0.0.10 - webmail
** 127.0.0.11 - monitor (munin for statistics & nagios for service monitoring and alerts)
** 127.0.0.12 - haproxy (http HA proxy)
** 127.0.0.13 - rspamd (anti-spam)
** 127.0.0.14 - AVG (anti-virus)


== Why segregate? ==

* Security: services are isolated into VMs and are now network services. Service isolation helps limit the ability of attackers to escalate vulnerabilities.
* Ease of administration: the webmail apps and PHP are segregated into their own jail. SpamAssassin and its many perl modules are in another. Each VM has only the software it needs, reducing dependency chains. Software updates are now much simpler.
* Flexibility: skip / ignore components you don't want/need.
* Scalability: segregation permits scaling just the components that need it.


== Why Jails? ==

This example uses FreeBSD jails because they're computationally cheap. Thousands can be added to a single physical machine. One could instead use Xen, VMware, HyperV, or Amazon S3 for each instance. On full VM platforms, create a template and then create each VM from the template. Instead of loopback and a PF firewall, use RFC 1918 IP space and the platform tools for managing the firewall.

FreeBSD 10 can run quite well as a virtual machine. Performance is poor on Xen (OSS or Citrix) but is very good on VMware.

= Install Host OS =

Continue with the Install steps in the right navigation bar.

[[Category:Mail Toaster]]
[[Category:Mail Toaster 6]]
[[Category:English documentation]]
