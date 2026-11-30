# 300-710 SNCF exam checklist (v1.2)

Every topic in the official Cisco 300-710 v1.2 exam outline, mapped to the free hands-on lab in this
repository that practices it. Tick a box when you can do the task without notes.

**Lab coverage: 33 of 39 topics.** Topics marked *no lab yet* are on the list for new labs.

How to use it:

1. Pick a topic and watch the matching lesson in the free [300-710 Study Series](https://www.youtube.com/playlist?list=PLOQcyyK_fdoc).
2. Do the lab on lab equipment or a virtual lab, never production.
3. Tick the box only when the lab's verification checklist passes.

## 1.0 Deployment (30%)

- [ ] **1.1** Secure Firewall modes: routed and transparent: *no lab yet*
- [ ] **1.2** NGIPS modes: passive and inline: *no lab yet*
- [ ] **1.3.a** High availability: port channels: *no lab yet*
- [ ] **1.3.b** High availability: failover: *no lab yet*
- [ ] **1.3.c** High availability: ECMP routing: [ECMP and route tracking](labs/m05-03-ecmp-and-route-tracking/)
- [ ] **1.3.d** High availability: static route tracking: [ECMP and route tracking](labs/m05-03-ecmp-and-route-tracking/), [Policy-based routing and path monitoring](labs/m05-10-policy-based-routing-and-path-monitoring/)
- [ ] **1.3.e** High availability: clustering: [3100/4200 clustering design](labs/m13-01-3100-4200-clustering-design-review/), [3100/4200 clustering operations](labs/m13-02-3100-4200-clustering-configure-and-operate/)
- [ ] **1.4** Virtual appliances, on-premises and cloud management: [FTDv clustering, private cloud](labs/m13-03-ftdv-private-cloud-clustering/), [FTDv clustering on AWS](labs/m13-04-ftdv-aws-clustering/), [FTDv clustering on Azure](labs/m13-05-ftdv-azure-clustering/)

## 2.0 Configuration (30%)

- [ ] **2.1** System settings in the management center: [Change management and deployment preview](labs/m04-04-change-management-and-deployment-preview/)
- [ ] **2.2** Security policies: access control: [Access control decision process](labs/m04-01-access-control-decision-process/), [First access control policy](labs/m04-02-first-access-control-policy-and-inheritance/), [Rule conditions, order and actions](labs/m04-03-access-control-rule-conditions-order-actions/), [Prefilter and fastpath](labs/m04-08-prefilter-fastpath-one-flow/)
- [ ] **2.2** Security policies: DNS: [DNS policy and sinkhole](labs/m04-07-dns-policy-sinkhole-and-umbrella/)
- [ ] **2.2** Security policies: identity: [Identity: from IP to user](labs/m07-01-identity-from-ip-to-user/), [LDAP/AD realms](labs/m07-02-ldap-ad-realms-and-sequences/), [Building identity policies](labs/m07-08-building-identity-policies/)
- [ ] **2.2** Security policies: network analysis: [Network analysis policies](labs/m14-03-advanced-access-control-and-nap/)
- [ ] **2.3.a** Network discovery: [Scoping network discovery](labs/m10-01-scope-network-discovery-deliberately/), [Host identity and Nmap](labs/m10-02-identify-a-quiet-host-with-nmap/)
- [ ] **2.3.b** Application detectors: *no lab yet*
- [ ] **2.3.c** Correlation: [Correlation rule to alert](labs/m16-01-correlation-rule-to-alert/)
- [ ] **2.3.d** Encrypted Visibility Engine: [Encrypted Visibility Engine](labs/m16-02-encrypted-visibility-engine/)
- [ ] **2.4.a** Object management: *no lab yet*
- [ ] **2.4.b** Intrusion rules: [Tuning intrusion rules](labs/m08-03-tune-intrusion-rules-without-losing-context/), [Custom intrusion rules](labs/m08-04-custom-intrusion-rules-headers-direction/), [Payload matching](labs/m08-05-payload-matching-content-bytes-pcre/), [Policy layers and recommendations](labs/m08-07-policy-layers-and-recommendations/)
- [ ] **2.5.a** Device management: certificates, platform settings, health policy: [Certificates and PKI](labs/m06-01-certificates-and-pki-before-vpn/), [SNMP and hardware alarms](labs/m03-04-snmp-and-hardware-alarms-firepower-1000-isa-3000/), [Health policy and alerts](labs/m16-03-health-policy-and-alerts/)
- [ ] **2.5.b** Network settings: NAT: [NAT basics and rule order](labs/m03-05-nat-basics-rule-order-and-shadowing/), [Dynamic NAT and PAT](labs/m03-06-dynamic-nat-and-pat-for-internet-access/), [Static NAT](labs/m03-07-static-nat-and-publishing-services/), [Identity NAT](labs/m03-08-identity-nat-and-translation-exemptions/)
- [ ] **2.5.b** Network settings: QoS: [QoS](labs/m03-11-qos-traffic-priorities-and-limits/)
- [ ] **2.5.b** Network settings: routing: [Virtual routers](labs/m05-02-virtual-routers-separate-routing-domains/), [OSPFv2](labs/m05-04-ospfv2-configuration-and-verification/), [Policy-based routing and path monitoring](labs/m05-10-policy-based-routing-and-path-monitoring/)
- [ ] **2.5.c** Secure access: zero trust network access: [Zero trust application access](labs/m07-09-zero-trust-application-access/)
- [ ] **2.5.c** Secure access: VPN: [Policy-based site-to-site VPN](labs/m06-03-policy-based-site-to-site-vpn/), [Route-based VPN with VTI](labs/m06-04-route-based-vpn-with-vti/), [Remote access VPN basics](labs/m06-07-remote-access-vpn-basic-configuration/), [RA VPN authentication and MFA](labs/m06-10-remote-access-authentication-aaa-certs-mfa/)
- [ ] **2.6** Snort within Threat Defense: [Snort 2 preprocessors](labs/m14-04-snort2-http-dns-ftp-telnet-preprocessors/), [Normalization and defragmentation](labs/m14-07-transport-network-preprocessing-normalization/)

## 3.0 Management and Troubleshooting (25%)

- [ ] **3.1** Troubleshoot with the management center GUI and device CLI: [NAT troubleshooting](labs/m03-10-nat-troubleshooting-through-examples/), [Site-to-site VPN troubleshooting](labs/m06-06-site-to-site-vpn-troubleshooting/)
- [ ] **3.2** Dashboards and reporting: [Dashboards and reports](labs/m16-04-soc-dashboard-and-report/)
- [ ] **3.3** Packet capture, Packet Tracer, firewall engine debug, system support trace: [The four troubleshooting tools](labs/m16-05-four-troubleshooting-tools/)
- [ ] **3.4** Events (connection, discovery, intrusion, malware, unified) and network map: [Follow one host across events](labs/m16-06-follow-one-host-across-events/)
- [ ] **3.5** Device management tools: Security Cloud Control, Device Manager, Management Center: [FMC vs FDM vs Security Cloud Control](labs/m16-07-compare-fmc-fdm-cdfmc/)

## 4.0 Integration (15%)

- [ ] **4.1** Malware Defense: [File policy and malware](labs/m09-01-file-policy-detect-block-and-orphaned-policy/), [Cloud disposition and Secure Endpoint](labs/m09-02-cloud-disposition-and-secure-endpoint/)
- [ ] **4.2** Secure Endpoint integration: [Cloud disposition and Secure Endpoint](labs/m09-02-cloud-disposition-and-secure-endpoint/)
- [ ] **4.3** Threat Intelligence Director: [Trace a TID indicator](labs/m15-02-trace-a-tid-indicator-end-to-end/), [Troubleshoot a TID source](labs/m15-03-troubleshoot-a-tid-source/)
- [ ] **4.4** Cisco XDR for investigations: [Send events to Cisco XDR](labs/m16-08-send-events-to-cisco-xdr/)
- [ ] **4.5** pxGrid integration: [ISE as identity source](labs/m07-05-cisco-ise-identity-source/)
- [ ] **4.6** Rapid Threat Containment: [Rapid Threat Containment](labs/m16-09-rapid-threat-containment-ise/)
- [ ] **4.7** Security Analytics and Logging: [Security Analytics and Logging](labs/m16-10-security-analytics-and-logging/)
- [ ] **4.8** Splunk integration and AI-driven threat intelligence: [Splunk and AI Assistant](labs/m16-11-splunk-and-ai-assistant/)

## Also worth practicing: TLS decryption

- [Decryption rules](labs/m09-05-decryption-rule-exception-before-broad-rule/)
- [Troubleshooting decryption](labs/m09-06-read-the-decryption-evidence/)

## Going further

- Exam outline source: [Cisco 300-710 v1.2 exam topics](https://learningcontent.cisco.com/documents/marketing/exam-topics/300-710-SNCF-v1.2.pdf). Cisco can update it; check the date before you book.
- Studying ISE too? The [300-715 SISE checklist](https://github.com/nizartuanku/ise-labs/blob/main/EXAM-BLUEPRINT.md) maps the identity side.
- Want complete written lessons, worked scenarios and self-check quizzes for each topic in one guided path? See the [Study Pack](https://whop.com/nizar-tuanku/fmc-ftd-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=blueprint).
- Found a wrong mapping or a missing lab you need most? Open an issue.

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco Systems.*
