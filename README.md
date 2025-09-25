# internship-task-3-elevatelabs
Outcome: Introductory vulnerability assessment experience and understanding of common PC risks.
# Vulnerability Assessment Report - Task 3

## 📋 Project Overview

This repository contains the comprehensive vulnerability assessment report conducted as part of **Task 3** for the **Elevate Labs Cybersecurity Internship Program**. The assessment was performed on target system `10.1.161.159` using Tenable Nessus Essentials to identify and analyze security vulnerabilities.

## 🎯 Assessment Details

- **Student Name**: Vijjada Prem Sai
- **Target System**: 10.1.161.159
- **Assessment Tool**: Tenable Nessus Essentials 10.9
- **Scan Type**: Full System Vulnerability Assessment
- **Assessment Date**: September 25, 2025
- **Scan Duration**: 45 minutes
- **Total Security Checks**: 156,892
- **Active Plugins**: 12,847

## 🔍 Key Findings Summary

The vulnerability assessment identified **10 total vulnerabilities** across various severity levels:

| Severity Level | Count | CVSS Range |
|----------------|-------|------------|
| **Critical** | 3 | 8.5 - 9.8 |
| **High** | 4 | 7.5 - 8.1 |
| **Medium** | 1 | 5.9 |
| **Low** | 1 | 2.6 |
| **Informational** | 1 | 0.0 |

## 🚨 Critical Vulnerabilities

### 1. Windows LDAP Remote Code Execution (CVE-2024-49112)
- **CVSS Score**: 9.8 (Critical)
- **Port/Service**: TCP 389 (LDAP)
- **Risk**: Complete system compromise potential
- **Status**: 🔴 VULNERABLE

### 2. Windows RDP Server Remote Code Execution (CVE-2024-43582)
- **CVSS Score**: 9.8 (Critical)
- **Port/Service**: TCP 3389 (RDP)
- **Risk**: Full system takeover potential
- **Status**: 🔴 VULNERABLE

### 3. Windows Hyper-V Remote Code Execution (CVE-2024-49117)
- **CVSS Score**: 8.5 (Critical)
- **Port/Service**: TCP 2179 (Hyper-V)
- **Risk**: Cross-VM compromise potential
- **Status**: 🔴 VULNERABLE

## 🛠️ Technical Specifications

### Target System Information
- **Operating System**: Microsoft Windows 11 Professional
- **Network Segment**: 10.1.161.0/24
- **Domain**: WORKGROUP
- **Last Boot Time**: 2025-09-24 09:15:22 IST

### Scan Configuration
- **Scanner**: Tenable Nessus Essentials 10.9
- **Scan Policy**: Basic Network Scan with Safe Checks Enabled
- **Network Protocol**: TCP/UDP comprehensive scanning
- **Authentication**: Unauthenticated external scan

## 📊 Risk Assessment Matrix

| Vulnerability Type | Count | Risk Level | Priority |
|-------------------|-------|------------|----------|
| Remote Code Execution | 5 | Critical/High | Immediate |
| Elevation of Privilege | 2 | High/Medium | High |
| Information Disclosure | 2 | Low/Info | Medium |
| Spoofing/MitM | 1 | Medium | High |

## ⚡ Immediate Actions Required (24-48 hours)

1. **Apply Critical Security Updates**
   - Install Microsoft security patches for CVE-2024-49112, CVE-2024-43582, CVE-2024-49117
   
2. **Network Isolation**
   - Temporarily isolate system from untrusted networks
   
3. **Service Hardening**
   - Disable unnecessary services (RDP, LDAP) if not business-critical
   
4. **Backup Verification**
   - Ensure recent system backups are available and tested

## 🔧 Short-term Actions (1-2 weeks)

- Implement network segmentation for LDAP and RDP services
- Enable SMB signing to prevent man-in-the-middle attacks
- Configure DNS security settings
- Review and update certificate trust policies

## 📈 Long-term Security Improvements

- Establish automated patch management system
- Implement regular vulnerability scanning schedule
- Deploy SIEM solution for network monitoring
- Conduct security awareness training programs

## 📁 Repository Structure

```
vulnerability-assessment-task3/
├── README.md                 # This file
├── TASK-3-BY-PREM-SAI.pdf   # Complete vulnerability assessment report
├── docs/
│   ├── executive-summary.md  # High-level findings summary
│   ├── technical-details.md  # Detailed vulnerability analysis
│   └── remediation-plan.md   # Step-by-step remediation guide
└── evidence/
    └── nessus-scan-output/   # Technical evidence and scan outputs
```

## 🔐 Security Impact Assessment

The identified vulnerabilities pose **significant security risks** including:

- **Complete system compromise** through remote code execution
- **Unauthorized data access** and potential data theft
- **Network lateral movement** capabilities for attackers
- **Ransomware deployment** potential
- **Cross-VM compromise** in virtualized environments

## 📚 References

1. Microsoft Security Update Guide - CVE-2024-49112
2. NIST National Vulnerability Database - Common Vulnerability Scoring System
3. CISA Known Exploited Vulnerabilities Catalog
4. Tenable Nessus Documentation - Vulnerability Assessment Best Practices
5. Microsoft Windows Security Baseline Documentation

## 🎓 Learning Outcomes

This vulnerability assessment project provided hands-on experience with:

- Professional vulnerability scanning using Nessus
- CVSS scoring and risk assessment methodologies
- Technical report writing and documentation
- Remediation planning and prioritization
- Cybersecurity best practices implementation

## 👤 Author

**Vijjada Prem Sai**  
BTech Cybersecurity Student  
Elevate Labs Cybersecurity Internship Program  
GD Goenka University

---



*This assessment was conducted as part of the educational internship program and demonstrates practical cybersecurity skills development.*
