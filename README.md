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
| Conditional Access | Require MFA for admin roles, block legacy authentication | Next |
| Privileged access | PIM: just-in-time activation for admin roles | Planned |
| Posture | Defender for Cloud, Secure Score before/after | Planned |
| Automation | Python scanner for common Azure misconfigurations | Planned |

## What I learned so far

- Personal (consumer) accounts cannot manage Microsoft 365 licensing, so a tenant needs a dedicated work account for administration.
- Licenses cannot be assigned until each user has a usage location.
- Admin accounts should have MFA from the first sign-in.
- Set a budget alert before deploying anything.

## Write-ups

Coming soon: a step-by-step post on securing a fresh Azure tenant.

## Author

Tanishq Moghe - Security engineer focused on cloud security (Azure, Zscaler, Intune, Python automation).
[LinkedIn](https://www.linkedin.com/in/tanishq-moghe)
