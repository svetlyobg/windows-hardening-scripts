# Windows Hardening Scripts

![License](https://img.shields.io/github/license/svetlyobg/windows-hardening-scripts)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/windows-hardening-scripts)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/windows-hardening-scripts)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/windows-hardening-scripts)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/windows-hardening-scripts)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/windows-hardening-scripts)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

![Windows Hardening Scripts](windows-hardening-scripts.png)

---

## Български

Колекция от скриптове и конфигурационни файлове за повишаване на сигурността (hardening) на **Windows 10**, **Windows Server 2019** и **AWS WorkSpaces**, базирани на DISA STIG и добри практики за защита на Windows среди.

Това хранилище е форк на [atlantsecurity/windows-hardening-scripts](https://github.com/atlantsecurity/windows-hardening-scripts).

### Структура на хранилището

```text
windows-hardening-scripts/
├── .gitignore
├── aws-workspaces-windows-hardening.cmd
├── chrome.reg
├── CLAUDE.md
├── hosts
├── LICENSE
├── README.md
├── Windows-10-Hardening-script.cmd
├── windows-hardening-scripts.png
└── windows-server-2019-hardening-script.cmd
```

### Включени файлове и възможности

Скриптовете не приемат параметри от командния ред — настройват се чрез преглед и редактиране/коментиране на секциите (отбелязани с `EDIT` в кода) преди изпълнение.

| Файл | Целева среда | CLI параметри | Какво прави |
| --- | --- | --- | --- |
| `Windows-10-Hardening-script.cmd` | Windows 10 | Няма | Създава точка за възстановяване; спира DCOM, SMBv3 компресия, SMBv1, NetBIOS over TCP/IP, PowerShell v2, WSH и IPv6; променя рискови файлови асоциации към `txtfile`; настройва Windows Defender (sandboxing, PUA, ASR правила, Controlled Folder Access, Network Protection, Exploit Protection); защитава MS Office, Edge, Chrome и Adobe Reader DC; втвърдява LSASS (`RunAsPPL`), SCHANNEL/.NET TLS и WinRM/RPC; блокира изходящи връзки за LOLBins през Windows Firewall; увеличава Event логовете и включва PowerShell/Auditpol одит; прилага настройки за поверителност и премахва предварително инсталирани UWP приложения. |
| `windows-server-2019-hardening-script.cmd` | Windows Server 2019 | Няма | DISA STIG-ориентиран скрипт: рискови файлови асоциации, спиране на SMBv3 компресия, SMBv1, NetBIOS over TCP/IP, PowerShell v2, WSH и IPv6; Windows Defender/ASR/Exploit Protection; LSASS (`RunAsPPL`), SMB/LDAP подписване, ClickOnce, WinRM/RPC, SCHANNEL/.NET TLS; блокиране на LOLBins през Windows Firewall; AutoRun, Explorer и биометрия; Edge/IE политики; разширено Event/PowerShell/Auditpol логване. Не включва Office, Chrome, Adobe Reader, Win10 поверителност и премахване на UWP приложения. |
| `aws-workspaces-windows-hardening.cmd` | AWS WorkSpaces (Windows) | Няма | Адаптиран за AWS WorkSpaces: точка за възстановяване, DCOM и файлови асоциации, SMBv3 компресия, Defender/ASR/Exploit Protection, Office, OS/мрежови политики (вкл. IPv6, SMB/LDAP подписване, WSH, WinRM/RPC, LSASS `RunAsPPL`), LOLBins firewall правила, Edge/IE/Chrome, Adobe Reader DC STIG и Event/PowerShell/Auditpol логване. Пропуска премахването на NetBIOS/PowerShell v2/SMBv1 optional features, ClickOnce, SCHANNEL, Win10 поверителност и UWP приложения. |
| `chrome.reg` | Google Chrome (Windows) | Няма | Самостоятелен Registry файл (`HKLM\Software\Policies\Google\Chrome` и `Update`), прилагащ политики за сигурност/поверителност, блокиране на `javascript://*` и принудително инсталиране на uBlock Origin (`cjpalhdlnbpafiamejdnhcphjbkeiagm`). |
| `hosts` | Windows / общ | Няма | Снимка на [StevenBlack/hosts](https://github.com/StevenBlack/hosts) от 17 януари 2021 г. (58 866 уникални домейна за реклами и зловреден софтуер, пренасочени към `0.0.0.0`). |

### Изисквания

- **ОС:** Windows 10, Windows Server 2019 или AWS WorkSpaces (Windows).
- **Права:** Администраторски права (Command Prompt или PowerShell, стартиран като Administrator).
- **Интернет връзка:** Необходима по време на изпълнение на `.cmd` скриптовете за обновяване на сигнатурите на Windows Defender (`MpCmdRun.exe -SignatureUpdate`) и изтегляне на `ProcessMitigation.xml` от Microsoft.
- **System Protection:** Активирана защита на системния дял `C:` за създаване на точка за възстановяване.

### Употреба

1. **Прегледайте избрания скрипт** в текстов редактор и проверете всички редове с `EDIT` и коментирани опции спрямо вашата среда (Active Directory, RDP, споделени папки, антивирусна програма).
2. **Създайте резервно копие или System Restore точка** (на виртуална машина — snapshot).
3. **Изпълнете скрипта** от Command Prompt, стартиран като Administrator:

```cmd
Windows-10-Hardening-script.cmd
```

За Windows Server 2019 или AWS WorkSpaces:

```cmd
windows-server-2019-hardening-script.cmd
```

```cmd
aws-workspaces-windows-hardening.cmd
```

4. **Импортиране на `chrome.reg`** (по избор, като Administrator):

```cmd
reg import chrome.reg
```

5. **Използване на `hosts`** (по избор): заменете или обединете с `C:\Windows\System32\drivers\etc\hosts`. Тъй като файлът е снимка от януари 2021 г., препоръчително е да изтеглите актуалната версия директно от [StevenBlack/hosts](https://github.com/StevenBlack/hosts).

### Предупреждения

- **Тествайте първо в тестова среда / VM.** Промените са системни и нямат автоматичен механизъм за връщане (rollback).
- **Риск от прекъсване на функционалност:** настройки като Controlled Folder Access, `LMCompatibilityLevel = 5`, спиране на IPv6, асоцииране на `.bat`/`.cmd`/`.ps1` с `txtfile`, блокиране на изходящи връзки за LOLBins и премахване на вградени UWP приложения могат да нарушат корпоративни приложения, Active Directory, споделени ресурси или RDP.
- **Преглеждайте скриптовете преди пускане:** част от оригиналните upstream скриптове съдържат по-стари или агресивни политики (напр. TLS 1.0/1.1 в SCHANNEL или Chrome политики) — адаптирайте ги към актуалните си изисквания за сигурност.
- **Сигурност на логовете:** скриптовете включват разширено логване (PowerShell ScriptBlock, командни редове в Event ID 4688, firewall логове), които могат да съдържат чувствителни данни — ограничете достъпа до логовете и не ги публикувайте.

### Източници и благодарности

- Оригинално хранилище: [atlantsecurity/windows-hardening-scripts](https://github.com/atlantsecurity/windows-hardening-scripts)
- Допълнителни източници, цитирани в скриптовете: [LOLBAS Project](https://lolbas-project.github.io/), [Disassembler0/Win10-Initial-Setup-Script](https://github.com/Disassembler0/Win10-Initial-Setup-Script), [DARKSURGEON](https://github.com/cryps1s/DARKSURGEON), [Home-Security-by-W10-Hardening](https://github.com/teusink/Home-Security-by-W10-Hardening), [StevenBlack/hosts](https://github.com/StevenBlack/hosts).

### Лиценз

Разпространява се под **GNU General Public License v3.0** — вижте файла [LICENSE](LICENSE).

---

## English

A collection of security hardening scripts and configuration files for **Windows 10**, **Windows Server 2019**, and **AWS WorkSpaces**, based on DISA STIG guidance and Windows security best practices.

This repository is a fork of [atlantsecurity/windows-hardening-scripts](https://github.com/atlantsecurity/windows-hardening-scripts).

### Repository Structure

```text
windows-hardening-scripts/
├── .gitignore
├── aws-workspaces-windows-hardening.cmd
├── chrome.reg
├── CLAUDE.md
├── hosts
├── LICENSE
├── README.md
├── Windows-10-Hardening-script.cmd
├── windows-hardening-scripts.png
└── windows-server-2019-hardening-script.cmd
```

### Included Files & Capabilities

The scripts do not take command-line parameters — customize them by reviewing and editing or commenting sections marked `EDIT` before running.

| File | Target OS | CLI Parameters | What It Does |
| --- | --- | --- | --- |
| `Windows-10-Hardening-script.cmd` | Windows 10 | None | Creates a System Restore point; disables DCOM, SMBv3 compression, SMBv1, NetBIOS over TCP/IP, PowerShell v2, WSH, and IPv6; associates risky file extensions with `txtfile`; configures Windows Defender (sandboxing, PUA, ASR rules, Controlled Folder Access, Network Protection, Exploit Protection); hardens MS Office, Edge, Chrome, and Adobe Reader DC; hardens LSASS (`RunAsPPL`), SCHANNEL/.NET TLS, and WinRM/RPC; blocks outbound LOLBins connections via Windows Firewall; enlarges Event Logs and enables PowerShell/Auditpol auditing; applies privacy settings and removes pre-installed UWP apps. |
| `windows-server-2019-hardening-script.cmd` | Windows Server 2019 | None | DISA STIG-aligned subset: risky file associations; disables SMBv3 compression, SMBv1, NetBIOS over TCP/IP, PowerShell v2, WSH, and IPv6; Windows Defender/ASR/Exploit Protection; LSASS (`RunAsPPL`), SMB/LDAP signing, ClickOnce, WinRM/RPC, SCHANNEL/.NET TLS; LOLBins firewall rules; AutoRun, Explorer, and biometrics; Edge/IE policies; extended Event/PowerShell/Auditpol logging. Excludes Office, Chrome, Adobe Reader, Win10 privacy, and UWP app removal. |
| `aws-workspaces-windows-hardening.cmd` | AWS WorkSpaces (Windows) | None | Tailored for AWS WorkSpaces: System Restore point, DCOM and file associations, SMBv3 compression, Defender/ASR/Exploit Protection, Office, OS/network policies (including IPv6, SMB/LDAP signing, WSH, WinRM/RPC, LSASS `RunAsPPL`), LOLBins firewall rules, Edge/IE/Chrome, Adobe Reader DC STIG, and Event/PowerShell/Auditpol logging. Omits NetBIOS/PowerShell v2/SMBv1 optional-feature removal, ClickOnce, SCHANNEL, Win10 privacy, and UWP app removal. |
| `chrome.reg` | Google Chrome (Windows) | None | Standalone Registry file (`HKLM\Software\Policies\Google\Chrome` and `Update`) applying security/privacy policies, blocking `javascript://*`, and force-installing uBlock Origin (`cjpalhdlnbpafiamejdnhcphjbkeiagm`). |
| `hosts` | Windows / General | None | Snapshot of [StevenBlack/hosts](https://github.com/StevenBlack/hosts) from 17 January 2021 (58,866 unique adware/malware domains mapped to `0.0.0.0`). |

### Requirements

- **OS:** Windows 10, Windows Server 2019, or AWS WorkSpaces (Windows).
- **Privileges:** Elevated **Administrator** Command Prompt or PowerShell.
- **Internet access:** Required when running the `.cmd` scripts to update Windows Defender signatures (`MpCmdRun.exe -SignatureUpdate`) and download `ProcessMitigation.xml` from Microsoft.
- **System Protection:** Enabled on drive `C:` for automatic System Restore point creation.

### Usage

1. **Review the target script** in a text editor and adjust any `EDIT` lines and commented policies to match your environment (Active Directory, RDP, file shares, third-party AV).
2. **Create a backup or System Restore point** (or a VM snapshot).
3. **Run the script** from an elevated Command Prompt:

```cmd
Windows-10-Hardening-script.cmd
```

For Windows Server 2019 or AWS WorkSpaces:

```cmd
windows-server-2019-hardening-script.cmd
```

```cmd
aws-workspaces-windows-hardening.cmd
```

4. **Import `chrome.reg`** (optional, as Administrator):

```cmd
reg import chrome.reg
```

5. **Use `hosts`** (optional): copy or merge into `C:\Windows\System32\drivers\etc\hosts`. Because this copy is from January 2021, fetching the latest version directly from [StevenBlack/hosts](https://github.com/StevenBlack/hosts) is recommended.

### Warnings

- **Always test in a staging machine or VM first.** Changes are system-wide with no automated rollback.
- **Potential breakage:** settings such as Controlled Folder Access, `LMCompatibilityLevel = 5`, disabling IPv6, associating `.bat`/`.cmd`/`.ps1` with `txtfile`, blocking outbound LOLBins traffic, and removing built-in UWP apps can disrupt enterprise software, Active Directory, network shares, or RDP.
- **Audit before running:** upstream scripts include legacy or aggressive settings (for example, TLS 1.0/1.1 entries in SCHANNEL or older Chrome policy values) — review and adapt them to your current security baseline.
- **Log sensitivity:** the scripts enable detailed logging (PowerShell ScriptBlock logging, process command lines in Event ID 4688, firewall logs) that may capture sensitive data — restrict log access and never share raw logs publicly.

### Credits

- Upstream repository: [atlantsecurity/windows-hardening-scripts](https://github.com/atlantsecurity/windows-hardening-scripts)
- Additional upstream credits referenced in the scripts: [LOLBAS Project](https://lolbas-project.github.io/), [Disassembler0/Win10-Initial-Setup-Script](https://github.com/Disassembler0/Win10-Initial-Setup-Script), [DARKSURGEON](https://github.com/cryps1s/DARKSURGEON), [Home-Security-by-W10-Hardening](https://github.com/teusink/Home-Security-by-W10-Hardening), [StevenBlack/hosts](https://github.com/StevenBlack/hosts).

### License

Licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE) for details.
