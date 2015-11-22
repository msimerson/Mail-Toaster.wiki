
# Mail Toaster 6 Install

The principal difference between Mail::Toaster 5 and MT6 is the segregation of components into virtual machines.

* Host OS
    * 127.0.0.3 - DNS
    * 127.0.0.4 - MySQL (database)
    * 127.0.0.5 - ClamAV (anti-virus)
    * 127.0.0.6 - SpamAssassin (anti-spam)
    * 127.0.0.7 - dspam (anti-spam)
    * 127.0.0.8 - vpopmail (virtual domain manager, imap, pop3, web admin)
    * 127.0.0.9 - Haraka (a high performance MTA with power filtering abilities)
    * 127.0.0.10 - webmail
    * 127.0.0.11 - monitor (munin for statistics & nagios for service monitoring and alerts)
    * 127.0.0.12 - haproxy (http HA proxy)
    * 127.0.0.13 - rspamd (anti-spam)
    * 127.0.0.14 - AVG (anti-virus)

== What's up with this segregation? ==

* Each service (eg. deployment unit) is now tiny and easy to deploy.
* With simple deployments, the need for upgrading disappears. Instead, deploy newer versions and tear down old ones.
* Ease of administration: the webmail apps and PHP are segregated into their own jail. SpamAssassin and its many perl modules are in another. Each VM has only the software it needs, reducing dependency chains. Software updates are now much simpler.
* Consistent environments: when you replace upgrades with new deployments, your environments don't drift ofter time. Google the term: "snowflake server."
* Flexibility: skip / ignore services you don't want/need.
* Scalability: segregation permits scaling just the components that need it.
* Security: services are isolated into VMs and are now network services. Service isolation helps limit the ability of attackers to escalate vulnerabilities.

== Why Jails? ==

This example uses FreeBSD jails because:

* jails are extremely cheap.
    * jails are far less resource intensive than a hypervisor (Xen, VMware, HyperV, Virtual Box)
    * thousands of jails can be added to a single physical machine.
    * jails are a tiny bit more expensive than dockers
* jails are secure enough
    * jails provide greater isolation / multi-tenancy support than docker
    * but not as much as a hypervisor

Jails (and Solaris Containers) fall in between the high expense but excellent isolation of a hypervisor and the low expensive but poor isolation of a docker / linux container. These are all great tools, with each serving their niches very, very well.

FreeBSD 10 can run quite well as a virtual machine. Performance is poor on Xen (OSS or Citrix) but is very good on VMware.

= Install Host OS =

Continue with the Install steps in the right navigation bar.