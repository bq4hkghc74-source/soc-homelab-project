# Windows EVTX Log Analysis (SOC Lab)

## Overview
This project demonstrates how to analyze Windows Security Event Logs (EVTX) using Python in a Linux SOC lab environment.

The objective was to identify and investigate process creation events (Event ID 4688), which are important for detecting potential malicious activity.

---

## Lab Setup
- Windows machine used to generate logs  
- Ubuntu VM used as a SOC analysis environment  
- EVTX log files transferred and analyzed using Python  

---

## Tools Used
- Ubuntu Linux  
- Python  
- python-evtx library  
- Windows Event Viewer  

---

## Detection Summary
The EVTX parser was used to analyze Windows Security logs and identify Event ID 4688 (process creation).

The analysis revealed system-level processes such as:
- lsass.exe  
- services.exe  

These logs demonstrate how process activity is recorded and can be monitored for suspicious behavior in a SOC environment.

---

## Screenshots

### EVTX Parsing Output
![Parser Output](parser_output.png)

### Event Viewer (Event ID 4688)
![Event Viewer](eventviewer_4688.png)

### Python Parser Code
![Parser code](parser_code.png)


---

## Skills Demonstrated
- Windows log analysis  
- Security event investigation  
- Python scripting for log parsing  
- SOC workflow understanding  

---

## Conclusion
This project demonstrates how security analysts can collect, parse, and analyze Windows event logs to identify system activity and potential threats.

---

## Author
SOC Lab Project
