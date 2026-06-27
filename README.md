# Week 1 - Day 1: Introduction to Cybersecurity Fundamentals
**Institution:** Mediacrest Training College


## 1. What is Cybersecurity?

### Definition
The practice of protecting systems, networks, programs, and data from digital attacks.

### Why It Matters
* **Universal Connectivity:** Critical sectors like banks, hospitals, and governments are connected to the internet.
* **Financial Impact:** Attacks cost billions of dollars globally every year.
* **Personal Harm:** Breaches cause identity theft and fraud for millions.
* **National Security:** Infrastructure like power grids and water systems face continuous threats.

### Career Opportunities
* One of the fastest-growing fields globally.
* Characterized by high demand, strong salaries, and diverse roles.


## 2. Real-World Cyber Attacks

### Case Study 1: The Equifax Breach (2017) — The "Unpatched" Open Door
* **The Tactic:** Exploited a known vulnerability in the Apache Struts web framework. A patch had been available for two months, but Equifax failed to install it.
* **Infiltration:** Attackers moved laterally, finding plain-text usernames and passwords to compromise 48 different databases.
* **Impact:** 147 million people's personal data stolen (names, SSNs, birthdays, addresses). Resulted in a \$700 million settlement and triggered global compliance debates.

### Case Study 2: Colonial Pipeline (2021) — The Digital Hostage Crisis
* **The Tactic:** Attackers (DarkSide) found an old, active VPN password lacking Multi-Factor Authentication (MFA).
* **Double Extortion:** Stole 100GB of data and encrypted files, demanding a ransom.
* **Impact:** Main US fuel pipeline shut down for 6 days, causing East Coast gas shortages. The company paid a \$4.4 million ransom. Sparked US national policy changes regarding cyber terrorism.

### Local Social Engineering Scams (East Africa)
* **The "Kamiti" Prison Scams:** Scammers exploit the excitement of fake cash prizes (e.g., "You've won KES 500,000"). Operating as fake customer care agents, they trick victims into executing M-Pesa commands that drain their accounts.
* **WhatsApp Takeovers:** Attackers compromise a friend's account and ask you to forward a verification code sent to your phone. The code is actually the 2FA reset key for your account.

> **Historian Perspective:** We are in the "Wild West" of the digital age. Code targets systems, but human nature remains the weakest link in any security chain.


## 3. The Core Security Framework: The CIA Triad
### C - Confidentiality
* **Definition:** Information must only be accessible to authorized individuals.
* **Real-Life Example:** Keeping your M-Pesa PIN completely private.
* **Security Controls:** Encryption, passwords, access controls, and authentication.
* **Breach Example:** Email hacking or medical record leaks.

### I - Integrity
* **Definition:** Information must remain accurate and untampered with.
* **Real-Life Example:** Ensuring your bank balance displays the exact, correct amount.
* **Security Controls:** Digital signatures, checksums, hash values, and version control.
* **Breach Example:** Altering a transaction from KES 1,000 to KES 100,000, or defacing websites.

### A - Availability
* **Definition:** Systems and information must be accessible when needed.
* **Real-Life Example:** ATMs working correctly or hospital databases active during emergencies.
* **Security Controls:** Backups, redundancy, DDoS protection, and regular maintenance.
* **Breach Example:** Ransomware locking hospital records or DDoS attacks disrupting e-commerce sales.

### Balancing the Triad
* **Too Much Security:** Restricts usability (e.g., needing 10 passwords to check email), driving users to find insecure workarounds.
* **Too Little Security:** Leaves systems highly vulnerable to basic exploits.
* **The Objective:** Achieve maximum security alongside reasonable usability using a risk-based approach.


## 4. The Threat Landscape

Cyber threats generally fall into three interactive categories:

### A. Malware (Malicious Software)
Software intentionally engineered to cause system damage, steal assets, or disrupt operations. It typically spreads via email attachments, infected USB drives, malicious web pages, or unpatched vulnerabilities.

* **Virus:** Requires human execution to infect and spread across clean files (e.g., Word document macros).
* **Worm:** Self-replicating software that spreads automatically across networks without human assistance (e.g., WannaCry).
* **Trojan Horse:** Malicious code disguised as legitimate software to trick users into manual installation.
* **Ransomware:** Encrypts user files to demand payment for decryption keys.
* **Spyware:** Secretly monitors user inputs, captures screenshots, and utilizes keyloggers to extract credentials.
* **Adware:** Delivers persistent, unwanted advertisements that degrade system performance.

### B. Phishing
Fraudulent operations mimicking trusted entities to steal sensitive access details.

| Phishing Type | Target / Delivery Mechanism |
| :--- | :--- |
| **Email Phishing** | Mass generic distributions sent out to thousands of users simultaneously. |
| **Spear Phishing** | Highly targeted, customized, and persuasive attacks focused on a specific person or firm. |
| **Whaling** | Elite targets consisting of corporate executives like CEOs and CFOs. |
| **Smishing** | Malicious lures deployed explicitly through SMS text messaging. |
| **Vishing** | Phone scams conducted via direct voice calls. |

#### Phishing Red Flags
* Urgent or threatening language.
* Poor spelling and grammatical structure.
* Mismatched sender addresses (e.g., `support@g00gle.com`).
* Generic greetings and suspicious URLs.

### C. Social Engineering
The psychological manipulation of humans to bypass technical authentication structures. It exploits natural tendencies like trust, fear, greed, and the desire to help.

* **Pretexting:** Fabricating an imaginary scenario to extract passwords (e.g., "I'm calling from IT").
* **Baiting:** Leaving physical malware traps, such as an infected USB drive labeled "Employee Salaries", in public zones.
* **Tailgating (Piggybacking):** Following authorized workers physically into secure entry points.
* **Quid Pro Quo:** Requesting system access in exchange for a service like "free technical support".
* **Authority / Impersonation:** Using high-pressure fake executive profiles to rush financial transfers.


## 5. Threat Actors Matrix

| Threat Actor Group | Technical Skill Level | Primary Motivation | Risk Profile |
| :--- | :--- | :--- | :--- |
| **Script Kiddies** | Low | Curiosity, bragging rights, amusement | Low to Medium |
| **Hacktivists** | Medium to High | Political agendas, social justice, activism | Medium to High |
| **Cybercriminals** | High (Well-Funded) | Financial gain, ransomware, dark web sales | High |
| **Insider Threats** | Variable (High Inside Access) | Revenge, financial fraud, negligence | Very High (Hard to Detect) |
| **Nation-State Actors (APTs)** | Extremely High | Espionage, infrastructure sabotage, warfare | Extremely High |
| **Corporate Competitors** | Medium to High | Trade secret theft, illegal market advantages | Medium to High |
| **White Hat Hackers** | High | System protection, ethical bug hunting | None (Defenders) |


## 6. Action Items & Homework Assignments

### Assignment Deliverables
1. **CIA Triad Deep-Dive:** Research the triad further and draft three distinct, real-world examples for Confidentiality, Integrity, and Availability.
2. **Inbox Analysis:** Inspect your personal email folders for phishing indicators without clicking any links.
3. **Social Engineering Reflection:** Document any personal encounters where scammers used psychological tricks on you.

The foundation of all cybersecurity structures, functioning like a balanced three-legged stool.

