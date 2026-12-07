# Week 7 - Physical and System Security
## System Security
* the measures put in place to protect systems, networks, and data from unauthorized access, damage, or theft
* there will always be vulnerabilities - teammates, physical weaknesses, etc.

## Common Threats
* **Insider threats** - threats from inside an organization
* **Social engineering** - tricking people into giving away information
* **Malware** - software designed to harm, spy on, or take control of systems
* **Man-in-the-middle** - secretly intercepting communication
* **Denial of Service** - attack that floods a system with traffic until it goes offline

***

## Access Control
* controls who can get in and what they can do
* passwords, PINs, keycards, biometrics, security questions, etc.

| **Type** | **How it works** |
| :--- | :--- |
| DAC - Discretionary | owner decides who gets resources, lots of control but can be tedious |
| MAC - Mandatory | based on security labels/classifications (think the president) |
| RBAC - Role-Based | based on job, different departments have different access |
| ABAC - Attribute-Based | based on attributes - location, role, time (no door locks at night) |

### Principle of Least Privilege
* give people the least amount of permissions they need to do their job, nothing more
* reduces risk if an account is misused/compromised
> students shouldn't access their teacher's gradebook

### Access types
* **Time-based access** - restricting access to certain hours
* **Geofencing** - access only if you're in a certain location

***

## Physical Security
* **Goals** - access control, surveillance, and physical obstacles
* **Common physical threats** - piggybacking (following someone through a secure door), unauthorized access to areas, social engineering
* **Mantrap** - two sets of interlocking doors/gates, prevents piggybacking
* **Gait detection** - identifying someone by their walking pattern

***

## Where to Implement Security
* **Perimeter** - physical barriers to prevent outside access (fences, locked doors, guards)
* **Environmental** - protect systems from natural/physical damage (fire alarms, cooling, backup power)
* **System boundary** - protecting internal systems from malicious damage (firewalls)
* you need to understand how systems malfunction, how they fail, and how they communicate problems

***

## Monitoring
* surveillance is another important security measure - CCTV, guards, alarms
* use tools to monitor networks, endpoints, infrastructure, and applications to catch misuse early
  * **SIEM** - Security Information and Event Management
  * **SOAR** - Security Orchestration, Automation, and Response
  * **XDR** - Extended Detection and Response
* monitoring is also used to check the integrity of devices, software, permissions, system files, and logs

***

## IoT and Physical Security
* **IoT** (Internet of Things) - all the devices that are connected to the internet
* using IoT devices to monitor physical environments (badge readers, motion detectors, smart locks, cameras, sensors)
* devices often use faulty network protocols and can have backdoors
* IoT devices can be vulnerabilities (Mirai botnet 2016, Ring camera logins 2025)
* if a third party is managing your data, they are part of the risk
  * how are they securing/using your information?

***

## Emerging Trends
* lots of new devices are using AI (can be wrong)
  * threat detection, anomaly detection, malware analysis
* **Zero Trust Architecture** - never trusting a user without verification/authentication
* **Securing remote workplaces** - VPN tech, endpoint detection, home network security
> a company's security is only as strong as its most vulnerable employee
