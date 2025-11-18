
# **Assignment 1 Report**

#### CSCI 5743: Cyber and Infrastructure Defense, Fall 2025

**Name & Student ID**: \[Deeksha Reddy Patlolla], \[111444513]

---

# **Section 1: Conceptual Assignments**

## **Task 1: Cybersecurity Incident Analysis**

### **Incident 1** 2023 MOVEit Transfer Data Theft Campaign

#### **1. Attack Overview**

* **Targeted Organization:** Organizations that use MOVEit Transfer,a controlled file transfer tool from Progress Software.Among the victms were several banking and insurance firms,British Airways,the BBC,and the Department of Energy, one of the government agencies in the Unitedstates
* **Summary of Attack:** The Cl0p ransomware company took use of a zero-day SQL injection vulnerability (CVE-2023-34362) in MOVEit Transfer servers in May2023.They used a specially designed web shell called LEMURLOOT to list files, steal confidential information,and then threaten victims wih leak in order to blackmail them
* **Impact:** Globally,hundreds of organisations experienced widespread data thft.Numerous businesses were forced to stop file transfer activities once U.S.officials verified the intrusion, whichresulted in regulatory attention and commercial interuptions

#### **2. Key Technical Methods Used**

* **Technique 1:** Exploit Public-FacingApplication (T1190): To obtain initial access & execute arbitrary comands on MOVEit servers, attackers employed an unautheticated SQL injection
* **Technique 2:** Web Shell Deployment (T1505.003): The LEMURLOOT web shell was deployed order to manage accounts,run comands,and preserve access
* **Technique 3:** Exfiltration to Cloud (T1567.002): Stole files straiht from linked cloud storage accunts by utilizing MOVEit's connectionwith Azure Blob Storage

#### **3. Threat Actor Classification**

* **Type of Attacker (Nation-state, cybercriminal, etc.):** Cybercriminal or ransomware extortion group
* **APT Group (if known):** Cl0p

#### **4. Violated Security Goals (CIA Triad)**

* **Confidentiality:** stolen company,government,& sensitive informatin 
* **Integrity:** Attackers modified server configuration and user accounts through the web shell, underining system trust.
* **Availability:** During the reaction,several victims had to take MOVEit servers down which caued service interruptions

#### **5. Defensive Measures**

* **Defense 1:** Patch Management & Virtual Patching: Block SQLi attempts using WAF rules and apply vendor fixes
* **Defense 2:** Application Hardening & Monitoring: Implement file integrity monitoring,limit administrator access by VPN allowlisting & record warnings for odd child processes from web servers.
* **Defense 3:** Data Loss Prevention (DLP) & Egress Controls: Limit access to cloud storage connections, apply least privilege to service accunts, and keep an eye out for unusul outgoing transfers

---

### **Incident 2** XZ Utils supply-chain backdoor

#### **1. Attack Overview**

* **Targeted Organization:** XZ Utils 5.6.0 / (liblzma), which is extensively integrated into operating systems like Ubuntu can be used by any Linux distribution or system.
* **Summary of Attack:** A malicious backdoor was addd to the release tarballs of the core compression library XZ Utils in the begining of 2024.  When linked against the compromised library,the injected malware specifically targeted OpenSSH (sshd), giving an attacker with a certain Ed448 private key theability to get around authentication and execute code remotely before authentication.
* **Impact:** The backdoor might have compromised millions of Linux systems globally, but it was discovered before widespread exploitation.Vendors issued securityalerts, examined builds, and imediately pulled back products.

#### **2. Key Technical Methods Used**

* **Technique 1:** Supply Chain Compromise (T1195.002): Without changing the public Github repository, malicious code was added to xz release tarballs, contamiating downstream distributions
* **Technique 2:** Change Authentication Process (T1556): By intefering with OpenSSH's authentication process, the backdoor allowed attackers to get around passwrd and SSH key checks
* **Technique 3:** Obfuscated/Hidden Artefacts (T1027): To avoid casual review, the payload was substantially obfscated in build scripts and passed off as test files

#### **3. Threat Actor Classification**

