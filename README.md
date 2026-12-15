# FreeRADIUS on Ubuntu · Verifying access after an outage

I tested whether a Cisco router and switch would accept a local sign-in while my Ubuntu authentication server was offline, then return to centralized authentication after recovery.

## Why I used fresh sessions

An open session could survive the outage. It would tell me very little about whether someone could sign in again. I opened a new session on each device at both stages.

| Service state | Router | Switch |
| --- | --- | --- |
| FreeRADIUS stopped | Local sign-in succeeded | Local sign-in succeeded |
| FreeRADIUS restored | RADIUS sign-in succeeded | RADIUS sign-in succeeded |
| Privilege after recovery | 15 | 15 |

![Lab record of router and switch privilege checks after recovery](recovery.png)

## What the evidence establishes

I checked the active account separately from the privilege level. Two accounts can have the same privileges. Seeing level 15 alone would leave the authentication path unverified.

I tested an unavailable server. A reachable server explicitly rejecting a password is a different case, and this test says nothing about whether that rejection would trigger fallback.

[Verification table](verification.md) · [Portfolio case study](https://duncan.coastalritechhelp.com/#linux-radius)
