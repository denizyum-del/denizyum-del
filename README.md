<img align="right" width="118" src="https://raw.githubusercontent.com/denizyum-del/denizyum-del/main/axelviq.png" alt="AXELVIQ">

# Denys Solomko · AXELVIQ

I run AXELVIQ independently in Prague, Czechia. I test how developers find APIs, check domain configurations and follow integration guides.

[Website](https://axelviq.com/) · [Reproduce the x402 response check](https://github.com/denizyum-del/denizyum-del/blob/main/api-check-2026-12-26.md)

**[Technical report](https://github.com/denizyum-del/denizyum-del/blob/main/AXELVIQ_Review.pdf) · [Contact](mailto:contact@axelviq.com)**

## AXELVIQ Research

[Infra Evidence](https://github.com/denizyum-del/infra-evidence) · 65 public cases with offline Python scoring. A 15-case follow-up asks for exact numerical bounds as well as a verdict. In one run, checking only the verdict missed an incorrect DNS expiry range.

[Review the cases](https://github.com/denizyum-del/infra-evidence/blob/main/cases.txt) · [Reproduce the scores](https://github.com/denizyum-del/infra-evidence#bounds-15)

## Can developers find a registered API?

On 30 November 2026 I [reported a discovery issue](https://github.com/Merit-Systems/agentcash-skills/issues/56) with AXELVIQ’s domain lookup endpoint. Three checks gave different answers.

| Check | What I observed |
| --- | --- |
| Metadata | AgentCash recognized `GET /v1/domain`, x402 v2 and the listed price of 0.03 USDC on Base. |
| Registration | The x402scan registration command reported one success and zero failures. |
| Search | The exact brand search still missed AXELVIQ in the first ten results after re-registration. |

A successful submission did not establish that a developer could find the service. I asked the maintainers about index inclusion and refresh timing. The report leaves the cause open.

[Review the test procedure](https://github.com/denizyum-del/denizyum-del/blob/main/discovery-check.md) · [Get the blank observation sheet](https://github.com/denizyum-del/denizyum-del/blob/main/observations.csv)

## Other work at AXELVIQ

- **Domain monitoring** · Internal acceptance testing of a prototype, including the browser sign-in and sign-out flow. All 38 automated checks passed in the tested version.
- **Document processing** · Comparative research on extraction and export using synthetic files, including nested attachments.
- **Month-end reporting** · Local prototype for validating an intake form and its confirmation screens with synthetic data.

## Working together

For a review, send a public URL, the expected behavior and your preferred deadline to [contact@axelviq.com](mailto:contact@axelviq.com). Please keep private data and access credentials out of the initial message.
