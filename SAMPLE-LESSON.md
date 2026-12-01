# Free sample lesson: 3.5 NAT Basics, rule order and shadowing

This is one complete lesson from the [FMC & FTD Study Pack](https://whop.com/nizar-tuanku/fmc-ftd-study-pack/?utm_source=github&utm_medium=sample_lesson&utm_campaign=labs), shown exactly as students see it, so you can judge the format before you buy.

- **Video:** [NAT Basics: Auto NAT, Manual NAT, and Rule Order](https://youtu.be/y1L7d1wG1qg)
- **Lab outline in this repo:** [m03-05-nat-basics-rule-order-and-shadowing](labs/m03-05-nat-basics-rule-order-and-shadowing/)
- **Stuck on NAT?** Search the NAT section of the [troubleshooting index](TROUBLESHOOTING.md).

---

**Module 3 · Lesson 3.5** — Reference: Cisco Secure Firewall Management Center Device Configuration Guide 7.6, chapter 22 (PDF pages 1067–1088).

## Why this lesson matters

A single NAT rule in the wrong place can take a whole office offline. A broad rule written for "all inside users" can silently catch traffic that a more specific rule was built for. The firewall does exactly what the rule order tells it to, so most NAT outages are rule-order mistakes, not broken links or ISP problems.

## Key concepts

**What NAT does**
- Rewrites the source and/or destination address (and optionally port) as traffic passes the firewall.
- Lets many private hosts share public addresses, and hides the internal addressing plan from the outside.

**Before you write any NAT rule**
- Inside and outside interfaces are configured, named and up.
- You know which interface each translated flow leaves through.
- The device can route traffic for the mapped (translated) addresses. Check "Routing NAT packets" in the guide for your topology.

**Two ways to configure NAT in FMC**

| | Auto NAT (network object NAT) | Manual NAT (twice NAT) |
|---|---|---|
| Where it lives | Inside a network object | A standalone rule in the NAT policy |
| What it can match | The object as the source | Source **and** destination (and service) in one rule |
| Best for | Simple, one-host or one-subnet translations | Policy NAT, exemptions, complex scenarios |
| Ordering | Sorted automatically by the device | You control the order |

## Rule order: the part that breaks networks

FTD evaluates NAT in three sections, top to bottom. **The first match wins and evaluation stops.**

1. **Section 1 — Manual NAT (before Auto NAT).** Evaluated in the order you place them.
2. **Section 2 — Auto NAT.** Ordered automatically: static rules before dynamic rules, then by how specific the real address is (fewer addresses first), then by IP address, then by object name.
3. **Section 3 — Manual NAT (after Auto NAT).** Evaluated in the order you place them.

**Rule shadowing:** a broad manual rule in Section 1 (for example, PAT for the whole inside subnet) matches before a specific Auto NAT rule in Section 2 is ever checked. The specific rule never takes effect.

## Worked scenario

- Auto NAT rule (Section 2): web server 10.1.10.20 → static to a public address.
- Manual NAT rule (Section 1): whole inside subnet 10.1.0.0/16 → interface PAT.
- Traffic from the web server matches **both**. Section 1 is checked first, so the subnet PAT rule wins and the server is translated to the wrong address.
- **Fix:** move the broad subnet rule to **Section 3 (After Auto NAT)**, or make it exclude the server.

## Lab: reproduce and fix rule shadowing

Use a lab FMC/FTD or a virtual lab, never production.

1. In **Devices > NAT**, create an Auto NAT static rule for a test host (inside → outside).
2. Add a Manual NAT rule in Section 1: inside subnet → outside interface, dynamic PAT.
3. Deploy, then on the FTD CLI run:
   `packet-tracer input inside tcp <host-ip> 12345 <any-public-ip> 443 detailed`
4. Read the NAT phase: note which rule matched and the translated address.
5. Move the Manual NAT rule to "After Auto NAT" (Section 3), deploy, run the same packet-tracer.
6. Confirm the host now uses its own static translation.

## Verification checklist

- [ ] `show nat detail`: rules appear in the section and order you expect, hit counters increase on the right rule.
- [ ] `show xlate`: active translations use the expected mapped address.
- [ ] `packet-tracer ... detailed`: the NAT phase names the rule you intended.
- [ ] No broad Section 1 rule sits above more specific translations.

## Check yourself

1. Which NAT section does FTD evaluate first?
2. Within Section 2, are static or dynamic Auto NAT rules evaluated first?
3. Your specific Auto NAT rule never shows hits. What is the most likely cause?
4. Which CLI command shows exactly which NAT rule a test packet matches?
5. Where should a broad "all inside users" PAT rule usually go?

**Answers:** 1) Section 1, Manual NAT before Auto NAT. 2) Static. 3) A broader rule in Section 1 is shadowing it. 4) `packet-tracer` with `detailed`. 5) Section 3, After Auto NAT, so specific translations are matched first.

---
*Always confirm behavior against the guide for your exact FMC/FTD version. Independent training by Hexward Labs; not affiliated with or endorsed by Cisco Systems.*

## This was 1 of 136 lessons

The [FMC & FTD Study Pack](https://whop.com/nizar-tuanku/fmc-ftd-study-pack/?utm_source=github&utm_medium=sample_lesson&utm_campaign=labs) gives you every lesson in this format, in build order: from registering your first FTD to NAT, access control, VPN, IPS, decryption, HA and clustering, plus an Exam Gap module for 300-710 SNCF. One payment, every future lesson included.

The labs in this repository stay free either way.
