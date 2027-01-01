# Awesome-Voice-Quality-Usage-Metrics

# Top Voice Quality & Usage Metrics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on VoIP/WebRTC Telemetry, MOS Scoring, Jitter/Packet Loss Monitoring, SIP Tracing & Call Analytics*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Voice Quality & Usage Metrics**. These tools monitor, capture, analyze, and troubleshoot real-time voice communications across VoIP, SIP trunks, PSTN, and WebRTC channels—measuring Mean Opinion Score (MOS), jitter, latency, packet loss, codec performance, and per-minute call usage.

**Examples** include Twilio Per-Minute Voice Metrics, CallStats.io, ThousandEyes, Voipmonitor, Homer, Agora Analytics, Daily.co, Vonage, RingCentral Analytics, and Dialpad (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for SIP/RTP packet capture, WebRTC statistics collection, RTCPXR analysis, and real-time voice observability — ideal for telecom engineers, VoIP architects, WebRTC developers, and NOC teams building self-hosted voice monitoring stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Twilio Per-Minute Voice Metrics (Voice Insights)](https://twilio.com)**  
  Real-time call quality and carrier analytics providing per-minute MOS scores, jitter, packet loss, latency, and SIP signaling diagnostics across Programmable Voice.

- **[CallStats.io (8x8)](https://8x8.com)**  
  WebRTC and real-time communications performance monitoring platform offering end-to-end call quality analytics, AI-driven diagnostics, and media pipeline metrics.

- **[Cisco ThousandEyes](https://thousandeyes.com)**  
  Network and cloud intelligence platform offering synthetic VoIP/SIP testing, path visualization, MOS calculation, and hop-by-hop latency/jitter troubleshooting.

- **[VoIPmonitor (Commercial SaaS / Enterprise)](https://voipmonitor.org)**  
  High-performance network packet sniffer and call quality analyzer providing real-time MOS scoring, CDRs, jitter buffer simulation, and SIP/RTP troubleshooting.

- **[Agora Analytics](https://agora.io)**  
  Real-time engagement observability suite tracking audio/video bitrates, end-to-end latency, packet loss, and user-level quality of experience (QoE) across global SD-RTN nodes.

- **[Daily.co](https://daily.co)**  
  WebRTC developer platform featuring built-in call quality metrics, network resilience telemetry, and per-participant audio track diagnostics via REST APIs and dashboards.

- **[Vonage Voice API Insights](https://vonage.com)**  
  Cloud communications analytics offering call detail records (CDRs), SIP response codes, MOS quality ratings, and real-time webhook events for voice usage.

- **[RingCentral Analytics](https://ringcentral.com)**  
  Enterprise UCaaS quality-of-service (QoS) and usage reporting portal tracking MOS scores, ISP/subnet performance, and global call volume metrics.

- **[Dialpad](https://dialpad.com)**  
  AI-powered cloud communications platform delivering real-time call quality monitoring, MOS heatmaps, and per-user voice usage and sentiment analytics.

- **[LiveKit Cloud](https://livekit.io)**  
  Managed WebRTC infrastructure providing real-time room telemetry, participant connection quality scores, packet loss tracking, and audio bitrate analytics.

- **[Datadog Real User Monitoring & Network Performance](https://datadoghq.com)**  
  Observability platform capable of ingesting WebRTC `getStats()`, SIP/RTP metrics, and telecom infrastructure logs for unified voice QoS dashboards.

- **[Spearline (Cyara)](https://cyara.com)**  
  In-country telecom testing and voice quality assurance platform measuring PESQ/POLQA audio quality, CLI delivery, and post-dial delay across global carriers.

## Open-Source GitHub Projects

- **[HOMER (SIPCAPTURE)](https://github.com)**  
  Industry-standard open-source SIP and RTC packet capture, monitoring, and troubleshooting platform supporting HEP/EEP encapsulation, MOS scoring, and ladder diagrams.

- **[heplify-server](https://github.com)**  
  Lightweight, high-performance HEP capture server written in Go that ingests SIP, RTCP, and voice quality metrics into InfluxDB, Prometheus, and Loki.

- **[heplify](https://github.com)**  
  Zero-config open-source SIP/RTCP packet capture agent that extracts call quality metrics (jitter, packet loss, MOS) from network interfaces and streams them via HEP.

- **[VoIPmonitor Open-Source Sniffer](https://github.com)**  
  Open-source C++ network packet sniffer for SIP, RTP, and RTCP protocols that calculates MOS scores and writes CDRs and quality metrics to MySQL.

- **[sngrep](https://github.com)**  
  Popular terminal-based Ncurses SIP packet capture and call flow viewer supporting real-time RTP/RTCP inspection and PCAP export.

- **[RTPEngine](https://github.com)**  
  High-performance kernel-space media proxy for SIP/WebRTC that exposes detailed per-call RTP/RTCP statistics, MOS calculations, and Prometheus metrics.

- **[Kamailio](https://github.com)**  
  Scalable open-source SIP server with `siptrace`, `rtcp`, and `dialog` modules for exporting call usage records and real-time voice quality telemetry.

- **[OpenSIPS](https://github.com)**  
  Enterprise-grade open-source SIP proxy featuring built-in HEPv3 tracing, call rating/accounting, and real-time QoS statistics export.

- **[Asterisk](https://github.com)**  
  Foundational open-source PBX and telephony toolkit supporting RTCP-XR (`res_rtp_asterisk`), detailed CDR/CEL usage logging, and Channel Event Logging.

- **[FreeSWITCH](https://github.com)**  
  Scalable open-source telephony platform providing granular RTCP quality metrics, MOS scores, codec usage stats, and XML/JSON CDR reporting.

- **[Drachtio](https://github.com)**  
  High-performance Node.js-controlled SIP server framework enabling custom real-time call usage tracking, SIP dialog metrics, and HEP integration.

- **[LiveKit Server](https://github.com)**  
  Open-source WebRTC SFU built in Go that exposes rich Prometheus metrics, webhook events, and participant-level connection quality and audio packet stats.

- **[Janus WebRTC Server](https://github.com)**  
  Modular open-source WebRTC server featuring Event Handlers that stream real-time RTCP packet loss, jitter, and audio bitrate telemetry to external backends.

- **[mediasoup](https://github.com)**  
  Cutting-edge WebRTC SFU library providing fine-grained `getStats()` APIs on both producers and consumers for tracking RTP jitter, RTT, and packet loss.

- **[Jitsi Videobridge & Jicofo](https://github.com)**  
  Open-source WebRTC media router offering REST/Colibri stats endpoints and InfluxDB/Prometheus exporters for audio/video stream health and usage.

- **[Pion WebRTC](https://github.com)**  
  Pure Go implementation of the WebRTC API featuring interceptors for RTCP Sender/Receiver Reports, TWCC bandwidth estimation, and custom voice telemetry.

- **[rtcstats](https://github.com)**  
  Open-source WebRTC `getStats()` collector and visualization suite that captures client-side peer connection metrics, audio levels, and jitter buffer delays.

- **[WebRTC Internals / Dump Importer](https://github.com)**  
  Open-source diagnostic tool for parsing, graphing, and analyzing `chrome://webrtc-internals` dumps to debug voice packet loss and audio glitches.

- **[peermetrics](https://github.com)**  
  Open-source WebRTC analytics and monitoring SDK/backend for collecting real-time call quality metrics, MOS estimates, and connection events.

- **[sippts](https://github.com)**  
  Suite of open-source utilities for auditing, enumerating, and inspecting SIP infrastructure and RTP media streams.

- **[CGRateS](https://github.com)**  
  Real-time enterprise billing and usage engine designed for telecom operators to process per-minute/per-second voice CDRs, rating, and usage thresholds.

### Additional Strong Open-Source Options

- **[Wireshark / TShark](https://github.com)** for deep packet inspection of SIP call flows, RTP stream playback, and jitter/packet-loss graphing.
- **[PCAP-to-MOS / Python PESQ & ViSQOL Wrappers](https://github.com)** for perceptual, objective audio quality scoring (MOS-LQO) on recorded voice samples.
- **[Prometheus + Grafana VoIP Dashboards](https://github.com)** for visualizing HEP, RTPEngine, Asterisk, and WebRTC time-series voice metrics.
- **[Vector](https://github.com)** for high-throughput parsing and routing of SIP logs, CDRs, and RTCP telemetry streams.
- **[Baresip](https://github.com)** for modular, command-line SIP user-agent testing with detailed per-call RTCP and MOS reporting.

**Frameworks for building custom systems**: Combine **HOMER + heplify-server**, **RTPEngine**, and **Prometheus + Grafana** (or **rtcstats** for WebRTC) to build a complete, carrier-grade open-source voice quality and per-minute usage observability stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.