* **Type of Attacker (Nation-state, cybercriminal, etc.):** Likely supply chain attacker
* **APT Group (if known):** not publicly ascribed.

#### **4. Violated Security Goals (CIA Triad)**

* **Confidentiality:** Unauthorised SSH access to target computers might be obtained by attackers
* **Integrity:** Packages of upstream software were altered, eroding confdence in open-source distribution
* **Availability:** While availability was not the main goal, regular operations were hampered by audits, emergency rollbaks, & delayed Linux releases

#### **5. Defensive Measures**

* **Defense 1:** Software Supply Chain Integrity Controls: Verify the source & binaries using digital signatures,SBOMs, and provenance frameworks.
* **Defense 2:** SSH Hardening & Segmentation: Limit SSH access to bastin hosts & VPNs, activate hardware tokens, & keep an eye out for unusual SSH pre-auth crashes.
* **Defense 3:** Threat Hunting & EDR Detections: Implement detection criteria for suspicious sshd code paths,& regularly check for new dependencies.

---

## **Task 2: Understanding APTs and MITRE ATT\&CK**

### **Tactic 1: \[Initial Access TA0001]** 

#### **1. Overview**

* **Purpose of the tactic:** to distribute malicious paylads or take use of flaws in exposed services in order to establish an early prsence within the target environment. The majority of APT operations begin with this phase
* **Real-world example:** Hafnium gained access to government and business networks throughout the globe in 2021 by taking use of zero-day vulnerabiliies in Microsoft Exchange Server.

#### **2. Techniques Used Under This Tactic**

* **Technique 1:** Spearphishing Attachment

  * **MITRE ATT\&CK ID:** T1566.001
  * **Platforms Affected:** Windows, Linux, macOS, Office 365, Email platforms
  * **Required Permissions:** User-level 
  * **Associated Tactic(s):** Initial Access, Execution
  * **Description:** Malicious emails containing compromised attachments (such as Word documents) are created by attackers.  The payload launches and instals malware when it is opened
  * **Sub-techniques (if any):** Spearphishing Link T1566.002, Spearphishing via Service T1566.003
  * **Adversary Goals:** Install malware and take over the victim's network
  * **APT Groups/Campaigns Using This Technique:** APT28: Targeted government, defence, and NATO organisations using spearphishing and malware attachments, Lazarus Group: Targeted financial institutions with infected Office attachments
  * **Detection Strategies:** User-reported phishing analysis, endpoint detection of questionable document macros,& attachment sandboxing
  * **Mitigation Strategies:** To lessen the effect of credential theft, attachment sandboxing, disable Office macros by default, & enforce MFA.

* **Technique 2:** Exploit Public-Facing Application

  * **MITRE ATT\&CK ID:** T1190
  * **Platforms Affected:** Windows, Linux, network devices, cloud apps
  * **Required Permissions:** None
  * **Associated Tactic(s):** First Access, Implementation, and Escalation of Privilege
  * **Description:** using software flaws in programs that are accessible over the internet to obtain illegal access.  SQL injection, remote code executin, &deserialisation errors are a few examples
  * **Sub-techniques (if any):** None
  * **Adversary Goals:** Get access to servers & services, & use web shells or malware.
  * **APT Groups/Campaigns Using This Technique:** MOVEit Transfer SQLi was exploited by the Cl0p Ransomware Group, Hafnium (APT31): Gained remote access via taking advantage of Exchage Server flaws.
  * **Detection Strategies:** IDS/IPS signatures, web server log monitoring, WAF logs for unsual requests, and behavioural tracking of processes that are generated by web applications.
  * **Mitigation Strategies:** Web application firewalls, network segmentation, timely patching of vulnrable programs, and virtual patching in situations when quick updates aren't feasible

---

### **Tactic 2: \[Persistence TA0003]**
* **Purpose of the tactic:** Regardless of reboots, credental changes, or even detection attempts, persistence guarantees that adversaries may continue to access a compromised machine
* **Real-world example:** By incorporating malicious malware into software updates, attackers were able to maintain persistence in the SolarWinds Orion hack , guaranteeing re-entry even after system reboots

