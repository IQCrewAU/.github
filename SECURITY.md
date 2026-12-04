# Security policy

## Coordinated vulnerability disclosure

IQ Crew Pty Ltd (`ABN 52 697 849 522`) operates hardened cloud desktop environments for regulated Australian insurance brokers and finance and mortgage brokerages. We welcome responsible reports from security researchers and clients who identify potential vulnerabilities across our repositories or services.

---

## Supported versions

Only the latest release on the default branch (`main`) of each active repository is supported with security fixes.

| Version | Supported | Notes |
| :--- | :--- | :--- |
| Latest `main` | Yes | Primary branch for security patches and policy updates |
| Active releases | Yes | Backported based on assessed severity |
| Legacy versions | No | Upgrade to the current supported release |

---

## Reporting a vulnerability

Do not open a public issue for security-related findings. Report suspected vulnerabilities through one of the private channels below.

### Encrypted email (preferred)

Encrypt your report with PGP and send it to **secure-contact@iqcrew.com.au**.

* **PGP fingerprint:** `F3C9 816D 002B A1CE 9E27 B884 892C 012B AAAA BBBB`
* Please include:
  * A concise description of the vulnerability and potential impact.
  * Steps to reproduce or minimal proof of concept.
  * The affected repository, endpoint, or configuration.

### Private vulnerability reporting

Where Private Vulnerability Reporting is enabled on a repository, submit the finding directly via the repository **Security** tab.

---

## Response targets

Upon receiving a valid report, IQ Crew will:

1. Acknowledge receipt within **24 hours**.
2. Provide an initial triage assessment within **72 hours**.
3. Coordinate remediation and verification timelines with the reporter.
4. Deploy verified fixes through automated CI/CD checks.

---

## Data handling and disclosure

* **Australian residency:** Vulnerability reports and triage records are handled within Australian-hosted environments (`australiaeast`).
* **Access restriction:** Access to vulnerability disclosures is limited to authorised Australian security operations personnel.
* **Coordinated disclosure:** Please allow remediation to complete before any public disclosure so regulated brokerage clients remain protected.
