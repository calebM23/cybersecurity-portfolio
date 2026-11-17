# Palo Alto Threat Investigation and Control Validation

**Analyst:** Caleb Morrison  
**Context:** November 2026 academic labs in an isolated NETLAB+ environment

## Outcome

I used Palo Alto Threat Logs, ACC dashboards, and browser tests to investigate simulated malicious traffic and validate security controls.

| Test | Observed result |
|---|---|
| Simulated command-and-control traffic | Bredolab.Gen Command and Control Traffic, threat ID 13024 recorded in ACC; critical severity; spyware; source 192.168.0.2; destination 112.137.162.134; action reset-client |
| Custom PDF signature | PDF Exploit, threat ID 42000; high severity; file 17717.pdf; reset-both recorded; the accompanying browser test displayed ERR_CONNECTION_RESET |
| Dynamic domain block list | Yahoo and Google displayed Application Blocked; Facebook's login page loaded as an allowed control |

## Investigation

I generated traffic using the course-provided replay script, located the Bredolab.Gen event in the Threat Log, and reviewed its source, destination, severity, and recorded action. The report's ACC evidence showed one critical Bredolab event alongside two informational TLS evasion entries, supporting prioritization of the critical alert for further review. The Threat Log screenshot below also includes an older informational entry outside that ACC summary.

For the PDF test, I compared the browser connection reset with the custom signature's Threat Log entry. For the domain list, I published block-list.txt containing yahoo.com and google.com to the lab DMZ web server, checked source accessibility, and committed the blocking policy. I then tested both listed sites and an unrelated allowed site to check that enforcement was selective.

## Analyst Assessment

The evidence supports signature detection and the recorded firewall reset actions within these controlled tests. It does not establish endpoint compromise, malware removal, or complete incident containment.

In an operational investigation, my next step would be to review surrounding traffic and endpoint activity for the source host, identify repeated connections, and determine whether escalation was needed.

## Limitations

- The manual content update failed because the lab lacked a valid Threat Prevention license; I do not claim the update succeeded.
- DNS sinkholing was configured but not verified: the test continued returning public IP addresses.
- These Palo Alto exercises were separate from my Wazuh and Security Onion labs. Cross-platform event correlation has not yet been demonstrated.
- Screenshots retain the training appliance's displayed clock. Its timezone and clock accuracy were not independently verified; displayed times are not presented as normalized investigation timestamps.
- The selected screenshots show the fields described in their captions. Uncaptured ports, policy names, and session IDs are not inferred.

## Evidence

These five original screenshots were extracted without alteration from my completed Week 5 evidence report. The report also contains the supporting ACC, configuration, and browser-reset captures described above.

### 1. Bredolab.Gen Threat Log

Source 192.168.0.2, destination 112.137.162.134, destination port 80, application web-browsing, type spyware, critical severity, and reset-client are visible. Threat ID 13024 comes from the report's separate ACC capture.

![Bredolab.Gen critical spyware alert with source, destination, port, application, and reset-client action](evidence/bredolab-threat-log.png)

### 2. Custom PDF signature validation

The detailed view shows PDF Exploit, ID 42000, high severity, and file 17717.pdf. The corresponding visible row shows source 192.168.1.20, destination 192.168.50.10, destination port 80, web-browsing, and reset-both.

![PDF Exploit detailed log with signature ID 42000 and reset-both in the associated row](evidence/pdf-exploit-validation.png)

### 3. Yahoo blocked

The browser address and Application Blocked response document the first listed-domain test.

![Yahoo test showing Application Blocked](evidence/yahoo-blocked.png)

### 4. Google blocked

The second listed domain also returned Application Blocked.

![Google test showing Application Blocked](evidence/google-blocked.png)

### 5. Allowed control

Facebook's login page loaded, demonstrating that the test client retained access to an unrelated site. No Facebook account was used.

![Facebook login page loaded as an allowed browsing control](evidence/facebook-allowed.png)

**Source:** Caleb Morrison, Week 5: Palo Alto Networks Security Lab Evidence Report — All Four Labs, November 2026. Selected evidence: A5, C6, B5, B6, and B7.

[Back to labs](../README.md) · [Back to portfolio](../../README.md)
