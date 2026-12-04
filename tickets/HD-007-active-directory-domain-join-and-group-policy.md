# HD-007 — Active Directory domain, Windows 11 domain join, and Group Policy

| Field | Detail |
| --- | --- |
| Date | November 25–December 4, 2026 |
| Environment | Ubuntu host; QEMU/KVM with libvirt; Windows Server 2025 Standard Evaluation; Windows 11 Enterprise Evaluation |
| Classification | Controlled, self-directed home-lab exercise |
| Scenario | Build an isolated AD DS domain, authenticate a standard domain user on Windows 11, and test an OU-linked user GPO |
| Outcome | **Passed:** domain, DNS and domain discovery verified; workstation domain join and domain-user sign-in confirmed; Control Panel restriction enforced and listed in `gpresult` |

## 1. Objective

Practice the tasks used in a Windows help-desk / junior systems-administration workflow: configure a domain controller, validate DNS and AD DS health, join a client computer, manage a standard user in an organizational unit (OU), and apply and troubleshoot Group Policy.

This was a **personal training environment**, not a production AD deployment or employer help-desk ticket. Commands were executed by the lab operator with AI-assisted guidance; outcomes below are limited to the observed command output and screenshots.

## 2. Environment and network

| Component | Configuration |
| --- | --- |
| Domain controller VM | `IT-AD-Server2025`, hostname `HD007-DC01` |
| Domain | `ad.hd007.test` (`HD007` NetBIOS name) |
| Server address | `192.168.150.10/24`, DNS `192.168.150.10`; no default gateway |
| Server roles | Active Directory Domain Services and DNS Server |
| Libvirt lab network | `hd007-ad-lab`, bridge `virbr1`, `192.168.150.0/24`; no libvirt forwarding or DHCP configured |
| Replacement client VM | `IT-HD007-Win11-Client` |
| Client lab address | `192.168.150.20/24`, lab DNS `192.168.150.10` |
| Client connectivity | Dedicated lab NIC plus separate libvirt `default` NAT NIC for internet access |

**Isolation boundary:** The *domain controller* has only the dedicated lab NIC. The Windows 11 client also has a NAT NIC, so the overall client is **not** an offline or fully isolated endpoint. The lab network itself has no external forwarding configured.

Windows 11 Enterprise Evaluation was installed in a fresh Q35/UEFI VM with emulated TPM 2.0 and a new 80 GiB virtual disk. The previous Windows 11 help-desk VM was preserved rather than overwritten.

## 3. Build and validate the domain controller

The operator:
1. Created and activated the `hd007-ad-lab` libvirt network; verified its XML contained no `<forward>` or DHCP definition.
2. Added the lab NIC, assigned `192.168.150.10/24`, and verified connectivity with `Test-NetConnection 192.168.150.1` (`PingSucceeded: True`).
3. Renamed Windows Server to `HD007-DC01` and successfully installed AD DS management tools.
4. Disabled DNS registration on the temporary NAT NIC, enabled it on the lab NIC, configured the lab NIC to use `192.168.150.10` as DNS, and removed the server's NAT NIC.
5. Ran `Test-ADDSForestInstallation`; the operation returned `Success`. The DNS parent-delegation warning was expected because this is a new isolated test forest.
6. Promoted the server with `Install-ADDSForest` and verified the resulting domain using `Get-ADDomain`.

Selected commands used:

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Test-ADDSForestInstallation -DomainName "ad.hd007.test" -DomainNetbiosName "HD007" -InstallDns
Install-ADDSForest -DomainName "ad.hd007.test" -DomainNetbiosName "HD007" -InstallDns
Get-ADDomain
Get-Service NTDS,DNS,Netlogon
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.ad.hd007.test" -Type SRV -Server 192.168.150.10
dcdiag /test:DNS /DnsBasic
```

**Observed validation:**
- `Get-ADDomain`: `DNSRoot: ad.hd007.test`, `NetBIOSName: HD007`, `DomainMode: Windows2025Domain`, and `HD007-DC01.ad.hd007.test` as the PDC Emulator.
- `Get-Service`: **NTDS, DNS, Netlogon all Running**.
- DNS SRV lookup: returned `hd007-dc01.ad.hd007.test`, with an A record of `192.168.150.10`.
- `dcdiag`: **Connectivity passed; DNS passed** for the domain controller and enterprise domain.

## 4. Join and validate Windows 11

The replacement client received a second NIC connected to `hd007-ad-lab`, static address `192.168.150.20/24`, and DNS server `192.168.150.10`. The existing NAT NIC was left connected. The original Windows 11 VM was kept shut down during the work to avoid reusing the same lab IP.

Commands used on Windows 11:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.150.20 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 192.168.150.10
Test-NetConnection 192.168.150.10 -Port 389
nltest /dsgetdc:ad.hd007.test /force
Add-Computer -DomainName "ad.hd007.test" -Credential (Get-Credential) -Restart
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
```

