# Week 1 - What is Cybersecurity
## History of hacking
* hacking has been around for as long as the tech has existed
* **1904 - Marconi wireless hack** - magician Nevil Maskelyne broadcast an insulting Morse code message ("rats rats rats") during a public demo of Marconi's "secure" wireless system, essentially a man-in-the-middle attack
* **Phone phreaking (1950s-60s)** - a Cap'n Crunch toy whistle played a 2600 Hz tone, the same tone AT&T used to signal an open trunk line, which gave free long-distance calls
* **Creeper (1971)** - first computer virus, on ARPANET; experimental and not malicious, "Reaper" was written to remove it
* **Morris Worm (1988)** - one of the first worms to spread across the internet, slowed or crashed thousands of computers (~10% of Unix machines)
  * Robert Morris was the first person convicted under the Computer Fraud and Abuse Act (CFAA)
  * led to new protections
* **Yahoo breaches (2013/2014)** - 500 million accounts hacked in 2014 and over 1 billion in 2013, Yahoo was fined $35 million for not disclosing it
* **WannaCry (2017)** - large ransomware attack that exploited a flaw in unpatched Windows systems, hit 150 countries, ~$4 billion in losses
* **War Games (1983)** - after screening the movie, President Reagan pushed for the first national policy on reducing computer vulnerability

***

## Why attacks keep happening
* malware is hard to control
  * easy to make variations of it
  * not hard to make, cheap, and hard to trace → large incentive for attackers
* attacks mostly target Windows → it's the biggest chunk of the population
* Linux attacks are growing because of data centers
* it's incredibly easy to create malware attacks, and AI is contributing
* the Internet was **not** designed to be secure, it was meant to be a closed network
* the public's awareness of security is mostly shaped by the media
* companies cutting costs = more vulnerabilities

***

## Internet vs. Web vs. Cyberspace
* **Internet** - the global network of networks/devices, no one entity is in charge of it
* **Web** - the information accessed through the internet (websites, links, etc.)
* **Cyberspace** - the global domain that connects everything: the internet, telecom networks, computer systems, embedded processors and controllers
* you can't separate cyberspace from the hardware
* the internet used to be a few computers directly connected (ARPANET, 1970) → expanded because of several factors
* early on, routing and passing your connection through other devices kept people anonymous

### Digital Divide
* the differing levels of access people have to the internet
* rural/poor areas → lower computer literacy → not equal access

***

## Cybersecurity Defined
* **NIST** - the ability to protect or defend the use of cyberspace from cyber attacks
* prevention of damage to, protection of, and restoration of computers and communication systems to ensure availability, integrity, authentication, confidentiality, and non-repudiation
* everything is under attack all the time → someone needs to protect it and know what's going on

***

## Complexity
* complex systems = more things that can go wrong
  * outcomes depend on the parts **and** their interactions
  * lots of interactions are hard to predict and get increasingly complicated
* you can't assure a system will work as expected
  * same input and environment can still give different outcomes (maze example)
  * things can "slip through", sometimes inputs create unexpected outcomes
* complex systems learn and adapt (emergent behavior) - a patch fixes one vulnerability, an adversary finds a new way around it
* no one can guarantee "this code is clean"
> maze activity - we assumed the walls were solid, an attacker looks for the holes

### AI
* AI can only use what it has access to
* only does analysis, standard, or creative tasks
* vulnerability with AI - getting it to do something it's not supposed to do

### Asymmetry
* hackers are constantly trying to find vulnerabilities
* securing complex systems is difficult because they are constantly changing
* **hackers only have to win once** - the adversary needs to find 1 vulnerability, the defender has to find all of them
* vulnerabilities = something to abuse

***

## Cyber-Attack Motives
* cyber-crime (ransomware, ID theft, crypto-mining malware)
* intellectual property theft (software, designs, research, pirating)
* espionage (personal, state, corporate)
* terrorism
* hacktivism (hack + activism) - DoS, defacements, information disclosure
* messing around

### Cyber-Attack Method
1. **Reconnaissance** - find the target
2. **Probe** - find the vulnerability
3. **Exploit** - take advantage of the vulnerability to complete the attack
