# Small Business Cybersecurity Defense Lab

**Alan Meireles | A.S. Cybersecurity capstone | 2026**

A controlled virtual environment designed to demonstrate defensive security fundamentals for a simulated small business: network connectivity, service discovery, firewall protection, encrypted remote administration, and authentication log analysis.

## Lab architecture

```mermaid
flowchart LR
    A[Kali Linux<br/>Security testing workstation] <-->|Private virtual network| B[Ubuntu Server<br/>UFW host firewall]
    B --> C[OpenSSH]
    C --> D[Authentication logs<br/>systemd journal]
```

*Diagram reconstructed from the capstone presentation. All testing was performed in the isolated lab.*

## Tools and methods

| Tool | Purpose |
|---|---|
| VirtualBox | Isolated virtual machines and networking |
| Kali Linux | Controlled security validation |
| Ubuntu Server | Simulated business server |
| Nmap | Network and service discovery |
| UFW | Host firewall configuration |
| OpenSSH | Encrypted remote administration |
| systemd journal | SSH authentication log review |

## What I implemented and validated

| Control | Documented outcome |
|---|---|
| Network connectivity | Kali and Ubuntu communicated with 0% packet loss in the recorded connectivity check. |
| Service discovery | Nmap identified TCP port 22 and the OpenSSH service on Ubuntu. |
| Firewall policy | Inbound traffic denied by default; outbound traffic allowed; SSH explicitly permitted. |
| Remote administration | Successful SSH login to the Ubuntu server from the Kali workstation. |
| Security monitoring | Reviewed successful and failed SSH authentication events in the server journal. |

These results are documented in my July 2026 capstone presentation. This is an academic lab, not a production security deployment.

## Troubleshooting and lessons learned

- Virtual machine installation and virtual network settings require careful verification.
- Firewall policy should permit only the services required by the business.
- Testing controls from another machine is useful for verifying expected exposure.
- Authentication logs provide evidence for investigating access attempts.
- Documenting the expected and observed behavior makes troubleshooting repeatable.

## Reproducibility and next steps

The core lab and results above are complete as presented in the capstone. Planned portfolio enhancements include sanitized screenshots, a separate firewall validation exercise, and a monitoring extension using pfSense and Wazuh. These are not represented as completed in the capstone results.

No credentials, real customer data, or production network details are included.

---
[Return to my GitHub profile](https://github.com/alanmeireles)
