# Windows 11 Enterprise CIS

## Configure a Windows 11 Enterprise machine to be [CIS](https://www.cisecurity.org/cis-benchmarks/) compliant

### Based on [CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0](https://www.cisecurity.org/cis-benchmarks/)

Remediation role for Windows 11 Enterprise, with an optional [syver](https://github.com/krameff/syver) based audit that runs before and after remediation.

---

## Contents

- [Status](#status)
- [Caution(s)](#cautions)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Customising the Role](#customising-the-role)
- [Domain Members](#domain-members)
- [BitLocker profile](#bitlocker-profile)
- [Audit switches and results (beta)](#audit-switches-and-results-beta)
- [Auditing](#auditing)
- [Documentation](#documentation)
- [Looking for support?](#looking-for-support)
- [Testing](#testing)
- [Credits and Thanks](#credits-and-thanks)

---

## Status

### Public Repository

![Org Stars](https://img.shields.io/github/stars/ansible-lockdown?label=Org%20Stars&style=social)
![Stars](https://img.shields.io/github/stars/ansible-lockdown/Windows-11-CIS?label=Repo%20Stars&style=social)
![Forks](https://img.shields.io/github/forks/ansible-lockdown/Windows-11-CIS?style=social)
![Followers](https://img.shields.io/github/followers/ansible-lockdown?style=social)
[![X URL](https://img.shields.io/twitter/url/https/x.com/AnsibleLockdown.svg?style=social&label=Follow%20%40AnsibleLockdown)](https://x.com/AnsibleLockdown)
![Discord Badge](https://img.shields.io/discord/925818806838919229?logo=discord)
![License](https://img.shields.io/github/license/ansible-lockdown/Windows-11-CIS?label=License)

### Lint & Pre-Commit Tools

![YamlLint](https://img.shields.io/badge/yamllint-Present-brightgreen?style=flat&logo=yaml&logoColor=white)
![Ansible-Lint](https://img.shields.io/badge/ansible--lint-Present-brightgreen?style=flat&logo=ansible&logoColor=white)

### Community Release Information

![Release Branch](https://img.shields.io/badge/Release%20Branch-Main-brightgreen)
![Release Tag](https://img.shields.io/github/v/tag/ansible-lockdown/Windows-11-CIS?label=Release%20Tag&&color=success)
![Main Release Date](https://img.shields.io/github/release-date/ansible-lockdown/Windows-11-CIS?label=Release%20Date)
![Benchmark Version Main](https://img.shields.io/badge/dynamic/yaml?url=https://raw.githubusercontent.com/ansible-lockdown/Windows-11-CIS/main/defaults/main/main.yml&query=$.benchmark_version&label=Benchmark%20Version%20Main)
![Benchmark Version Devel](https://img.shields.io/badge/dynamic/yaml?url=https://raw.githubusercontent.com/ansible-lockdown/Windows-11-CIS/devel/defaults/main/main.yml&query=$.benchmark_version&label=Benchmark%20Version%20Devel)

[![Main Pipeline Status](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Windows-11-CIS/pipeline-main.json)](https://github.com/ansible-lockdown/Windows-11-CIS/actions/workflows/lockdown_workflow.yml)
[![Devel Pipeline Status](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Windows-11-CIS/pipeline-devel.json)](https://github.com/ansible-lockdown/Windows-11-CIS/actions/workflows/lockdown_workflow.yml)

![Devel Commits](https://img.shields.io/github/commit-activity/m/ansible-lockdown/Windows-11-CIS/devel?color=dark%20green&label=Devel%20Branch%20Commits)
![Open Issues](https://img.shields.io/github/issues-raw/ansible-lockdown/Windows-11-CIS?label=Open%20Issues)
![Closed Issues](https://img.shields.io/github/issues-closed-raw/ansible-lockdown/Windows-11-CIS?label=Closed%20Issues&&color=success)
![Pull Requests](https://img.shields.io/github/issues-pr/ansible-lockdown/Windows-11-CIS?label=Pull%20Requests)

### Subscriber Release Information

![Private Release Branch](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-11-CIS/release-branch.json)
![Private Benchmark Version](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-11-CIS/benchmark-version.json)
[![Private Remediate Pipeline](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-11-CIS/pipeline-benchmark_v3.0.0.json)](https://github.com/ansible-lockdown/Private-Windows-11-CIS/actions/workflows/lockdown_workflow.yml)
![Private Pull Requests](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-11-CIS/prs.json)
![Private Closed Issues](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_windows_IaC/badges/Private-Windows-11-CIS/issues-closed.json)

---

## Caution(s)

This role **will make changes to the system** which may have unintended consequences. This is not an auditing tool but
rather a remediation tool to be used after an audit has been conducted.

- Testing is the most important thing you can do. Did we mention testing?
- Check mode is not supported. The role will complete in check mode without errors, but use it with caution.
- This role was developed against a clean install of the operating system. If you are applying it to an existing system,
  review the role for any site specific changes that are needed.
- To use a release version, point to the main branch and the release for the benchmark you wish to work with.
- A `--check` run reports what the role would change; it does not tell you whether the host meets the benchmark. Use the audit for that. The read-only discovery tasks carry `check_mode: false`, so a check run completes. Two things are skipped deliberately: the section 19 user hive load, because `REG LOAD` mounts registry hives, and the pre and post remediation audit, because it runs a real scan and writes result files.

---

## Requirements

**General:**

- Basic knowledge of Ansible. If you are unfamiliar with Ansible, these links help get started:
  - [Main Ansible documentation page](https://docs.ansible.com)
  - [Ansible Getting Started](https://docs.ansible.com/ansible/latest/user_guide/intro_getting_started.html)
  - [Ansible Community Info](https://docs.ansible.com/ansible/latest/community/index.html)
- A functioning Ansible installation (or AWX / Automation Controller), configured and able to reach the target hosts.
- Read through the tasks in this role to understand what each control does. Some tasks are disruptive and can have
  unintended consequences on a live production system. Also familiarise yourself with the variables in
  `defaults/main/main.yml`.

**Technical Dependencies:**

- Windows 11 Enterprise 25H2 - other versions are not supported
- ansible-core 2.16.1 or newer
- Collections listed in [collections/requirements.yml](collections/requirements.yml): `ansible.windows`, `community.windows`, `community.general`
- If using the audit: access to download or add the syver binary and audit content to the system (other options are
  available for getting the content onto the host)
- pywinrm or pypsrp on the controller
- passlib on the controller

---

## Quick Start

Install the collections, then point a playbook at the role:

```sh
ansible-galaxy collection install -r collections/requirements.yml
```

```yaml
- name: Apply CIS hardening
  hosts: windows11_hosts
  roles:
    - role: Windows-11-CIS
```

The repository includes a ready made `site.yml` that targets `all` hosts, or the hosts passed in the `hosts` variable:

```sh
ansible-playbook -i inventory site.yml -e hosts=windows11_hosts
```

To run the audit before and after remediation, set `setup_audit: true` and `run_audit: true` (see [Auditing](#auditing)).

---

## Customising the Role

This role is designed so that the end user should not have to edit the tasks themselves. All customising should be done
by overriding variables from `defaults/main/main.yml` (remediation) and `defaults/main/audit.yml` (audit), for example
in `group_vars`, `host_vars` or with extra vars in the project, job or workflow.

- Every control has a toggle named after its ID, for example `win11cis_rule_1_1_1`, so individual controls can be
  switched off.
- Each section can be switched off with `win11cis_section1` to `win11cis_section19`.

### Matching a Security Level

It is possible to only run level 1 or level 2 controls for CIS. This is managed using tags:

- level1-corporate-enterprise-environment
- level2-high-security-sensitive-data-environment
- level1-bitlocker
- level2-bitlocker
- bitlocker

Select a level with `--tags`, for example `--tags level1-corporate-enterprise-environment`.

The level variables in `defaults/main/audit.yml` also need to reflect this, as they control the testing that takes place if
you are using the audit component.

### Tags

There are many tags available for added control precision. Each control has its own set of tags noting what level, what
OS element it relates to, whether it is a patch or audit, and the rule number. NIST references follow a specific
conversion format for consistency and clarity.

Below is an example of the tag section from a control within this role. Using this example, if you set your run to skip
all controls with the tag `account_policies`, this task will be skipped. The opposite can also happen where you run only controls
tagged with `account_policies`.

```yaml
  tags:
    - level1-corporate-enterprise-environment
    - patch
    - manual
    - rule_1.2.3
    - account_policies
    - NIST800-171_3.1.18
    - NIST800-171_3.1.8
    - NIST800-53R5_AC-19
    - NIST800-53R5_AC-7
```

**Conversion format for NIST references:**

1. Standard prefix: all references are prefixed with "NIST".
2. Standard types:
   - "800-53" references are formatted as NIST800-53.
   - "800-53r5" references are formatted as NIST800-53R5 (with 'R' capitalised).
   - "800-171" references are formatted as NIST800-171.
3. Details:
   - Section and subsection numbers use periods (.) for numeric separators.
   - Parenthetical elements are separated by underscores (_), e.g., IA-5(1)(d) becomes IA-5_1_d.
   - Subsection letters (e.g., "b") are appended with an underscore.

---
## Domain Members

Account Policy is domain scoped. The Default Domain Policy overwrites local `[System Access]` at every Group
Policy refresh, so section 1 cannot hold on a domain joined host - anything applied locally reverts within about
two hours, and an audit run straight afterwards reports a compliance that does not last.

Measured on a workstation joined to a Server 2025 domain:

| setting | hardened standalone | on joining | after re-remediation | after `gpupdate /force` |
|---|---|---|---|---|
| Minimum password length | 14 | 7 | 14 | 7 |
| Maximum password age | 365 | 42 | 365 | 42 |
| Lockout threshold | 10 | Never | Never | Never |
| Force user logoff | Never | 0 | 0 | 0 |

The fourth column is why the role no longer tries: prelim detects a domain joined host and skips the ten
secedit backed controls in section 1, warning rather than applying a setting that will not survive. Set them in
the Default Domain Policy instead. 1.1.6 is a genuine registry value and still applies.

### Controls the domain overrides

On a domain joined host these are set by the Default Domain Policy, so the role does not apply them and the
audit reports them as skipped, with the reason as the test's `skip-reason`. Both decide from the host itself:
the role from its prelim facts, the audit from `run_audit.ps1`, which reads
`Win32_ComputerSystem.PartOfDomain` and passes `win11cis_domain_joined` inline.

| Control | Setting | Why the domain wins | Role | Audit |
|---|---|---|---|---|
| 1.1.1 - 1.1.5, 1.1.7 | Password policy | Default Domain Policy sets `[System Access]` | Skipped, with a warning | Skipped, with the reason |
| 1.2.1 - 1.2.4 | Account lockout policy | Default Domain Policy sets `[System Access]` | Skipped, with a warning | Skipped, with the reason |
| 2.3.11.6 | Force logoff when logon hours expire | Default Domain Policy sets `ForceLogoffWhenHourExpire = 0` | Skipped, with a warning | Skipped, with the reason |
| 1.1.6 | Relax minimum password length limits | Not overridden - a registry value, not account policy | Applied | Asserted |

Set the skipped controls in the Default Domain Policy. On a standalone host every one of them is applied and
asserted as normal.

Nothing else is affected. On the same host a full cycle took the audit from 34 failures to 6, remediating LAPS,
the Domain firewall profile, Group Policy processing, domain sign-in, NetBIOS and multicast, WDigest.

LAPS (18.9.25.x) is the only section that needs a domain: Windows LAPS does not support standalone computers, so
the role and the audit skip it there. Everything else, including 2.3.6 Domain Member and the 9.1 Domain firewall
profile, is a registry setting and is applied and asserted on standalone and domain joined hosts alike. The
BitLocker controls follow `win11cis_bitlocker`, whatever the domain state.

---
## BitLocker profile

BitLocker (BL) is an optional CIS profile for hosts that use BitLocker drive encryption. Its controls run only
when `win11cis_bitlocker` is true (default false, in `defaults/main/main.yml`), and the audit asserts them on
the same switch, so the two always agree. Several of them set how the drive unlocks - a startup PIN with the
TPM, for example - so turn it on deliberately. The bitlocker tags select within the profile; they do not enable
it on their own.

---
## Audit switches and results (beta)

**The audit component is in beta while we gather feedback.** It is usable and its results are meaningful, and we
would like to hear how it behaves on your estate. Please raise an issue, or come and talk to us on the
[Discord Server](https://www.lockdownenterprise.com/discord). Remediation is unaffected - `run_audit` and
`setup_audit` both default to `false`, so none of this runs unless you ask for it.

The audit is a set of syver specs that assert the effective state of every control. It is driven from this
role's own variables, so it tests what the role was asked to do rather than a separate copy of the settings.

### Switches

| Variable | Default | Effect |
|---|---|---|
| `setup_audit` | `false` | Place the syver binary and the audit content on the host |
| `run_audit` | `false` | Run the audit before and after remediation |
| `audit_only` | `false` | Run the pre-remediation audit, then stop without remediating |
| `fetch_audit_output` | `false` | Collect the result files after the run |

```bash
# stage the binary and content, remediate nothing
ansible-playbook site.yml -e setup_audit=true

# audit the host and stop
ansible-playbook site.yml -e run_audit=true -e audit_only=true

# remediate with a before and after audit
ansible-playbook site.yml -e run_audit=true
```

### The audit binary

`syver.exe` is never committed to this repository. The default `get_audit_binary_method: download` fetches it
from the public release named in `audit_bin_version` and verifies the published SHA256. Keep that digest set:
`win_get_url` checks it, and that check is what stands between a compromised mirror and every audited host
running someone else's binary elevated. No Windows ARM64 asset is published, so `ARM64_checksum` is deliberately
empty and a download on such a host fails the lookup rather than fetching an amd64 binary.

To supply your own build instead, set `get_audit_binary_method: copy` and point `audit_bin_copy_location` at it;
it defaults to `syver-windows-amd64.exe` in this role directory.

The audit content comes from `audit_conf_source`, which defaults to the sibling `Windows-11-CIS-Audit` checkout
on the controller. `git` and `get_url` are also supported; `git` needs Git for Windows on the managed node.

### Reading the results

The post-remediation audit runs **after** the reboot in `post.yml`, because many Windows CIS settings do not take
effect until then. When `skip_reboot` is `true` (the default) and a reboot was required, some controls are applied
but not yet in effect - the audit prints a warning saying so. Those failures are pending, not genuine; re-run the
audit after a reboot to confirm.

A summary is also written to `C:\ProgramData\ansible\facts.d\compliance_facts.json`. Windows has no default
`fact_path`, so to read it back you must pass one, and note it appears as `ansible_compliance_facts` rather than
under `ansible_local` as it would on Linux:

```yaml
- ansible.windows.setup:
      fact_path: 'C:\ProgramData\ansible\facts.d'
      gather_subset: ['local']
- ansible.builtin.debug:
      var: ansible_compliance_facts
```

---

## Auditing

This can be turned on or off with the variables `setup_audit` and `run_audit` in `defaults/main/audit.yml`. The value
is false by default, please refer to the wiki for more details. The role passes its variables to the audit, so only the
controls that are enabled in the role are checked.

The audit uses a small go binary called [syver](https://github.com/krameff/syver), the continuation of
[goss](https://github.com/krameff/goss), along with the relevant configurations to check, without the need for
infrastructure or other tooling. It is a quick, lightweight check of both
the configuration and the live/running settings, which aims to remove
[false positives](https://www.mindpointgroup.com/blog/is-compliance-scanning-still-relevant/) in the process.

Syver replaces goss as it is a signed fork that is regularly updated, and it reads the same goss audit content unchanged.

Refer to [Windows-11-CIS-Audit](https://github.com/ansible-lockdown/Windows-11-CIS-Audit).

---

## Documentation

- [Read The Docs](https://ansible-lockdown.readthedocs.io/en/latest/)
- [Getting Started](https://www.lockdownenterprise.com/docs/getting-started-with-lockdown#GH_AL_WINDOWS_11_cis)
- [Customizing Roles](https://www.lockdownenterprise.com/docs/customizing-lockdown-enterprise#GH_AL_WINDOWS_11_cis)
- [Per-Host Configuration](https://www.lockdownenterprise.com/docs/per-host-lockdown-enterprise-configuration#GH_AL_WINDOWS_11_cis)
- [Getting the Most Out of the Role](https://www.lockdownenterprise.com/docs/get-the-most-out-of-lockdown-enterprise#GH_AL_WINDOWS_11_cis)
- [Changelog](./ChangeLog.md)

---

## Looking for support?

[Lockdown Enterprise](https://www.lockdownenterprise.com#GH_AL_WINDOWS_11_cis)

[Ansible support](https://www.mindpointgroup.com/cybersecurity-products/ansible-counselor#GH_AL_WINDOWS_11_cis)

### Community

On our [Discord Server](https://www.lockdownenterprise.com/discord) to ask questions, discuss features, or just chat with other Ansible-Lockdown users

### Contributing

Bug reports and feature requests are welcome from everyone, please raise an issue.

Pull requests are accepted from approved contributors only. To be onboarded, join the [Discord Server](https://www.lockdownenterprise.com/discord) and request contributor access. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full process.

---

## Testing

### Pipeline Testing

Automated tests run on pull requests into devel:

- self-hosted runners using OpenTofu
- ansible collections pulled at the latest version from the requirements file
- the audit runs using the devel branch

---

## Credits and Thanks

Massive thanks to the fantastic community and all its members.

This includes a huge thanks and credit to the original authors and maintainers.

Mark Bolwell, George Nalen, Steve Williams, Fred Witty
