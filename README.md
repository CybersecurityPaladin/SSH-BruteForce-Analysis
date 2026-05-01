
# Brute Force SSH Analysis

### **DISCLAIMER**
<img src="screenshots/DISCLAIMER.png" width="200">

### **OVERVIEW**
This is a companion README for the detailed walkthrough. It provides a high-level summary of the investigation conducted on the *Brutus* Sherlock challenge from Hack The Box.

### **SCENARIO**
After gaining access to the server, the attacker performed additional activities, which we can track using auth.log. Although `auth.log` is primarily used for brute-force analysis, we will delve into the full potential of this artifact in our investigation, including aspects of privilege escalation, persistence, and even some visibility into command execution.

### **WORKFLOW**
1. **auth.log analysis** — identified attacker's IP address through failed login attempts
2. **Successful login identification** — found compromised root account from attacker's IP
3. **wtmp binary parsing** — used Python script (or utmpdump/last) to extract manual login timestamp
4. **Session number tracking** — located SSH session number assigned to attacker
5. **Persistence user discovery** — identified `cyberjunkie` backdoor account created by attacker
6. **Session disconnect time** — determined when attacker's first SSH session ended
7. **Command execution review** — extracted sudo command used to download malicious script

### **TOOLS**
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT&CK-red?style=for-the-badge&logo)

### **HOW TO USE**

➣ Read the full Investigation for step-by-step analysis.  
➣ Use this README as a quick reference. 

**Enjoy your reading!**  
[Click to read <Investigation.md>](Investigation.md)
