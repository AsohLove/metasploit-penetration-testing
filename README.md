# Project 02: Metasploit Penetration Testing

## Overview

A practical penetration-testing exercise demonstrating
the exploitation of a vulnerable FTP service on Metasploitable 2.

## Objectives

- Identify a vulnerable network service.
- Research the associated CVE.
- Use Metasploit to validate and exploit the vulnerability.
- Verify the privileges obtained.
- Document findings and remediation.

## Tools

- Kali Linux
- Metasploit Framework
- Metasploitable 2
- Nmap

## Vulnerability

CVE-2011-2523 — Backdoored vsftpd 2.3.4 distribution.

## Results

Successful exploitation produced a Meterpreter session
with root privileges on the target machine.

## Key Evidence

- Successful Meterpreter session.
- Target operating system and architecture.
- Root privilege verification.
- Metasploit session recording.

## Remediation

Remove the compromised software, deploy a trusted
supported version, restrict unnecessary FTP access,
and monitor suspicious network activity.

## Disclaimer

This assessment was conducted in an isolated,
authorized educational lab environment.
