# Week 2 - Risk, Adversity, and Threats
## CIA Triad
* the foundation goals of cybersecurity
* **Confidentiality** - only those who have access to the data have it
* **Integrity** - ensures data has not been changed, it's accurate and trustworthy
* **Availability** - data is accessible to authorized people when needed

***

## "Hand Model" - 6 Concepts of Cybersecurity
* confidentiality, integrity, and availability, plus:
* **Defense in Depth** - multiple layers of security, in case one layer fails another can stop the attack
* **Think Like an Adversary** - consider the potential actions of the opposing force
  * anticipating their actions helps with building security measures
* **Keep it Simple** - keep systems simple and easy to use, but they must still protect the data

***

## Threats vs. Attacks vs. Vulnerabilities
* **Threat** - anything that can exploit a vulnerability to cause harm, intentionally or accidentally
  * intentional/unintentional, acts of nature, environmental
  * a threat requires a vulnerability
* **Vulnerability** - a weakness or flaw that can be exploited
  * sometimes vulnerabilities are accidents, human error, or design flaws
  * can be human, physical, network, hardware, or software
* **Attack** - malicious activity that attempts to cause harm (theft, disclosure, disruption, destruction, subversion)
  * can take lots of different shapes and sizes
> attacks happen when threats exploit vulnerabilities
* smart homes include many vulnerabilities
* unique traits can be used to track/identify individuals - walking, mannerisms, unique hardware noises
> like tells in a poker game
* there are more observers than you think, and they don't have your best interests in mind
* some threats you can't perceive

***

## Software Vulnerabilities
* updates/adjustments can create new flaws and insecurities
* simple software is easier to secure, but that's not always viable
* insecure software leads to a loss of CIA
  * **Confidentiality** - Sony Pictures hack (2014), Equifax
  * **Integrity** - Jeep Cherokee remotely controlled (2015), Medtronic insulin pump recall
  * **Availability** - Mirai botnet, Baltimore 911 ransomware (2018)
* all parties involved need to be secure

### Large-scale data breaches
* impact consumers too, not just companies
  * email leaks, personal information
  * can also lead to stolen intellectual property
* large companies collect information about us and often lose it
* **Equifax breach** - 145 million people's names, SSNs, birth dates, addresses, and some driver's licenses
  * caused by a flaw in Apache Struts plus an expired certificate that stopped traffic inspection
* it's not always the company's fault, often unknown threat actors

***

## Cyber Threats
* **Cyber Threat** - an attempt to damage or disrupt a computer network or system
* vulnerabilities in networks, hardware, and software allow cyber threats to become a reality
  * reduces the system's information assurance
* threats can be:
  * natural events (floods, wildfires, earthquakes)
  * environmental (power outages/brownouts, pandemics)
  * human error (misconfiguration, lack of awareness, complacency)
  * intentional acts by an adversary

### Natural disaster prevention
* fire suppression, earthquake-proof server racks, elevated floors
* off-site storage, backup systems, and backups
* take steps to prevent disasters to preserve CIA
* **Protection = Prevention + Detection + Response**
* surge protectors/power backup for surges

***

## Intentional vs. Unintentional Threats
| **Intentional** | **Unintentional** |
| :--- | :--- |
| threat actors, hackers, etc. | natural disasters, human error |
* human error is inevitable → training and awareness campaigns help reduce it
* intentional threat sources: nation-states, terrorists, organized crime, hacktivists, hackers, botnet operators, phishers/spammers, insiders

***

## Adversaries
* lots of categories and risk levels
* how an adversary attacks depends on their **resources, capabilities, intentions/motivation, and risk aversion**
  * skill level ranges from nation-states to **script kiddies** (people who use other people's code because they can't write their own)
* **APT** (Advanced Persistent Threat) - highly skilled, willing to spend lots of time/resources on malicious goals, sponsored by countries
  * examples: Fancy Bear/APT28 and Sandworm (Russia), Lazarus Group (North Korea), APT1/APT41 (China)
* **Cyber espionage** - using computers to gain illicit access to information
* lots of countries pay cyber groups or the military to attack assets aligned with the government's goals (Russia, China)
  * Ukraine (2014-16) - power blackouts, logic bombs, transportation systems attacked

### External vs. Internal adversaries
* depends on motivation
* **Insider** - current or former employee/contractor who misuses their authorized access
  * examples: Edward Snowden, Chelsea Manning
* **External** - anyone outside the organization (individuals, countries, criminal groups, hacktivists)

***

## Why Cybersecurity is Hard
* cybersecurity is asymmetrical - hard for defenders
  * more than just clearing bugs, you have to think about how people will misuse things
  * lots of vulnerabilities to cover → **Defender's Dilemma**
* complexity creates an increased attack surface (IoT especially)
* security is often an afterthought
  * companies make their products to sell, not to be secure
  * unintended consequences aren't considered
* security is often sacrificed for convenience, and people bypass controls to get things done
* no perfect security - find the balance

### Risk assessment
* **Risk = Likelihood × Consequence**
* the goal is to decide what will be defended and how
> "He who defends everything defends nothing" - Frederick the Great