**Observed validation:** LDAP port 389 returned `TcpTestSucceeded: True`; `nltest` completed successfully; the operator confirmed `PartOfDomain: True` and `Domain: ad.hd007.test` after the join. A connectivity test by itself would not prove successful authentication, so domain membership and a real domain login were separately checked.

## 5. Create a standard user and confirm domain authentication

In AD DS, the operator created `OU=HD007-Users,DC=ad,DC=hd007,DC=test` and a test account `LabUser01`. The account initially appeared as `Enabled: False`. After an administrator reset its password and enabled the account, `Get-ADUser` verified `Enabled: True` and a new `PasswordLastSet` timestamp.

Selected administrative commands:

```powershell
New-ADOrganizationalUnit -Name "HD007-Users" -Path "DC=ad,DC=hd007,DC=test"
Get-ADUser -Identity "LabUser01" -Properties PasswordLastSet |
    Select-Object Name,SamAccountName,Enabled,PasswordLastSet
```

On the client, the operator signed in using the **standard domain account** `HD007\LabUser01` and ran:

```powershell
whoami
```

The result was **`hd007\labuser01`**, confirming the interactive domain-user login. No passwords or recovery secrets are included in this repository.

## 6. Configure, enforce, and verify a user Group Policy

Using Group Policy Management on the server, the operator created **`HD007 - Control Panel Restriction`** and linked it to the **`HD007-Users` OU**.

Configured policy:

`User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings → Enabled`

On Windows 11, while signed in as `HD007\LabUser01`, the operator ran:

```powershell
gpupdate /force
gpresult /r /scope user
```

**Observed validation:**
- `gpupdate /force` reported that computer and user policy updates completed successfully.
- Launching Control Panel using `control` displayed the Windows restrictions message: **“This operation has been cancelled due to restrictions in effect on this computer. Please contact your system administrator.”**
- `gpresult /r /scope user` listed **`HD007 - Control Panel Restriction`** under **Applied Group Policy Objects**, with `HD007-DC01.ad.hd007.test` as the server applying Group Policy.
- **Follow-up Windows Settings test (December 4):** In the same domain-user session, `Start-Process "ms-settings:"` failed with **“The app didn't start.”** A separate **Windows + I** keyboard-shortcut test produced **no visible response**, as reported by the operator. Taken together with the linked/applied GPO and the explicit Control Panel restriction message, these observations are consistent with Settings access being blocked by the intended user policy.

This verifies a user policy applying to the test OU account and observed inability to launch Settings through two entry points. **Neither Settings attempt showed an explicit policy-denial message; causation was not independently isolated.** Enforcement for users outside the OU and other Settings entry points was not tested.

## 7. Recovery exercise and evidence limits

The earlier VM `IT-HelpDesk-Win11` failed to boot with error `0xc0000001`. Startup Repair, Safe Mode, read-only SFC/DISM/CHKDSK checks, update rollback, and an EFI boot-file rebuild did **not** restore startup. The root cause was **not established**. The virtual disk was preserved, and a separate copy was validated with `qemu-img compare` (`Images are identical`).

Instead of overwriting the original, the operator installed the replacement `IT-HD007-Win11-Client` VM. Before domain join, its disk was copied and compared successfully; its VM XML was exported; and its UEFI NVRAM and emulated TPM state were copied and compared while powered off. The recovery copy was **not restore-tested**.

The tests summarized above are supported by the operator's command outputs and screenshots from the lab session. Raw screenshots were **not added to this public repository**, so this case study provides a reproducible procedure and bounded observations rather than downloadable image evidence. No penetration testing, production hardening, high-availability, multi-DC replication, or cross-domain trust testing was performed.

## 8. Skills practiced

- Creating a libvirt isolated network and assigning static IPv4/DNS
- Installing AD DS, creating a test forest, and validating domain-controller DNS/SRV records
- Joining Windows 11 to an Active Directory domain
- Creating an OU and troubleshooting a disabled standard-user account
- Testing real domain authentication
- Creating, linking, applying, and verifying a user GPO
- Preserving and comparing VM disk images and UEFI/TPM state
- Distinguishing directly verified results from unconfirmed causes and untested scenarios

## References

- [Microsoft — Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Microsoft — gpresult](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)
- [Microsoft — gpupdate](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate)
- [Libvirt — Network XML format](https://libvirt.org/formatnetwork.html)

[Back to Windows IT Help Desk Lab](../README.md)
