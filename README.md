![Awesome Voice Quality & Usage Metrics — VoIP, WebRTC & SIP Observability Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Voice-Quality-Usage-Metrics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Voice-Quality-Usage-Metrics?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🎙️ Awesome Voice Quality & Usage Metrics

## 🌐 Top Voice Quality, VoIP & WebRTC Observability Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on VoIP/WebRTC Telemetry, MOS Scoring, Jitter/Packet Loss Monitoring, SIP Tracing & Call Analytics*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Voice Quality & Usage Metrics**. These tools monitor, capture, analyze, and troubleshoot real-time voice communications across VoIP, SIP trunks, PSTN, and WebRTC channels—measuring Mean Opinion Score (MOS), jitter, latency, packet loss, codec performance, and per-minute call usage.

> 💡 **Open-source emphasis**: This list includes major active projects for SIP/RTP packet capture, WebRTC `getStats()` collection, RTCP-XR analysis, and real-time voice observability—ideal for telecom engineers, VoIP architects, WebRTC developers, and NOC teams building self-hosted voice monitoring stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas-hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global VoIP and real-time voice quality monitoring market—spanning CPaaS analytics, UCaaS QoS, and WebRTC observability—is estimated at **$3B–$5B+ annually** and growing rapidly alongside AI voice agents and remote communications. The sector is **moderately fragmented**: large telecom/observability incumbents (Cisco ThousandEyes, Twilio, Datadog, RingCentral) anchor enterprise budgets, while specialized WebRTC and SIP telemetry vendors (LiveKit, Daily.co, Agora, VoIPmonitor) compete on developer experience, per-minute pricing, and granular MOS/RTP diagnostics.

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Rev / Val) |
| --- | --- | --- | --- | --- |
| **[Cisco ThousandEyes](https://thousandeyes.com)** | Network and cloud intelligence platform offering synthetic VoIP/SIP testing, path visualization, MOS calculation, and hop-by-hop latency/jitter troubleshooting. | ~$17,000/yr (unit-based enterprise bundles) | 15-day free trial (Cloud & Enterprise Agents) | $57B+ Cisco rev ($1B+ est. unit) |
| **[Twilio Voice Insights](https://twilio.com)** | Real-time call quality and carrier analytics providing per-minute MOS scores, jitter, packet loss, latency, and SIP signaling diagnostics across Programmable Voice. | $0.0024/min add-on (+$0.0085/min inbound) | $15.50 free trial credit (7-day basic logs) | $4.4B+ annual rev |
| **[Datadog RUM & NPM](https://datadoghq.com)** | Observability platform capable of ingesting WebRTC `getStats()`, SIP/RTP metrics, and telecom infrastructure logs for unified voice QoS dashboards. | $15/host/mo (Infra) + $1.50/1k RUM sessions | 14-day free trial; free tier up to 5 hosts | $2.6B+ annual rev |
| **[RingCentral Analytics](https://ringcentral.com)** | Enterprise UCaaS quality-of-service (QoS) and usage reporting portal tracking MOS scores, ISP/subnet performance, and global call volume metrics. | $20/user/mo (Core, billed annually) | 14-day free trial (up to 5 users) | $2.4B+ annual rev |
| **[Vonage Voice API Insights](https://vonage.com)** | Cloud communications analytics offering call detail records (CDRs), SIP response codes, MOS quality ratings, and real-time webhook events for voice usage. | $0.00495/min inbound ($0.01446/min outbound) | €2 free developer trial credit | $1.4B+ annual rev (Ericsson) |
| **[CallStats.io (8x8)](https://8x8.com)** | WebRTC and real-time communications performance monitoring platform offering end-to-end call quality analytics, AI-driven diagnostics, and media pipeline metrics. | $24/user/mo (8x8 Work) / custom API | 30-day free trial on select 8x8 plans | $730M+ annual rev |
| **[Dialpad](https://dialpad.com)** | AI-powered cloud communications platform delivering real-time call quality monitoring, MOS heatmaps, and per-user voice usage and sentiment analytics. | $15/user/mo (Standard, billed annually) | 14-day free trial, full Pro features | $1.2B valuation ($250M+ ARR) |
| **[Agora Analytics](https://agora.io)** | Real-time engagement observability suite tracking audio/video bitrates, end-to-end latency, packet loss, and user-level quality of experience (QoE) across global SD-RTN nodes. | $0.99/1,000 audio mins | 10,000 free standard mins/mo forever | $133M+ annual rev |
| **[Spearline (Cyara)](https://cyara.com)** | In-country telecom testing and voice quality assurance platform measuring PESQ/POLQA audio quality, CLI delivery, and post-dial delay across global carriers. | ~$1,000+/mo (quote-based per number/test) | Guided demo / custom PoC trial | $100M+ est. rev |
| **[LiveKit Cloud](https://livekit.io)** | Managed WebRTC infrastructure providing real-time room telemetry, participant connection quality scores, packet loss tracking, and audio bitrate analytics. | $50/mo (Ship plan) | 1,000 free agent session mins/mo, 5 concurrent | ~$345M valuation |
| **[Daily.co](https://daily.co)** | WebRTC developer platform featuring built-in call quality metrics, network resilience telemetry, and per-participant audio track diagnostics via REST APIs and dashboards. | $0.004/participant-min (pay-as-you-go) | 10,000 free participant-mins/mo forever | ~$200M+ valuation |
| **[VoIPmonitor (Commercial)](https://voipmonitor.org)** | High-performance network packet sniffer and call quality analyzer providing real-time MOS scoring, CDRs, jitter buffer simulation, and SIP/RTP troubleshooting. | €19/mo (up to 30 concurrent channels) | Free open-source sniffer; 30-day GUI trial | $5M+ est. rev |



## 🛠️ Open-Source GitHub Projects

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-throughput observability data pipeline for parsing and routing SIP logs, CDRs, and RTCP telemetry streams.

- **[LiveKit Server](https://github.com/livekit/livekit)** [![GitHub_Stars](https://img.shields.io/github/stars/livekit/livekit?style=social&color=white)](https://github.com/livekit/livekit/stargazers)  
  Open-source WebRTC SFU built in Go that exposes rich Prometheus metrics, webhook events, and participant-level connection quality and audio packet stats.

- **[Pion WebRTC](https://github.com/pion/webrtc)** [![GitHub_Stars](https://img.shields.io/github/stars/pion/webrtc?style=social&color=white)](https://github.com/pion/webrtc/stargazers)  
  Pure Go implementation of the WebRTC API featuring interceptors for RTCP Sender/Receiver Reports, TWCC bandwidth estimation, and custom voice telemetry.

- **[Janus WebRTC Server](https://github.com/meetecho/janus-gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/meetecho/janus-gateway?style=social&color=white)](https://github.com/meetecho/janus-gateway/stargazers)  
  Modular open-source WebRTC server featuring Event Handlers that stream real-time RTCP packet loss, jitter, and audio bitrate telemetry to external backends.

- **[mediasoup](https://github.com/versatica/mediasoup)** [![GitHub_Stars](https://img.shields.io/github/stars/versatica/mediasoup?style=social&color=white)](https://github.com/versatica/mediasoup/stargazers)  
  Cutting-edge WebRTC SFU library providing fine-grained `getStats()` APIs on both producers and consumers for tracking RTP jitter, RTT, and packet loss.

- **[FreeSWITCH](https://github.com/signalwire/freeswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/signalwire/freeswitch?style=social&color=white)](https://github.com/signalwire/freeswitch/stargazers)  
  Scalable open-source telephony platform providing granular RTCP quality metrics, MOS scores, codec usage stats, and XML/JSON CDR reporting.

- **[Asterisk](https://github.com/asterisk/asterisk)** [![GitHub_Stars](https://img.shields.io/github/stars/asterisk/asterisk?style=social&color=white)](https://github.com/asterisk/asterisk/stargazers)  
  Foundational open-source PBX and telephony toolkit supporting RTCP-XR (`res_rtp_asterisk`), detailed CDR/CEL usage logging, and Channel Event Logging.

- **[Jitsi Videobridge & Jicofo](https://github.com/jitsi/jitsi-videobridge)** [![GitHub_Stars](https://img.shields.io/github/stars/jitsi/jitsi-videobridge?style=social&color=white)](https://github.com/jitsi/jitsi-videobridge/stargazers)  
  Open-source WebRTC media router offering REST/Colibri stats endpoints and InfluxDB/Prometheus exporters for audio/video stream health and usage.

- **[Kamailio](https://github.com/kamailio/kamailio)** [![GitHub_Stars](https://img.shields.io/github/stars/kamailio/kamailio?style=social&color=white)](https://github.com/kamailio/kamailio/stargazers)  
  Scalable open-source SIP server with `siptrace`, `rtcp`, and `dialog` modules for exporting call usage records and real-time voice quality telemetry.

- **[Baresip](https://github.com/baresip/baresip)** [![GitHub_Stars](https://img.shields.io/github/stars/baresip/baresip?style=social&color=white)](https://github.com/baresip/baresip/stargazers)  
  Modular, command-line SIP user-agent testing tool with detailed per-call RTCP and MOS reporting.

- **[HOMER (SIPCAPTURE)](https://github.com/sipcapture/homer)** [![GitHub_Stars](https://img.shields.io/github/stars/sipcapture/homer?style=social&color=white)](https://github.com/sipcapture/homer/stargazers)  
  Industry-standard open-source SIP and RTC packet capture, monitoring, and troubleshooting platform supporting HEP/EEP encapsulation, MOS scoring, and ladder diagrams.

- **[OpenSIPS](https://github.com/OpenSIPS/opensips)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenSIPS/opensips?style=social&color=white)](https://github.com/OpenSIPS/opensips/stargazers)  
  Enterprise-grade open-source SIP proxy featuring built-in HEPv3 tracing, call rating/accounting, and real-time QoS statistics export.

- **[sngrep](https://github.com/irontec/sngrep)** [![GitHub_Stars](https://img.shields.io/github/stars/irontec/sngrep?style=social&color=white)](https://github.com/irontec/sngrep/stargazers)  
  Popular terminal-based Ncurses SIP packet capture and call flow viewer supporting real-time RTP/RTCP inspection and PCAP export.

- **[RTPEngine](https://github.com/sipwise/rtpengine)** [![GitHub_Stars](https://img.shields.io/github/stars/sipwise/rtpengine?style=social&color=white)](https://github.com/sipwise/rtpengine/stargazers)  
  High-performance kernel-space media proxy for SIP/WebRTC that exposes detailed per-call RTP/RTCP statistics, MOS calculations, and Prometheus metrics.

- **[sippts](https://github.com/Pepelux/sippts)** [![GitHub_Stars](https://img.shields.io/github/stars/Pepelux/sippts?style=social&color=white)](https://github.com/Pepelux/sippts/stargazers)  
  Suite of open-source utilities for auditing, enumerating, and inspecting SIP infrastructure and RTP media streams.

- **[CGRateS](https://github.com/cgrates/cgrates)** [![GitHub_Stars](https://img.shields.io/github/stars/cgrates/cgrates?style=social&color=white)](https://github.com/cgrates/cgrates/stargazers)  
  Real-time enterprise billing and usage engine designed for telecom operators to process per-minute/per-second voice CDRs, rating, and usage thresholds.

- **[Drachtio](https://github.com/drachtio/drachtio-server)** [![GitHub_Stars](https://img.shields.io/github/stars/drachtio/drachtio-server?style=social&color=white)](https://github.com/drachtio/drachtio-server/stargazers)  
  High-performance Node.js-controlled SIP server framework enabling custom real-time call usage tracking, SIP dialog metrics, and HEP integration.

- **[VoIPmonitor Open-Source Sniffer](https://github.com/voipmonitor/sniffer)** [![GitHub_Stars](https://img.shields.io/github/stars/voipmonitor/sniffer?style=social&color=white)](https://github.com/voipmonitor/sniffer/stargazers)  
  Open-source C++ network packet sniffer for SIP, RTP, and RTCP protocols that calculates MOS scores and writes CDRs and quality metrics to MySQL.

- **[heplify](https://github.com/sipcapture/heplify)** [![GitHub_Stars](https://img.shields.io/github/stars/sipcapture/heplify?style=social&color=white)](https://github.com/sipcapture/heplify/stargazers)  
  Zero-config open-source SIP/RTCP packet capture agent that extracts call quality metrics (jitter, packet loss, MOS) from network interfaces and streams them via HEP.

- **[heplify-server](https://github.com/sipcapture/heplify-server)** [![GitHub_Stars](https://img.shields.io/github/stars/sipcapture/heplify-server?style=social&color=white)](https://github.com/sipcapture/heplify-server/stargazers)  
  Lightweight, high-performance HEP capture server written in Go that ingests SIP, RTCP, and voice quality metrics into InfluxDB, Prometheus, and Loki.

- **[peermetrics](https://github.com/peermetrics/peermetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/peermetrics/peermetrics?style=social&color=white)](https://github.com/peermetrics/peermetrics/stargazers)  
  Open-source WebRTC analytics and monitoring SDK/backend for collecting real-time call quality metrics, MOS estimates, and connection events.

- **[rtcstats](https://github.com/rtcstats/rtcstats)** [![GitHub_Stars](https://img.shields.io/github/stars/rtcstats/rtcstats?style=social&color=white)](https://github.com/rtcstats/rtcstats/stargazers)  
  Open-source WebRTC `getStats()` collector and visualization suite that captures client-side peer connection metrics, audio levels, and jitter buffer delays.

> 🔧 **Frameworks for building custom systems**: Combine **HOMER + heplify-server**, **RTPEngine**, and **Prometheus + Grafana** (or **rtcstats** for WebRTC) to build a complete, carrier-grade open-source voice quality and per-minute usage observability stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Voice-Quality-Usage-Metrics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Voice-Quality-Usage-Metrics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Voice-Quality-Usage-Metrics**! If you found this curated list helpful for your VoIP, WebRTC, or telecom observability stack, please **star, fork, and share** this repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
