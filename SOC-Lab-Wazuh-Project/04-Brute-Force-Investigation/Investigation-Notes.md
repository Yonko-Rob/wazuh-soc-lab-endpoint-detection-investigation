Brute Force Investigation – Windows Authentication Failure Analysis

Overview
This investigation documents the analysis of failed authentication attempts within the SOC lab environment using Windows Security Event Logs. The objective was to identify and interpret brute force-style login attempts using Event ID 4625.

---

Scenario Description
Multiple failed login attempts were generated against a Windows 10 endpoint. These failed authentication events were captured and forwarded to Wazuh SIEM for analysis.

---

Log Analysis

- Event ID: 4625 (Failed Logon)
- Target User: robin
- Source System Account: WIN-SOC-01$
- Source IP Address: 127.0.0.1
- Workstation Name: WIN-SOC-01
- Logon Type: 2 (Interactive logon)
- Repeated Attempts: 4

---

Findings

- Multiple failed authentication attempts detected within a short time window
- Targeted user account identified (robin)
- Local host generated authentication failures (127.0.0.1)
- Pattern consistent with brute force-style behavior in a controlled environment

---

Wazuh Observations

- Event ID 4625 successfully ingested into SIEM
- Authentication failure events visible in Threat Hunting dashboard
- Log fields parsed and correlated for investigation

---

Outcome

The system successfully detected and logged repeated failed authentication attempts, demonstrating Wazuh's ability to monitor and analyze authentication-based security events.

---

Conclusion
This investigation confirms that Wazuh SIEM provides visibility into failed login activity and supports brute force detection use cases through Windows Security Event log analysis.