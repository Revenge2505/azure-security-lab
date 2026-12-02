# Azure Security Lab

A hands-on lab where I build and harden a Microsoft Azure / Entra ID tenant from scratch, documenting each control the way I would in a real cloud security engagement. Built alongside my SC-500 (Cloud and AI Security Engineer) preparation.

**Status:** In progress (December 2026)

## Goals

| Area | Control | Status |
|---|---|---|
| Cost guardrails | Monthly budget with 50% / 90% alerts | Done |
| Admin separation | Dedicated cloud-only Global Admin instead of a personal account | Done |
| Identity | MFA enforced for the admin account (Microsoft Authenticator) | Done |
| Licensing | Entra ID P2 trial, usage location set for licensed users | Done |
| Conditional Access | CA001: require MFA for 14 admin roles. CA002: block legacy authentication for all users | Done |
| Emergency access | Break-glass account excluded from all Conditional Access policies | Done |
| Privileged access | PIM: just-in-time activation for admin roles | Next |
| Posture | Defender for Cloud, Secure Score before/after | Planned |
| Automation | Python scanner for common Azure misconfigurations | Planned |

## What I learned so far

- Personal (consumer) accounts cannot manage Microsoft 365 licensing, so a tenant needs a dedicated work account for administration.
- Licenses cannot be assigned until each user has a usage location.
- Admin accounts should have MFA from the first sign-in.
- Set a budget alert before deploying anything.
- Security defaults and Conditional Access cannot run together. Build the policies first, then switch security defaults off and the policies on straight away, to keep the unprotected window short.
- Always exclude a break-glass account from Conditional Access so a bad policy cannot lock every admin out.

## Write-ups

Coming soon: a step-by-step post on securing a fresh Azure tenant.

## Author

Tanishq Moghe - Security engineer focused on cloud security (Azure, Zscaler, Intune, Python automation).
[LinkedIn](https://www.linkedin.com/in/tanishq-moghe)
