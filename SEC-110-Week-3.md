# Week 3 - OSINT and Data Security
## OSINT - Open Source Intelligence
* lots of personal data is stored in public databases, social media, etc.
* **OSINT** - searching for public information with intent to harm (a person or an organization)
* usually starts at the OSINT Framework website (osintframework.com)
* requires a sense of privacy awareness
* even if something is "deleted", it might still be indexed somewhere
* lots of resources (Spokeo, Google) can be used to track down info on people → **PII** (personally identifiable information)
* Have I Been Pwned - checks if your email or password showed up in a breach
* data breaches aren't always harmful, it depends on what's exposed

***

## Data Abstractions
* how is data stored? → abstractions (simplified representations of the whole)
* **Bit-level** - storage, transfer, and bit-level operations
* **System-level** - roles and resources used for reading, writing, and processing data
* **Personal-level** - SSN, usernames/passwords, address, biometrics, medical history, grades, etc.
* **Policy-level** - rules on how to protect data on all the levels above

***

## McCumber Cube
* represents the design aspects of protecting data
  * security goals (CIA)
  * information states
  * countermeasures (security controls)
* must defend every level → CIA
> Defender's Dilemma - the attacker can attack on any data level, the defender has to defend every level

***

## Data Hacks
* **Confidentiality** - data leaks (PlayStation Network 2011, 77 million accounts)
* **Integrity** - Stuxnet sent damage-inducing instructions to equipment while sending false "normal" feedback to the monitors
* **Availability** - WannaCry encrypts data until a ransom is paid

***

## Hashes
* **Hash** - a one-way algorithm used to represent a password, reproducible but expensive to guess
  * one-way function
> like a key - easy to produce, hard to replicate
* the value of a password is that it's easy for the user and hard for the attacker
* lots of hashing algorithms use deterministic functions (same input = same hash)
* a small difference in the data = a large difference in the hash
  * "thequickbrownfox" vs "theQuickbrownfox" have completely different hashes
* hashing lets us store an abstraction of the data, not the real information
* one-way process to prevent guessing and protect integrity
* **Hash collision** - sometimes two passwords can have the same hash → compromise of integrity
* **Rainbow table** - a precomputed list of hashes attackers check against
* **Salts** - a second layer websites use, adding a salt to the user's password complicates the reverse engineering process
  * abc → abc123 (123 = salt)

***

## Common CIA Controls
* **Confidentiality** - encryption, hashing, steganography
  * **Steganography** - hiding data inside other files
* **Integrity** - hashing (detects tampering)
* **Availability** - redundancy, backups (backup drives are important for redundancy)
* encryption protects the confidentiality of data, not its availability

***

## CIA per Abstraction Level
| **Level** | **Confidentiality** | **Integrity** | **Availability** |
| :--- | :--- | :--- | :--- |
| Bit-level | encryption keys, physical layer traffic | hash collisions | corrupted drives, disruption/destruction |
| System-level | unauthorized access to access rights, network traffic, web certs | privilege escalation, traffic impersonation, domain hijacking | denial of access, ransomware, traffic denial of service |
| Personal-level | names, passwords, security questions, etc. | spoofing (user/email) | file destruction, deletion of accounts |

***

## States of Data
* **At rest** - passive state, stored on a drive/server, not in use
  * ensure the CIA of data is maintained while stored
* **In transit** - data travelling across a network
  * make sure that data is secured while changing hands
  * man-in-the-middle attacks happen here
* **In processing (in use)** - data actively being processed/used by an application
  * no other app or the OS should be able to see/use the data
* consider how information moves and possible compromises at each state

***

## Laws and Policies
* rules for data protection are made and enforced at local, state, and national levels
* **HIPAA** - health is one of the few kinds of data protected at the federal level
  * protects PHI (Protected Health Information), breaches over 500 records must be reported
* **CFAA** (Computer Fraud and Abuse Act) - makes unauthorized access to computers a crime, mostly protects businesses/government from cyber criminals, not much to protect users' privacy
* **GDPR** - protects EU citizens' personal data, applies to US companies too, includes the right to be forgotten
* **CCPA** - California's version of GDPR (know what's collected, say no to sale, request deletion)

### Acceptable Use Policy
* ensures data and technology are used for their intended purpose
* ensures appropriate use of software (Wi-Fi, servers, accounts)
* legally binding, violations can mean losing access, suspension, or termination

### Controls
* policies are implemented with **physical** and **technical** controls
* physical controls - keys/badges, limited entry points, surveillance cameras, redundant systems
* passwords → backed up by policies
