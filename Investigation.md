# Investigation

❗️Before starting, please ensure that you have read the [README.MD](README.md)

### **OVERVIEW**
The goal is to identify the attacker's IP address, compromised account, session details, persistence methods, and executed commands. The investigation focuses on understanding the attack timeline and extracting key indicators for further defense measures.

### **ANALYSIS**
**STEP 1**  
To start, let's find the IP address that the attacker used to carry out the brute force attack. In the context of SSH, we want to use the words `Accepted` or `Failed` for searching.
![alt text](screenshots/1.png)

**STEP 2**  
Let's look at the server accounts that the attacker gained access to.
![alt text](screenshots/2.png)

**STEP 3**  
To find the timestamp when the **attacker logged in** manually to the server and established a terminal session, we need to shift our attention to `wtmp`. I will use a **Python** parser script so that I can properly work with the dump, since wtmp is a binary file. (Such a script will work on any machine architecture, but in some cases you can use `utmpdump` or `last`).
![alt text](screenshots/3.png)

**STEP 4**  
Initially, it would be good to check some lines in the Python script, such as **time zone**. Otherwise, timestamps can slow down many analysis processes.
![alt text](screenshots/5.png)

**STEP 5**  
After rewriting the file "output.tsv", we have an "address of interest", so let's search for it immediately.
![alt text](screenshots/6.png)

**STEP 6**  
SSH login sessions are tracked and assigned a session number upon login. So let's find the **session number**
![alt text](screenshots/7.png)

**STEP 7**  
The attacker gave higher privileges to some user for a persistence strategy on the server. Let's find that user. There are two approaches. In the first, we correlated timestamps. In the second, we looked for specific actions related to privilege changes.
![alt text](screenshots/8.png)

**STEP 8**  
Let's see when the attacker first **disconnected from SSH**. 
![alt text](screenshots/9.png)

**STEP 9**  
And we can see what commands he entered. To read the analysis of bash_history commands, you can find my repository called `Privilege-Escalation-Log-Analysis`
![alt text](screenshots/10.png)

### **CONCLUSION**
All identified attacker activities were successfully extracted and analyzed. The investigation revealed the attacker's IP address, compromised account, login timestamp, SSH session number, persistence account name, sudo command, and session disconnect time.

### **MITIGATION**
➣ SSH services should be configured with rate limiting to block brute force attempts.   
➣ Root login via SSH should be disabled, and key-based authentication enforced.  
➣ User account creation and privilege escalation events must be actively monitored in `auth.log` and `wtmp`.