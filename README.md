# FreeRADIUS recovery on Ubuntu

Ubuntu · FreeRADIUS · [Portfolio](https://duncan.coastalritechhelp.com/#linux-radius) · [Duncan Berghorn](https://www.linkedin.com/in/duncanberghorn/)

I needed to keep administrative access to a router and a switch if the authentication server went offline.

## Setup

I ran FreeRADIUS in an Ubuntu virtual machine. Both Cisco devices checked RADIUS first, with a local account available if the service did not respond.

## What I checked

I stopped the service and opened a local session on each device. After restarting it, I logged in again through RADIUS. Both new sessions reported privilege level 15.

![Switch and router privilege checks after restoring FreeRADIUS](recovery.png)

## What I learned

Privilege level shows what the session can do. I checked the active account separately to verify how I had signed in.

This was a learning lab with AI assistance during setup and testing. The results describe my own lab. Device and account details have been omitted where appropriate.

[Review the checks](verification.md)
