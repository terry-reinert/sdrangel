# SDRangel Security Policy

## Security Posture

SDRangel is an open-source project maintained by volunteers. It is not a commercial product. While reasonable efforts are made to address reported defects and security issues, the project does not provide security guarantees or operate a dedicated security response team.

**SDRangel should be operated in a trusted network environment.**

- Network services, including the Web API and remote-control interfaces, should not be exposed directly to the public internet or otherwise made accessible to untrusted networks.
- Users requiring remote access should use appropriate network security measures, such as VPNs, firewalls, and access controls.
- SDRangel and its plugins have a large dependency footprint, and not all components receive the same level of ongoing maintenance or security review. Input from untrusted sources, including recordings and network streams, should be treated with appropriate caution.

Users are responsible for how they deploy SDRangel, including any decision to expose it to an untrusted network. A vulnerability in the code is still a software defect, and reports are welcome however the affected instance was deployed.

## Reporting a Vulnerability

Please report suspected vulnerabilities privately through GitHub's [Report a vulnerability form](https://github.com/f4exb/sdrangel/security/advisories/new).

If the form is unavailable, open a [GitHub issue](https://github.com/f4exb/sdrangel/issues/new) titled **Request for private security contact** and ask a maintainer how to reach them privately. Please leave technical details out of the issue. The SDRangel discussion group is also public.

Ordinary bugs can be reported as regular GitHub issues.

## What to Include

- **Version and component:** the release tag or commit, operating system, installation method, and affected component or plugin.
- **Configuration:** the settings, input type, network access, or hardware needed to trigger the problem.
- **Behavior and impact:** what happens, who could trigger it, and what they could affect. Say which parts you have tested and which you have inferred from the code.
- **Evidence:** a small example, such as a log excerpt, crash trace, synthetic I/Q sample, or source reference. Remove credentials and personal information.
- **Proposed fix:** a tested patch, if you have one. This is optional, but it helps.

Please test only on systems and devices you own or have permission to use. If verifying a finding would require live transmission, use a recording or simulated input instead.

## What to Expect

Reports are handled on a best-effort basis, as volunteer time, expertise, and access to hardware allow. The project cannot promise a response time, an investigation or fix for every report, or fixes for older releases.

## Disclosure

Where possible, the aim is to have a fix or mitigation available before technical details are made public, and to request a CVE when appropriate. Please discuss publication timing with a maintainer. These are goals, not guaranteed timelines.

If you would like credit, include the name or handle to use.

## Scope

This policy covers the code, build files, and packaging files maintained in this repository. If a problem involves a hardware driver, external library, or companion project, identify it and describe how it affects SDRangel. A report is still welcome if you are unsure which component is responsible.
