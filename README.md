# Windows Server Hardening & Baseline Enforcement Toolkit

A modular PowerShell toolkit designed to automate Windows Server security baselines in enterprise environments.  
This project focuses on delivering consistent security configuration, drift detection, and role-specific baseline enforcement across Windows Server workloads.

---

## ✨ Features

### **Role-Aware Baseline Detection**
Automatically identifies installed server roles—Domain Controller, DNS, IIS, RDS, File Server, and Core OS—and applies the correct baselines.

### **JSON-Based Baseline Architecture**
All baselines are structured in JSON for easy review, version control, and extension.

### **Configuration Drift Detection**
Evaluates registry-based security settings and identifies deviations from expected baselines with clear, actionable output.

### **Automated Remediation**
Supports safe, controlled remediation using `ShouldProcess` and `-WhatIf`, enabling secure baseline enforcement.

### **Report Generation**
Produces clean HTML and JSON reports for engineering review, audit processes, or security documentation.

### **Enterprise Security Controls**
Includes real-world hardening items:
- LSA protection  
- LDAP signing  
- SMB signing  
- NTLM/LM restrictions  
- TLS configuration  
- RDP/NLA enforcement  
- Kerberos/PAC validation  

---

## 🚀 Quick Start

Clone the repository:

```powershell
git clone https://github.com/dj-3dub/windows-server-hardening-toolkit.git
cd windows-server-hardening-toolkit
```

Import the module:

```powershell
Import-Module "$PWD/src/WindowsServerHardening.psd1" -Force
```

Confirm available commands:

```powershell
Get-Command -Module WindowsServerHardening
```

---

## 🔧 Architecture Overview

```
 ┌──────────────────────────────────────────────┐
 │              JSON Baseline Files             │
 │   (Role-specific + OS baseline definitions)  │
 └───────────────────┬──────────────────────────┘
                     │ Loaded by module
                     ▼
           ┌──────────────────────────┐
           │   PowerShell Module      │
           │ Get/Test/Remediation     │
           └────────────┬─────────────┘
                        │ Produces results
                        ▼
           ┌──────────────────────────┐
           │     Results Processor    │
           │ Summary • HTML • JSON    │
           └────────────┬─────────────┘
                        │
      ┌─────────────────┴──────────────────┐
      ▼                                    ▼
 HTML Report                         JSON Export
```

---

## 📘 Examples

### **Scan a server using a specific baseline**

```powershell
$results = Test-WSHBaseline -BaselinePath "./baselines/baseline-core-security.json"
$results | Format-Table Name, Status, Severity, CurrentValue, ExpectedValue
```

---

### **Remediate non-compliant items**

Dry run:

```powershell
Invoke-WSHRemediation -BaselinePath "./baselines/baseline-core-security.json" -OnlyNonCompliant -WhatIf
```

Apply changes:

```powershell
Invoke-WSHRemediation -BaselinePath "./baselines/baseline-core-security.json" -OnlyNonCompliant
```

---

### **Automatic role detection (DC, DNS, IIS, RDS, File Server)**

```powershell
./examples/Example-DetectAndScanByRole.ps1
```

This script will:

- Detect installed Windows Server roles  
- Select all applicable baselines  
- Run tests across each baseline  
- Produce summary statistics  
- Export HTML and JSON reports  

---

## 🔒 Security Considerations

- Remediation actions modify registry keys—use `-WhatIf` during validation.
- Administrative privileges are required for scanning and remediation.
- Review baseline definitions before applying them to production systems.
- Always validate changes in a staging or non-production environment.
- Reports may include configuration details; handle them appropriately.

---

## 📄 License

MIT License

---

### **Maintained by Timothy Heverin — Infrastructure Engineering & Automation**
