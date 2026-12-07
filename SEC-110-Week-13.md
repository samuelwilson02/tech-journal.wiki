# Week 13 - Intro to Digital Forensics
## Digital Forensics
* investigating cyber crimes and extracting digital evidence to prove the attack and preserve it
* subclass of cybersecurity, often paired with incident response (**DFIR**)
* preserving evidence allows you to evaluate vulnerabilities and prevent future attacks
* in DF you don't know what's going to be compromised
* you need to be fluent in lots of areas - OSs (Windows, macOS, Linux, iOS, Android), coding, malware analysis, network security, cryptography, law, ethics
* you need to be trustworthy → much of the work is for criminal cases

***

## Artifacts
* in DF we look for **artifacts** - anything that could be used as evidence
  * process execution, device info, installed apps, folders opened, internet connections
* **Patent evidence** - immediately visible
* **Latent evidence** - must be extracted or found
  * DF evidence is often latent
* artifacts are **not** evidence - judges/lawyers decide what is evidence

### Common artifacts
* **event logs** - show events like power on/off, logon/logoff, remote access (C:\Windows\System32\winevt\Logs)
  * can be deleted
* **file system** - see all the files and their information on the machine, especially user files (Documents, Downloads, Desktop)
* **web related** - browser use on the device, searches and history

***

## Tools
* **Magnet AXIOM** - popular DF tool for desktop, mobile, and cloud forensics, free for Champlain students
* **Autopsy** - free and open source