* **Technique 1:** Boot Autostart Execution

  * **MITRE ATT\&CK ID:** T1547
  * **Platforms Affected:** Windows, Linux, macOS
  * **Required Permissions:** User
  * **Associated Tactic(s):** Persistence, Privilege Escalation
  * **Description:** Attackers set up malicious executables to launch automatically when the machine starts up or the user signs in
  * **Sub-techniques (if any):** Registry Run Keys (T1547.001),Startup Folder (T1547.009)
  * **Adversary Goals:** To ensure a peristent presence, make sure the virus is automatically reloaded
  * **APT Groups/Campaigns Using This Technique:** Registry run keys were used by APT29 to maintain persitence during attacks targeting government organiations. Equation Group: Known to attack critical infrastructure using bootkit persissence techniques.
  * **Detection Strategies:** Keep an eye out for odd addiions to startup directories, registry run keys, & autostart services,compare autorun entries to the baseline
  * **Mitigation Strategies:** Registry auditing, endpoint protetion rules, & application whitelisting are ways to prevent unwated changes to starting processes

* **Technique 2:** Account Manipulation

  * **MITRE ATT\&CK ID:** T1098
  * **Platforms Affected:** Windows, Linux, macOS, Cloud environments 
  * **Required Permissions:** root
  * **Associated Tactic(s):** Persistence, Privilege Escalation, Defense Evasion
  * **Description:** To keep access, adversaries establish new accounts, change permissions, or update credentials.prevalent in cloud IAM and business Active Directory settings
  * **Sub-techniques (if any):** Adding local administrator accounts (T1098.001) and manipulating cloud accounts (T1098.003).
  * **Adversary Goals:** Ensure continuous access, frequently concealed through privileged accounts, even after malware is eliminated.
  * **APT Groups/Campaigns Using This Technique:** APT41: To preserve long-term espionage access, fresh accounts were established in telecom and healthcare networks, Lazarus Group: In banking sector breaches, they manipulated Active Directory accounts.
  * **Detection Strategies:** Audit dormant or questionable accounts,keep an eye on account creation logs, identify permission escalations,& keep an eye out for odd changes in cloud IAM
  * **Mitigation Strategies:** Implement MFA, enforce least privilege, audit accounts often, & delete unneded accounts as soon as possible.



---

### **Tactic 3: \[Exfiltration and TA0010]**
* **Purpose of the tactic:** Exfiltration is the process of taking private informaton from a hacked system and moving it outside of the victim's network.  After persistence & collection, APT organisations frequently give prioity to this stage in order to profit from stolen data as a weapon
* **Real-world example:** During the SolarWinds Orion supply-chain hack in 2020, assailants used secret network routes to exfiltrate government communications & source code.

* **Technique 1:** Exfiltration Over Web Service

  * **MITRE ATT\&CK ID:** T1567.002
  * **Platforms Affected:** Windows, Linux, macOS, Cloud environments
  * **Required Permissions:** Network access. compromised user credentials for the service.
  * **Associated Tactic(s):** Exfiltration, Command and Control
  * **Description:** In order to blend in with genuine traffic & evade detection, data is compressed and sent to third-party online services 
  * **Sub-techniques (if any):** Exfiltration to Cloud Storage (T1567.002), Exfiltration to Code Repository (T1567.001)
  * **Adversary Goals:** By concealing yourself in encrypted HTTPS traffic, you can steal data without alerting intrusion detection or data loss prevention (DLP) systems
  * **APT Groups/Campaigns Using This Technique:** During government hacks, APT29 exfiltrated stolen passwords & data via cloud storage providers.Charming Kitten (APT35): Exfiltrated stolen material from targets in the Middle East by using cloud services like Dropbox and Google Drive
  * **Detection Strategies:** Keep an eye out for odd file compression activities, massive HTTPS uploads from sensitive servers, and unexpected data transfer to cloud storage
  * **Mitigation Strategies:** Limit access to outside services, implement stringent firewall regulations, use technologies to minimise data loss, & keep an eye out for questionable API requests to cloud storage

