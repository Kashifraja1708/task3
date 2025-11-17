# task3
VULNERABILITY SCAN REPORT

Analyst: Kashif Raja

Date: 2025-11-17

Tool Used: Nessus Essentials

Target: Localhost (127.0.0.1)

Scan Type: Basic Network Scan

Duration: 30 minutes

Scan Summary:

Total Vulnerabilities Found:

Critical: 0

High: 0

Medium: 1

Low: 0

Informational: 18

Key Vulnerability Identified:

Medium Severity

Issue: SMB Signing Not Required on Port 445 (cifs service)

Risk: Allows attackers to perform man-in-the-middle (MITM) attacks.

Recommendation: Enable SMB signing or apply latest Windows patches.

Observations and Fixes:

SMB signing is missing, which can expose the system to MITM attacks.

Informational findings highlight possible exploitable services/configurations.

Simple fixes include enabling SMB signing in Windows security policies, applying security updates regularly, disabling unused services like SMBv1 and NetBIOS, and configuring firewall rules to limit network exposure.
