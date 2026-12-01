# Penetration Testing Assessment

## 1. Project Overview

This project demonstrates a controlled penetration test against
Metasploitable 2 using Kali Linux and the Metasploit Framework.

The objective was to identify and exploit a known vulnerability
in the vsftpd 2.3.4 FTP service.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Target | Metasploitable 2 |
| Target IP | 192.168.56.20 |
| Attacker IP | 192.168.56.10 |
| Service | FTP |
| Port | TCP 21 |
| Framework | Metasploit |

## 3. Vulnerability Identified

- Service: vsftpd 2.3.4
- Vulnerability: Backdoor command execution
- CVE: CVE-2011-2523
- Severity: Critical
- Affected component: Compromised vsftpd 2.3.4 distribution

The FTP banner indicated the presence of vsftpd 2.3.4.
The version alone does not establish that every installation
is vulnerable; the successful exploitation provided additional
evidence in this lab.

## 4. Exploitation Methodology

Metasploit module:

exploit/unix/ftp/vsftpd_234_backdoor

Target configuration:

- RHOSTS: 192.168.56.20
- RPORT: 21
- LHOST: 192.168.56.10

The vulnerability check indicated that the target might be
vulnerable.

The exploit subsequently spawned a Meterpreter session.

## 5. Results and Evidence

Successful exploitation was confirmed.

Target information:

- Hostname: metasploitable.localdomain
- Operating system: Ubuntu 8.04
- Architecture: i686
- Meterpreter: x86/linux

Privilege verification:

getuid:
root

id:
uid=0(root) gid=0(root)

hostname:
metasploitable

This demonstrates successful remote access with root privileges.

## 6. Security Impact

Successful exploitation provided administrative control
of the target machine.

Potential consequences include:

- Unauthorized access to sensitive files.
- Modification or deletion of system data.
- Installation of malicious software.
- Disruption of system availability.
- Further compromise of connected systems.

## 7. Remediation Recommendations

1. Remove the compromised vsftpd installation.
2. Install a trusted, supported FTP service version.
3. Restrict FTP access to authorized systems.
4. Disable unnecessary FTP services.
5. Monitor suspicious connections and unexpected listening ports.
6. Regularly patch and audit exposed services.

## 8. Conclusion

The assessment successfully demonstrated exploitation of
the backdoored vsftpd 2.3.4 service in an isolated lab.

A Meterpreter session was established, and root-level
access was verified.

The exercise demonstrates the importance of service
version assessment, vulnerability validation, access
control, and timely security updates.

## 9. Evidence

See the evidence directory for the Metasploit session
record and supporting screenshots.
