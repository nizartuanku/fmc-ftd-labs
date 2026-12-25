# FMC & FTD labs

Hands-on lab scenarios for the **Cisco Secure Firewall (FMC & FTD)** video series on the
[Hexward Labs YouTube channel](https://www.youtube.com/@nizartuanku).

Each lab folder holds the scenario and topology, free to use. Work out the fix or design yourself, then check it against the Study Pack. All environment-specific values are placeholders, so nothing here contains real tenant data or secrets.

> **Use a lab FMC/FTD or a virtual lab, never production.**

## Studying for 300-710 SNCF?

Start with the [300-710 exam checklist](EXAM-BLUEPRINT.md): every v1.2 exam topic mapped to a lab in this repository.

Fixing a live issue instead? The [troubleshooting index](TROUBLESHOOTING.md) (341 symptoms) is part of the Study Pack.

Wondering what the paid notes look like? Read a [free sample lesson](SAMPLE-LESSON.md) (3.5 NAT rule order), complete and unedited.

1. Watch the free video course: [Cisco 300-710 SNCF Study Series](https://www.youtube.com/playlist?list=PLOQcyyK_fdoc)
2. Take the matching lab scenario in this repository
3. Want the complete notes, worked scenarios, CLI checklists and quizzes in one guided path? See the [FMC & FTD Study Pack](https://whop.com/nizar-tuanku/fmc-ftd-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=labs&utm_content=top)

## Free here vs in the Study Pack

| | Free (GitHub and YouTube) | [Study Pack](https://whop.com/nizar-tuanku/fmc-ftd-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=fmc&utm_content=compare) |
|---|---|---|
| Video lesson | Yes | Yes |
| Lab scenario and topology | Yes | Yes |
| Goal, prerequisites and task list | No | Yes |
| Step-by-step solution | No | Yes |
| Verification checklist | No | Yes |
| Troubleshooting by symptom, plus the full index | No | Yes |
| Written notes and a quiz per lesson | No | Yes |

## Labs

| Lab | Video | Scenario |
|---|---|---|
| [m03-04-snmp-and-hardware-alarms-firepower-1000-isa-3000](labs/m03-04-snmp-and-hardware-alarms-firepower-1000-isa-3000/) | [How to Configure SNMP Monitoring & Hardware Alarms on Cisco Firepower 1000 & ISA 3000](https://youtu.be/xlNEB0Szl48) | Prove hardware alarms reach your monitoring (Firepower 1000 and ISA 3000) |
| [m03-05-nat-basics-rule-order-and-shadowing](labs/m03-05-nat-basics-rule-order-and-shadowing/) | [NAT Basics: Auto NAT, Manual NAT, and Rule Order](https://youtu.be/y1L7d1wG1qg) | Reproduce and fix NAT rule shadowing |
| [m03-06-dynamic-nat-and-pat-for-internet-access](labs/m03-06-dynamic-nat-and-pat-for-internet-access/) | [Dynamic NAT and PAT for Internet Access](https://youtu.be/h4TbDudK1N8) | Give an inside subnet internet access with one address |
| [m03-07-static-nat-and-publishing-services](labs/m03-07-static-nat-and-publishing-services/) | [Static NAT and Publishing Services](https://youtu.be/cQwscVqzwq4) | Publish an HTTPS service safely with static NAT |
| [m03-08-identity-nat-and-translation-exemptions](labs/m03-08-identity-nat-and-translation-exemptions/) | [Identity NAT and Translation Exemptions](https://youtu.be/XR6_VwLP4JA) | Fix a VPN that is up but passes nothing, with identity NAT |
| [m03-09-ipv6-nat-scenarios-and-limitations](labs/m03-09-ipv6-nat-scenarios-and-limitations/) | [IPv6 NAT: Scenarios and Limitations](https://youtu.be/fvqWKtMBPhY) | IPv6-only client to an IPv4-only server with NAT64 and DNS64 |
| [m03-10-nat-troubleshooting-through-examples](labs/m03-10-nat-troubleshooting-through-examples/) | [NAT Troubleshooting Through Configuration Examples](https://youtu.be/efT1-slDIR4) | Find the NAT rule that is swallowing your traffic |
| [m03-11-qos-traffic-priorities-and-limits](labs/m03-11-qos-traffic-priorities-and-limits/) | [QoS: Traffic Priorities and Limits](https://youtu.be/Ek01WOXWLrs) | Rate limit one application with QoS and prove it |
| [m04-01-access-control-decision-process](labs/m04-01-access-control-decision-process/) | [How Does Access Control Evaluate Connections?](https://youtu.be/jqqgeTQ-Iz0) | Prove that Allow is not the final word |
| [m04-02-first-access-control-policy-and-inheritance](labs/m04-02-first-access-control-policy-and-inheritance/) | [How to Configure Access Control Policy (ACP) in Cisco FMC & FTD Step-by-Step](https://youtu.be/OK3VISqkJ9s) | Build a two-level access control policy safely |
| [m04-03-access-control-rule-conditions-order-actions](labs/m04-03-access-control-rule-conditions-order-actions/) | [Access Control Rules: Conditions, Order, and Actions](https://youtu.be/3ncYYUc66JE) | Find and fix a shadowed access control rule |
| [m04-04-change-management-and-deployment-preview](labs/m04-04-change-management-and-deployment-preview/) | [Cisco FMC Access Control Rules: How to Manage Rules & Interpret Test Results](https://youtu.be/rsNaeNvAbbk) | Catch an out-of-band change before it bites |
| [m04-07-dns-policy-sinkhole-and-umbrella](labs/m04-07-dns-policy-sinkhole-and-umbrella/) | [DNS Policies, Sinkholes, and Umbrella Integration](https://youtu.be/z6VqlrHdVBI) | Sinkhole a test domain with a DNS policy |
| [m04-08-prefilter-fastpath-one-flow](labs/m04-08-prefilter-fastpath-one-flow/) | [Prefilter and Fastpath: Benefits and Inspection Implications](https://youtu.be/kT9JPss9wUM) | Fastpath one flow, and only one |
| [m04-09-service-policy-tcp-state-bypass](labs/m04-09-service-policy-tcp-state-bypass/) | [Service Policies: Settings for Specific Connections](https://youtu.be/WOXkqfyBxQQ) | Fix an asymmetric flow with TCP state bypass |
| [m04-10-threat-detection-portscan](labs/m04-10-threat-detection-portscan/) | [Threat Detection for Portscan Activity](https://youtu.be/kten7_DZWUE) | Detect, then prevent, a port scan |
| [m05-02-virtual-routers-separate-routing-domains](labs/m05-02-virtual-routers-separate-routing-domains/) | [Virtual Routers: Separating Routing Domains](https://youtu.be/qbLnUylHp64) | Separate two overlapping networks with virtual routers |
| [m05-03-ecmp-and-route-tracking](labs/m05-03-ecmp-and-route-tracking/) | [ECMP and BFD: Parallel Paths and Failure Detection](https://youtu.be/YFQE2t-KylA) | Two equal-cost default routes with tracking |
| [m05-04-ospfv2-configuration-and-verification](labs/m05-04-ospfv2-configuration-and-verification/) | [OSPFv2: Configuration and Verification Points](https://youtu.be/FVp13Y67kdI) | Bring the firewall into OSPF area 0 |
| [m05-05-ospfv3-ipv6-foundation](labs/m05-05-ospfv3-ipv6-foundation/) | [OSPFv3 for IPv6 Networks](https://youtu.be/_8D4-ga0MIo) | Build the IPv6 foundation, then OSPFv3 |
| [m05-06-eigrp-replace-a-static-route](labs/m05-06-eigrp-replace-a-static-route/) | [EIGRP on FTD | Cisco Secure Firewall](https://youtu.be/ddyNKlH6jjk) | Replace a static route with EIGRP |
| [m05-09-multicast-routing-igmp-pim](labs/m05-09-multicast-routing-igmp-pim/) | [Multicast Routing on the Firewall](https://youtu.be/K9z-TIDQaxg) | Route one multicast group through the firewall |
| [m05-10-policy-based-routing-and-path-monitoring](labs/m05-10-policy-based-routing-and-path-monitoring/) | [Policy-Based Routing and Path Monitoring](https://youtu.be/YdlVAOh6jnk) | Steer one flow with policy-based routing |
| [m06-01-certificates-and-pki-before-vpn](labs/m06-01-certificates-and-pki-before-vpn/) | [Certificates and PKI Before VPN Configuration](https://youtu.be/FJkeLd4PbO4) | Install trust before identity, CA and identity certificates |
| [m06-02-choose-the-right-vpn-design](labs/m06-02-choose-the-right-vpn-design/) | [FTD VPNs: Site-to-Site or Remote Access?](https://youtu.be/sgVSWo46yb8) | Pick the right design, site-to-site or remote access, and the platform |
| [m06-03-policy-based-site-to-site-vpn](labs/m06-03-policy-based-site-to-site-vpn/) | [Policy-Based Site-to-Site VPN](https://youtu.be/uzTQBjUM9gc) | Policy-based site-to-site VPN, break and fix a proposal |
| [m06-04-route-based-vpn-with-vti](labs/m06-04-route-based-vpn-with-vti/) | [Route-Based VPN with VTI](https://youtu.be/a4xt_ddFoQE) | Route-based VPN with a VTI, route into the tunnel |
| [m06-05-sase-tunnel-to-umbrella](labs/m06-05-sase-tunnel-to-umbrella/) | [SASE Integration Through Site-to-Site VPN](https://youtu.be/fWwqmqK0kx4) | SASE tunnel to Cisco Umbrella, build and check the cloud tunnel |
| [m06-06-site-to-site-vpn-troubleshooting](labs/m06-06-site-to-site-vpn-troubleshooting/) | [Verifying and Troubleshooting Site-to-Site VPN](https://youtu.be/q6XQ12ealyk) | Break and fix a tunnel, the troubleshooting funnel |
| [m06-07-remote-access-vpn-basic-configuration](labs/m06-07-remote-access-vpn-basic-configuration/) | [Remote Access VPN: Preparation and Basic Configuration](https://youtu.be/l4d26d7S59M) | Remote access VPN, from login to reachability |
| [m06-08-remote-access-profiles-and-group-policies](labs/m06-08-remote-access-profiles-and-group-policies/) | [Remote Access VPN: Profiles, Interfaces, and Advanced Settings](https://youtu.be/hz7m2y2Tdps) | Two connection profiles, two group policies |
| [m06-09-split-tunneling-management-tunnel-client-modules](labs/m06-09-split-tunneling-management-tunnel-client-modules/) | [Split Tunneling, Management Tunnels, and Client Modules](https://youtu.be/0qHTNDs6CNY) | Shrink the tunnel, split tunneling and the management tunnel |
| [m06-10-remote-access-authentication-aaa-certs-mfa](labs/m06-10-remote-access-authentication-aaa-certs-mfa/) | [Remote Access Authentication: AAA, Certificates, and MFA](https://youtu.be/-tkC_x-cQp4) | Layer the factors, AAA, certificates and MFA |
| [m06-11-saml-for-remote-access-vpn](labs/m06-11-saml-for-remote-access-vpn/) | [SAML for Remote Access VPN](https://youtu.be/-xZeJ1EyCJw) | SAML login for remote access VPN, end to end |
| [m06-12-dynamic-access-policies-and-vpn-monitoring](labs/m06-12-dynamic-access-policies-and-vpn-monitoring/) | [Dynamic Access Policies and VPN Session Monitoring](https://youtu.be/H4LoKcCsGqs) | Posture decides, dynamic access policies and session monitoring |
| [m07-01-identity-from-ip-to-user](labs/m07-01-identity-from-ip-to-user/) | [Cisco FMC Identity Policy Tutorial: User-Based Access Control with Cisco FTD](https://youtu.be/KFklKLNshSg) | From IP address to user, identity-based policies end to end |
| [m07-02-ldap-ad-realms-and-sequences](labs/m07-02-ldap-ad-realms-and-sequences/) | [LDAP/AD Realms, Realm Sequences, and Troubleshooting](https://youtu.be/2T4nDKTXR5U) | Build and test an LDAP/AD realm and a realm sequence |
| [m07-03-azure-ad-saml-realm](labs/m07-03-azure-ad-saml-realm/) | [Microsoft Azure AD Realms in the SAML Context](https://youtu.be/3fGXzAuIIyk) | Microsoft Azure AD (SAML) realm, cloud identity to firewall |
| [m07-04-passive-identity-agent](labs/m07-04-passive-identity-agent/) | [Passive Identity Agent: Recognizing Users Without a Login Portal](https://youtu.be/ioKDqCbZGgE) | Passive identity agent, mapping users without a login prompt |
| [m07-05-cisco-ise-identity-source](labs/m07-05-cisco-ise-identity-source/) | [Integrating Cisco ISE or ISE-PIC](https://youtu.be/jvftEmY0c2o) | Cisco ISE as an identity source, users and SGTs in access control |
| [m07-08-building-identity-policies](labs/m07-08-building-identity-policies/) | [Building and Verifying Identity Policies](https://youtu.be/EsXA-S-EAkk) | Build and verify an identity policy, finance versus guest |
| [m07-09-zero-trust-application-access](labs/m07-09-zero-trust-application-access/) | [Cisco FMC Zero Trust Application Access (ZTNA): Policies, App Groups & Monitoring](https://youtu.be/W7tDtA2p-Lo) | Publish one private application with clientless Zero Trust Access |
| [m08-03-tune-intrusion-rules-without-losing-context](labs/m08-03-tune-intrusion-rules-without-losing-context/) | [Tuning Intrusion Rules Without Losing Context](https://youtu.be/bGBhBB2R-Ss) | Silence a scanner without blinding the IPS |
| [m08-04-custom-intrusion-rules-headers-direction](labs/m08-04-custom-intrusion-rules-headers-direction/) | [Custom Intrusion Rules: Headers, Direction, and Basic Options](https://youtu.be/K4kXCGAkahA) | Write and prove a custom intrusion rule |
| [m08-05-payload-matching-content-bytes-pcre](labs/m08-05-payload-matching-content-bytes-pcre/) | [Payload Matching: Content, Byte Operations, and PCRE](https://youtu.be/OYMYdqVfWh8) | Build a layered payload rule |
| [m08-06-flowbits-and-file-inspection](labs/m08-06-flowbits-and-file-inspection/) | [Cisco FTD Snort Intrusion Rules: Protocols, Flowbits & File Inspection Explained](https://youtu.be/VSi3uvhddpY) | Two rules, one memory (flowbits) |
| [m08-07-policy-layers-and-recommendations](labs/m08-07-policy-layers-and-recommendations/) | [Cisco FMC & FTD: Policy Layers and Cisco Recommendations](https://youtu.be/vsWjXnKNKFk) | Prove that layer order decides which setting wins |
| [m08-08-sensitive-data-detection](labs/m08-08-sensitive-data-detection/) | [Cisco FMC & FTD: Sensitive Data Detection: Scope and Settings](https://youtu.be/gDCVvVCBCv4) | Catch a project code leaving over HTTP |
| [m08-09-global-rule-thresholding](labs/m08-09-global-rule-thresholding/) | [Cisco FMC & FTD: Controlling Intrusion Event Volume](https://youtu.be/r6x91RcXwjM) | Measure event volume before and after global thresholding |
| [m08-10-measure-ips-performance-and-find-the-slow-rule](labs/m08-10-measure-ips-performance-and-find-the-slow-rule/) | [Cisco FMC & FTD: Measurement-Based IPS Performance Tuning](https://youtu.be/SIoW5sZMhEk) | Find the slow rule with measurements |
| [m09-01-file-policy-detect-block-and-orphaned-policy](labs/m09-01-file-policy-detect-block-and-orphaned-policy/) | [Cisco FMC & FTD: File Policies and Network Malware Protection](https://youtu.be/UOPNjTjE294) | Attach a file policy and prove it works |
| [m09-02-cloud-disposition-and-secure-endpoint](labs/m09-02-cloud-disposition-and-secure-endpoint/) | [Cisco FMC & FTD: Cloud Analysis, Retrospective Events, and Secure Endpoint](https://youtu.be/rtjhscCVd_U) | Follow a file's disposition |
| [m09-05-decryption-rule-exception-before-broad-rule](labs/m09-05-decryption-rule-exception-before-broad-rule/) | [Cisco FMC & FTD: Decryption Rules: Conditions and Actions](https://youtu.be/IxMPlsFxnAg) | Build a Do Not Decrypt exception before the broad rule |
| [m09-06-read-the-decryption-evidence](labs/m09-06-read-the-decryption-evidence/) | [Cisco FMC & FTD: Monitoring and Troubleshooting Decryption](https://youtu.be/X5Xneakk4i4) | Read the evidence when decryption fails |
| [m09-07-pilot-decryption-on-one-host](labs/m09-07-pilot-decryption-on-one-host/) | [Cisco FMC & FTD: Decryption Examples, Exceptions, and ACP Integration](https://youtu.be/hgYRSQkpIKY) | Pilot decryption on one host with the wizard |
| [m10-01-scope-network-discovery-deliberately](labs/m10-01-scope-network-discovery-deliberately/) | [Cisco FMC & FTD: Network Discovery: What Can You Learn About Your Network?](https://youtu.be/btv8VH0l5a4) | Scope network discovery deliberately |
| [m10-02-identify-a-quiet-host-with-nmap](labs/m10-02-identify-a-quiet-host-with-nmap/) | [Cisco FMC & FTD: Host Identity, Fingerprinting, and Nmap Input](https://youtu.be/XsGQmNTMsUA) | Identify a quiet host with an Nmap scan |
| [m12-04-plan-multi-instance-conversion](labs/m12-04-plan-multi-instance-conversion/) | [Cisco FMC & FTD: Multi-Instance Mode on Secure Firewall 3100/4200](https://youtu.be/wNpblSl3WVo) | Plan a multi-instance conversion |
| [m12-05-chassis-and-instance-management](labs/m12-05-chassis-and-instance-management/) | [Cisco FMC & FTD: Operating Multi-Instance Devices](https://youtu.be/9dWjXOd68R0) | Separate chassis and instance management |
| [m13-01-3100-4200-clustering-design-review](labs/m13-01-3100-4200-clustering-design-review/) | [Cisco FMC & FTD: Secure Firewall 3100/4200 Clustering: Design and Prerequisites](https://youtu.be/1cW2ajxX1ZQ) | Design review before you form a 3100/4200 cluster |
| [m13-02-3100-4200-clustering-configure-and-operate](labs/m13-02-3100-4200-clustering-configure-and-operate/) | [Cisco FMC & FTD: 3100/4200 Clustering: Configuration and Operations](https://youtu.be/SvBu7cukoSo) | Form and monitor a two-node 3100/4200 cluster |
| [m13-03-ftdv-private-cloud-clustering](labs/m13-03-ftdv-private-cloud-clustering/) | [Cisco Secure Firewall: FTD Virtual Clustering in Private Clouds](https://youtu.be/PAU_8SGoBR4) | Build a two-node threat defense virtual cluster on VMware or KVM |
| [m13-04-ftdv-aws-clustering](labs/m13-04-ftdv-aws-clustering/) | [Cisco Secure Firewall: FTD Virtual Clustering on AWS](https://youtu.be/5rM27fVZSSM) | Review and deploy an AWS threat defense virtual cluster |
| [m13-05-ftdv-azure-clustering](labs/m13-05-ftdv-azure-clustering/) | [Cisco Secure Firewall: FTD Virtual Clustering on Azure](https://youtu.be/GdeFtGYq9sM) | Plan and deploy an Azure threat defense virtual cluster |
| [m13-06-ftdv-google-cloud-clustering](labs/m13-06-ftdv-google-cloud-clustering/) | [Cisco Secure Firewall: FTD Virtual Clustering on Google Cloud](https://youtu.be/-lbVosdSnwY) | Plan a Google Cloud threat defense virtual cluster |
| [m13-07-4100-9300-clustering-design-and-bootstrap](labs/m13-07-4100-9300-clustering-design-and-bootstrap/) | [Cisco FMC & FTD: Firepower 4100/9300 Clustering: Design and Configuration](https://youtu.be/IDfgMjM4Oic) | Plan a Firepower 4100/9300 cluster, from hardware rules to bootstrap |
| [m13-08-4100-9300-clustering-troubleshooting](labs/m13-08-4100-9300-clustering-troubleshooting/) | [Cisco FMC & FTD: 4100/9300 Clustering: Management and Troubleshooting](https://youtu.be/uRdF1Dsswf4) | Find and prove a CCL MTU mismatch |
| [m14-01-flexconfig-safe-workflow](labs/m14-01-flexconfig-safe-workflow/) | [Cisco FMC & FTD: FlexConfig: When to Use It and How to Manage It](https://youtu.be/QDGbceWxIvE) | A safe FlexConfig workflow, from CLI to verified deployment |
| [m14-02-flexconfig-examples-and-migration](labs/m14-02-flexconfig-examples-and-migration/) | [Cisco FMC & FTD: FlexConfig: Examples, Migration, and Configuration Review](https://youtu.be/pZ0yHrzGAfs) | Deploy a FlexConfig example and review what can migrate |
| [m14-03-advanced-access-control-and-nap](labs/m14-03-advanced-access-control-and-nap/) | [Cisco FMC & FTD: Advanced Access Control and Network Analysis Policies](https://youtu.be/JRBFEt5FacE) | Secure the pre-identification window with NAP and intrusion settings |
| [m14-04-snort2-http-dns-ftp-telnet-preprocessors](labs/m14-04-snort2-http-dns-ftp-telnet-preprocessors/) | [Cisco FMC & FTD: Snort 2: HTTP, DNS, and FTP/Telnet Preprocessors](https://youtu.be/Ini0h4ADak0) | See Snort 2 normalization change rule matching |
| [m14-05-snort2-rpc-sip-gtp-email-ssh-ssl-preprocessors](labs/m14-05-snort2-rpc-sip-gtp-email-ssh-ssl-preprocessors/) | [Cisco FMC & FTD: Snort 2: RPC, SIP, GTP, Email, SSH, and SSL Preprocessors](https://youtu.be/eKbkzyKgKdg) | Tune SIP and review Snort fail-open behavior |
| [m14-06-snort2-scada-preprocessors-for-ot](labs/m14-06-snort2-scada-preprocessors-for-ot/) | [Cisco FMC & FTD: Snort 2 for OT: Modbus, DNP3, CIP, and S7](https://youtu.be/ogFACtAY8lE) | Align the Modbus preprocessor with the real PLC ports |
| [m14-07-transport-network-preprocessing-normalization](labs/m14-07-transport-network-preprocessing-normalization/) | [Cisco FMC & FTD: Transport/Network Preprocessing: Normalization and Defragmentation](https://youtu.be/dUiIW6z1n8M) | Review checksum, defragmentation and inline normalization settings |
| [m14-08-transport-network-preprocessing-tcp-udp-streams](labs/m14-08-transport-network-preprocessing-tcp-udp-streams/) | [Cisco FMC & FTD: Transport/Network Preprocessing: TCP and UDP Streams](https://youtu.be/PjsobC8yI6g) | Review TCP and UDP stream preprocessing and cluster data path checks |
| [m14-09-snort2-portscan-and-rate-based-prevention](labs/m14-09-snort2-portscan-and-rate-based-prevention/) | [Cisco FMC & FTD: Snort 2: Portscan Detection and Rate-Based Attack Prevention](https://youtu.be/xvooPeKRnXc) | Detect a portscan and limit abusive connection rates |
| [m14-10-adaptive-profiles-and-host-context](labs/m14-10-adaptive-profiles-and-host-context/) | [Cisco FMC & FTD: Adaptive Profiles and Host Context for Inspection](https://youtu.be/RKzK_HZmPnA) | Enable adaptive profiles so inspection knows the host |
| [m15-02-trace-a-tid-indicator-end-to-end](labs/m15-02-trace-a-tid-indicator-end-to-end/) | [How to Analyze Threat Intelligence Director (TID) Indicators & Events in Cisco FMC](https://youtu.be/BJtOl3jQDCU) | Trace a threat intelligence indicator end to end |
| [m15-03-troubleshoot-a-tid-source](labs/m15-03-troubleshoot-a-tid-source/) | [Cisco FMC Threat Intelligence Director (TID): Management & Troubleshooting Guide](https://youtu.be/Feiz15LA-6A) | Troubleshoot a TID source link by link |
| [m16-01-correlation-rule-to-alert](labs/m16-01-correlation-rule-to-alert/) | [Correlation Policies: Turning Events into Automated Responses](https://youtu.be/SV6BjjJ1sqw) | Turn a correlation rule into an alert |
| [m16-02-encrypted-visibility-engine](labs/m16-02-encrypted-visibility-engine/) | [Encrypted Visibility Engine: Identify Apps in Encrypted Traffic Without Decryption](https://youtu.be/yUncH-ADcCQ) | Identify client processes in TLS without decrypting |
| [m16-03-health-policy-and-alerts](labs/m16-03-health-policy-and-alerts/) | [Health Policies and Health Monitoring in FMC](https://youtu.be/Ou4fHL3IxPs) | Build a health policy that actually alerts someone |
| [m16-04-soc-dashboard-and-report](labs/m16-04-soc-dashboard-and-report/) | [Dashboards and Reports in Secure Firewall Management Center](https://youtu.be/3qIyQMW6RJ8) | Build a SOC dashboard tab and a scheduled report |
| [m16-05-four-troubleshooting-tools](labs/m16-05-four-troubleshooting-tools/) | [Troubleshooting FTD: Packet Capture, Packet Tracer, Firewall Engine Debug and System Support Trace](https://youtu.be/q6BDklrlPSo) | Four troubleshooting tools, one blocked flow |
| [m16-06-follow-one-host-across-events](labs/m16-06-follow-one-host-across-events/) | [Analyzing Events in FMC: Connection, Intrusion, Discovery, Unified Events and Network Map](https://youtu.be/Xx0ssKWncIY) | Follow one host across every event table |
| [m16-07-compare-fmc-fdm-cdfmc](labs/m16-07-compare-fmc-fdm-cdfmc/) | [FMC vs FDM vs Security Cloud Control: Choosing the Right Firewall Manager](https://youtu.be/2yk17KK4pfY) | Compare FDM and FMC and write a manager decision table |
| [m16-08-send-events-to-cisco-xdr](labs/m16-08-send-events-to-cisco-xdr/) | [Cisco XDR Integration with Secure Firewall](https://youtu.be/tYugcFpQxi8) | Send firewall events to Cisco XDR |
| [m16-09-rapid-threat-containment-ise](labs/m16-09-rapid-threat-containment-ise/) | [Rapid Threat Containment: From FMC Correlation to ISE Quarantine](https://youtu.be/Cq9xik0YMCE) | Quarantine an endpoint through ISE from a correlation rule |
| [m16-10-security-analytics-and-logging](labs/m16-10-security-analytics-and-logging/) | [Security Analytics and Logging: Sending FTD Events to the Cloud](https://youtu.be/P7xElk1qlU0) | Send FTD events to Security Analytics and Logging |
| [m16-11-splunk-and-ai-assistant](labs/m16-11-splunk-and-ai-assistant/) | [Splunk Integration and AI Assistant for Secure Firewall](https://youtu.be/Cca9u9kD9ms) | Firewall events into Splunk, plus the AI Assistant |

More labs will be added folder by folder, following the video order.

## How the labs are written

- The steps follow the video and the official Cisco Secure Firewall Management Center
  Device Configuration Guide. Always confirm behavior against the guide for your exact
  FMC/FTD version.
- Labs are outlines you can follow on your own equipment. Menu names can differ between
  versions, so the guide chapter is referenced in each lab.

## Want the full lesson notes?

The [FMC & FTD Study Pack](https://whop.com/nizar-tuanku/fmc-ftd-study-pack/?utm_source=github&utm_medium=readme&utm_campaign=labs)
adds the complete notes, worked scenarios and self-check quizzes for every lesson. The labs
in this repository stay free.

Teach Cisco security or run a study group? The [Hexward Labs affiliate program](https://whop.com/nizar-tuanku/affiliates/) pays 20% on referred sales.

## Feedback

Found a mistake or something unclear? Please open an issue.

## License

Apache License 2.0, see [LICENSE](LICENSE).

*Independent training by Hexward Labs. Not affiliated with or endorsed by Cisco Systems.*