* **Technique 2:** Exfiltration Over Command and Control Channel

  * **MITRE ATT\&CK ID:** T1041
  * **Platforms Affected:** Windows, Linux, macOS
  * **Required Permissions:** Typically user-level, depending on C2 agent privileges
  * **Associated Tactic(s):** Exfiltration, Command and Control
  * **Description:** In order to communicate stolen data, adversaries utilize the same communication channel that was set up for command&control (C2) traffic. This makes detection more dificult because the traffic seems to be typical C2 activities
  * **Sub-techniques (if any):** None
  * **Adversary Goals:** keeping continuous control over hacked systems while doing stealthy data theft
  * **APT Groups/Campaigns Using This Technique:** APT32 (OceanLotus): Known to use HTTPS-based C2 channels to steal files from busines and government targets in Southeast Asia,Equation Group: In long-term espionage operations, they exfiltrated confidential information over specially designed encrypted C2 conections
  * **Detection Strategies:** Examine outgoing traffic for odd trends, keep an eye out for DNS tunnelling or beaconing activity, & if necessary, check encrypted traffic with SSL/TLS termination
  * **Mitigation Strategies:** Implement stringnt egress filtering, employ intrusion detection/prevention systems, limit outgoing conections, & enforce network segmentation

---

## **Task 3: Research on Two APT Groups**

### **APT Group 1: \[APT29]**

#### **1. Overview**

* **Known Aliases:** Cozy Bear,NOBELIUM,YTTRIUM. 
* **Country of Origin (if applicable):** Russia
* **Primary Motivation (Espionage, financial, disruption):** espionage directed at policy organisations,governments,and IT companies

#### **2. Key Cyber Campaigns**

* **Campaign 1:** SolarWinds Orion Supply-Chain Compromise

  * **Timeframe:** Discovered Dec 2020
  * **Targeted Organizations/Sectors:** SolarWinds Orion is used by many businesses & U.S. government organisations
  * **Impact:** malicious code included into Orion builds; long-term espionage activities, credential theft, & follow-on intrusions

* **Campaign 2:** Microsoft Corporate Email Compromise

  * **Timeframe:** Initial intrusion Nov–Dec 2023
  * **Targeted Organizations/Sectors:** Microsoft corporate environment
  * **Impact:** Theft of documents and communications; ascribed to Midnight Blizzard.

#### **3. Primary Objectives**

* Long-term gathering of intelligence on foreign policy, govenments, and technology suppliers; availability of reliable supliers to facilitate downstream targeting

#### **4. Primary Attack Techniques**

* **Technique 1 (MITRE ID):** Supply Chain Compromise (T1195) SolarWinds creates a signed backdoor by messing with the system

* **Technique 2 (MITRE ID):** In the Microsoft hack, password spraying (T1110.003) was used to gain first account access

* **Technique 3 (MITRE ID):** zValid Accounts (T1078) Using credentials that have been stolen or misused to persist & move laterally

#### **5. Industries / Organizations Targeted**

* Government agencies, think tanks, IT companies, & diplomatic & policy groups in the US and NATO.

#### **6. Violated Security Goals (CIA Triad)**

* **Confidentiality:** compromise of private documents, emails, and login information 
* **Integrity:** The credibility of signed updates was damaged by tampring with software builds
* **Availability:** Operational interuption happened during incident response and cleanup, however it was usually not the main cause

---

### **APT Group 2: \[APT41 aka double dragon]**

#### **1. Overview**

* **Known Aliases:** BARIUM, Wicked Panda
* **Country of Origin (if applicable):** China
* **Primary Motivation (Espionage, financial, disruption):** Espionage first, with financially motivated activity also reported 

#### **2. Key Cyber Campaigns**

* **Campaign 1:** APT41 DUST

  * **Timeframe:** 2023 to July 2024.
  * **Targeted Organizations/Sectors:** Transportation, logistics, entertainment &media, technology, and automobiles across Europe, Asia, & the Middle East.
  * **Impact:** Data theft, multi-sector espionage, and the usage of toolkits like DUSTPANfor long-term access

