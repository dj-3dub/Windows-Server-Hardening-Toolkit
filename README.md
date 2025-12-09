# Windows Server Hardening & Baseline Enforcement Toolkit

A modular PowerShell toolkit designed to automate Windows Server security baselines in enterprise environments.

## ✨ Features
- Role-aware baseline detection (DC, DNS, IIS, RDS, File Server, Core OS)
- JSON-based baseline definitions
- Configuration drift detection
- Automated remediation workflows
- HTML/JSON reporting
- Server role coverage for 2019/2022 roles
- Enterprise security controls: LSA, LDAP signing, SMB signing, TLS, NTLM/LM mitigation

## 🚀 Quick Start
```powershell
git clone https://github.com/dj-3dub/windows-server-hardening-toolkit.git
Import-Module "$PWD/src/WindowsServerHardening.psd1" -Force
```

## 🔧 Architecture Diagram
```
 ┌───────────────────────────────┐
 │  JSON Baselines (Registry)    │
 └──────────────┬────────────────┘
                │ Loaded
                ▼
      ┌─────────────────────┐
      │  PowerShell Module  │
      │  (Get/Test/Invoke)  │
      └──────────┬──────────┘
                 │ Results
                 ▼
      ┌─────────────────────┐
      │  Results Processor  │
      └──────────┬──────────┘
                 │ Exports
   ┌─────────────┴─────────────┐
   ▼                           ▼
HTML Report              JSON Report
```

## 📘 Examples

### Scan Server
```powershell
$results = Test-WSHBaseline -BaselinePath "./baselines/baseline-core-security.json"
```

### Remediate
```powershell
Invoke-WSHRemediation -BaselinePath "./baselines/baseline-core-security.json" -OnlyNonCompliant
```

### Auto-Detect Roles
```powershell
./examples/Example-DetectAndScanByRole.ps1
```

## 🔒 Security Considerations
- Remediation modifies registry keys—use `-WhatIf` in testing.
- Run as administrator on Windows Server.
- Baselines should be reviewed before enforcement.
- Sensitive systems should test in staging prior to rollout.
