# Lab: Fix a VPN that is up but passes nothing, with identity NAT

Video: [Identity NAT and Translation Exemptions](https://youtu.be/XR6_VwLP4JA)

> **Use a lab FMC/FTD or a virtual lab, never production.**

## Scenario

A site-to-site VPN between a lab site and a remote lab peer shows as up, but no application traffic crosses it. The inside network also has a broad interface PAT rule for internet access. Find out why the traffic fails and fix it without breaking internet access for the inside users.

![Lab topology](topology.svg)

## Full lab

The goal, prerequisites, task list, step-by-step solution, verification checklist and troubleshooting table for this lab are in lesson 3.8 of the [Cisco Secure Firewall (FMC & FTD) Study Pack](https://whop.com/nizar-tuanku/fmc-ftd-study-pack/?utm_source=github&utm_medium=lab&utm_campaign=fmc-pack-m03-08).

---
*Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*