* **Campaign 2:** Zoho ManageEngine ADSelfService Plus exploitation

  * **Timeframe:** 2021–2022
  * **Targeted Organizations/Sectors:** Broad enterprise infrastructure users of ManageEngine 
  * **Impact:** Web shell deplyment, lateral movement that follows, and remote code execution through authntication circumvention(APT41-attributed activity overlaps with tradecraf,.Microsoft reported China nexus APT exploitation)

#### **3. Primary Objectives**

* gathering of strategic intelligence in the areas of technology, telecommunications, logistics, media, and healthcare, as well as opportuistic monetisation where practical.

#### **4. Primary Attack Techniques**

* **Technique 1 (MITRE ID):** Use edge-service vulnerabilities and zero-day vulnerailities to take advantage of public-facing applications,such as ManageEngine ADSelfService Plus. 
* **Technique 2 (MITRE ID):** Web Shell (T1505.003): Post explitation deployment of JSP shells for command execution and persistence.

* **Technique 3 (MITRE ID):** Spearphishing (T1566): Along with watering holes & the supply chain, the delivery vector was documented in several APT41 operations.

#### **5. Industries / Organizations Targeted**

* Healthcare, telecom, technology, finance, education, retail, video games

#### **6. Violated Security Goals (CIA Triad)**

* **Confidentiality:** persistent data theft during DUST and other breaches from certain industries suh as IT, media 
* **Integrity:** system manipulation through post-exploitation unauthorised account changes and web shells/tooling.
* **Availability:** Patching and contaiment are not the main goals, but they frequntly result in service interruptions; RCE exploitation of self-service systems might interfere with auth procedures.


---

## **Task 4: Reflection and Analysis**

### **1. Challenges in Detecting APTs**

*(100–125 words)*

APTs operate slowly and blend in with regular activiies, making them difficult to identify.They frequently employ genuie accounts and living off the land technologies like powershell in place of loud malware, making telemetry appear authentic.In order to prevent spikes that trigger trip alarms, they plan operations over the course of weeks or months, adjusting activity to the victim's changing windows.Data exfiltration conceals volume and destination by using approved cloud services or encrypted HTTPS.  Telemetry gaps like inadeqaute logs and identity centric lateral movement that doesn't drop binaries further hinder detection.Lastly, weak signals are buried by alert fatigue and loud settings,even successful detections perish in lines without context and rigorous triage.

### **2. Challenges in Defending Against APTs**

*(100–125 words)*

Because APTs evolve, defence is challenging.They constantly lag behind patch cycles and compensatory controls by rotating infrastructure, switching TTPs, and quickly weaponising zero-days.On-premises, cloud, SaaS, legacy technology, and third-party dependencies with erratic hardning are all components of moder estates.Transiteve exposure is produced by supply chain trust (updates, libraries).  Least-privilege and key rotation are made more difficult by identity sprawl (local, AD, Azure AD, and cloud IAM); social engineering and MFA fatigue continue to get around security measures.Aggressive hardeing and segmentation are limited by business limitations (uptime, legacy apps).Coverage blind spots, coniguration erors, and a lack of responders make containment and eraication difficult without interferin with essential services, even with EDR and loging.

### **3. Insights from Researching APTs and MITRE ATT\&CK**

*(100–125 words)*

By examining actual APTs, security was reframed as TTP-driven engineering rather than signature huntig.Patterns and coverage gaps are shown by mapping ehaviour to MITRE ATT&CK. For example, initial access (TA0001) through public facing vulnerabilties, persistence (TA0003) through autotarts or account manipulation, and exfiltraton (TA0010) through web services/C2.Testable and auditable detectons are made possible by building detection As code from these maps (data sources, analytics, thresholds).By creating theories, such as "web server spawning unusual children" or "sudden cloud egress from non-inte ractive accounts," ATT&CK also improves threat hun ting.  Zero trust, egress restrictions, and provenance/SBOM were highlighted as priority in case studies (such as supply-chain manipu lation and identity misuse ).All things considered, ATT&CK offers a single language to coordinate engineering, red, and blue teams onrealistic, multi-layered defences

---

# **Section 2: Practical Assignments – Lab Setup and Linux Basics**

## **Task 1: Cybersecurity Testbed Setup**

### **1. Virtual Machine Configuration**

* **Screenshots of Virtual Machine Settings (CPU, RAM, Storage for all 3 VMs)**
![kali attack Virtual machine settings](./Screenshots%20/kali-attacker-vm.png)
![Storage settings of kali attack](./Screenshots%20/kali-attack-storage.png)

![kali defense Virtual machine settings](./Screenshots%20/kali-defense-vm.png)
![Storage settings of kali defense](./Screenshots%20/kali-defense-storage.png)

![metas Virtual machine settings](./Screenshots%20/msf-vm.png)
![Storage settings of metas](./Screenshots%20/msf-storage.png)

![screenshot of UTM Machines](./Screenshots%20/UTM%20Machines%20Screenshot.png)
### **2. VM Login Verification**

* **Screenshots of successful login for all three VMs**
![kali attack login Virtual machine settings](./Screenshots%20/kali-attack-login-vm.png)
![kali defense login Virtual machine settings](./Screenshots%20/kali-defense-login-vm.png)
![msf login Virtual machine settings](./Screenshots%20/msf-login-vm.png)


---

## **Task 2: Linux Basics and Network Connectivity**

### **1. Check System Information**

* **Screenshot of commands (`uname -a`, `uptime`, `whoami`, `df -h`)**
![screenshot of command uname -a](./Screenshots%20/step1_uname_a%20screenshot.jpg)
![screenshot of command uptime](./Screenshots%20/step1_uptime_screenshot.jpg)
![screenshot of command whoami](./Screenshots%20/step1_whoami_screenshot.jpg)
![screenshot of command df -h](./Screenshots%20/step1_df_h_screenshot.jpg)

* **Brief Explanation of Outputs**

uname -a System information. It indicates that we are running Kali Linux on ARM64 with kernel 6.12.25.  To put it briefly, my M series Mac is running the ARM build natively

uptime - The amount of time it has been on + load. Up 1 min, 1 user, load 0.00, the virtual machine has just started up and is esentially inactive

whoami — Who is currently logged in? Returns sysadmin - You are a regular user; for administrative operations, we can use sudo.

df -h — Usage of the disc. The total amount of 59G in Root is 13G used. Lots of room for tools, screenshots, and scans.

---

### **2. View Network Configuration**

* **Screenshot of `ifconfig` or `ip a` and `ip route`**
![screenshot of command ifconfig](./Screenshots%20/ifconfig_screenshot.png)
![screenshot of command ip route](./Screenshots%20/ip_route_screenshot.png)
* **Explanation of assigned IP and MAC addresses**
My MAC & IP: On eth0, my layer-2 hardware ID is 5e:fa:aa:d7:3a:cd. 192.168.10.11/24 is my IPv4 address, and 192.168.10.1 is my default gateway (from ip route). The hardware identiication of my virtual machine's network card on the local network is its MAC address. Since it's meant to be unique on the LAN, switches utilse it at layer 2 to send me Ethernet frames

My logical address for layer 3 routing is my IP address (192.168.10.11/24).  Since the /24 indicates mask 255.255.255.0, 192.168.10.0–192.168.10.255 is my local subnet.The router that I use to access anything outside the subnet is 192.168.10.1, which is my default gateway.This IP comes from my LAN's DHCP server (or my static configuration) since I'm utilsig bridged networking, which places me on the same network as the other virtual machines so that pings and scans function

* **Does the IP match the expected subnet? Explain why or troubleshoot.**
Is it the subnet that was expected? Yes, I am on the 192.168.10.11/24 network, which corresponds to the testbed design. I'm on the same segment as the other virtual machines because I'm using Bridged (Advanced) networking and this IP originated from my LAN 



---

### **3. Test Connectivity Between VMs**

* **Screenshot of `ping` results between VMs**
![ping from kali attack to metas](./Screenshots%20/step3_part1_screenshot.png)
![ping from metas to defense](./Screenshots%20/step3_part2_screenshot.png)
* **Explanation of success/failure and troubleshooting steps taken**
Pings are functioning now, yes. I receive 14/14 replies with 0% loss and 1 to 1.5 ms round-trip from Kali-Attacker to MS-2, and 15/15 answers with 0% loss from MS-2 to Kali-Defense. One virtual machine was on UTM's NAT network ,whilst the others were on 192.168.10.x, which is why the failures occured earlier.  In order for all of the virtual machines to land in 192.168.10.0/24, I changed them all to Bridged (Advanced) on the same Wi-Fi, deleted any shared adapers, and updated DHCP. By providing the Defence VM a unique MAC, flushing the Attacker's stale ARP, and setting MS-2 to utilise DHCP so it picked up a 192.168.10.x address, I also resolved a clone issue. The pings began to succeed in both directions after confirming with ip a and ip route that each virtual machine had the correct IP and gateway 

---

### **4. Network Scanning with Nmap**

* **Screenshot of `nmap -p 1-1024 <Metasploitable2-IP>`**
![screenshot of nmap command](./Screenshots%20/step4_nmap_screesnhot.jpg)
* **List five open ports and corresponding services**
Five open ports: 21/ftp-legacy file transfer, often cleartext
22/ssh-secure remote shell; prefer keys over passwords
23/telnet-legacy remote login, cleartext
80/http-web server check versions and apps
53/tcp-DNS- name service watch for zone transfer leaks

* **Security risks and attack surface analysis**
Anybody on the LAN might sniff logins since ftp (21) and telnet (23) communicate credntials in cleartext.  Both frequently permit default or weak credntials.

Windows file sharing is exposed by smb (445); it has traditionally been insecure and is frequently misused for credntial relay and lateral movement.  Shares may leak due to setup errors.

http (80) may host CGI or out of date programs the usual route to RCE is by directory traversal, default credntials, or known vulnerabilites.

Although ssh (22) is more secure, it is still often brute forced simple infiltrtion is made possible by weak passwrds or password auth.

Overall the host has a big attack surface disable unneded services, restrict access with a firewall, and use key based ssh only.
---

### **5. Check Running Processes & Active Connections**

* **Screenshot of `ps aux` and `netstat -tulnp` outputs**
![screenshot of ps aux](./Screenshots%20/step5_ps_aux_part1_screenshot.png)
![screenshot of ps aux part 2](./Screenshots%20/step5_ps_aux_part2_screenshot.png)
![screenshot of netstat](./Screenshots%20/step5_netstat_screenshot.jpg)
* **Explanation of any suspicious or unusual findings, with security implications**
For a new boot, the ps aux appears normal. The QEMU guest agent, NetworkManager, polkitd, systemd components, and kernel worker threds make up the majority of it.  Another option is haveged, which only increases kernel entropy. My shell and the ping I was running are the only user tasks.  No suspcious users, no weird binaies from /tmp, and no CPU or RAM usage.

Modem Manager is one item that is superfluous forthe lab; it is innouous, but I could turn it off to reduce the size.  Nothing else appears to be malware or a backdor.

Only the header was printed when netstat was run without sudo.  Since SSH is turned off by default on Kali, I don't anticiate any incoming listeners.  As a precaution, I would do sudo ss -tulpen to make sure there are no listeners or just those I antcipate. If I ever enable sshd, I'll use key based auth and rate limit it.

Security lessons learnt: the attacker's virtual machine's present network attack surface is rather minimal.  I will continue to do the following: keep the system updated, deactivate unnecessary services, switch on a basic host firewall policy if I start expsing anything, and disable extras like ModemManager.
---

### **6. Defense VM Promiscuous Mode**

* **Screenshot of VirtualBox network adapter set to “Allow VMs” (Promiscuous Mode)**
I used UTM
* **Screenshot of terminal showing `PROMISC` enabled for `eth0`**
![screenshot of utm promiscous mode](./Screenshots%20/step6_screenshot.png)
---

# **Submission Checklist**

* **Report files:** `a1_report.md` and `a1_report.pdf`
* **Screenshots folder:** `screenshots/` with all required screenshots
* **Optional extras folder:** `extras/` (scan results, configs, etc.)
* **Final submission:** `Assignment1_lastName.zip` containing all required files

