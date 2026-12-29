# sip-video-lab

A reproducible, packet-provable SIP + video-conferencing lab: FreeSWITCH 1.11.5 in
Docker (host networking) on a bridged Linux VM, three SIP clients, PIN-protected
video conference room 3000, and full protocol-level evidence. Built as a portfolio
piece for public-sector video-conferencing (SEGBIS-class) engineering roles.

<!-- 📷 screenshots/hero.png — best visual: two-party video call or conference view -->

## What it demonstrates

- SIP registration with digest authentication (1001-1003), proven on the wire
- Two-party audio+video calls (opus / H264-VP8 negotiation visible in SDP)
- Multi-party conference 3000 with PIN (RFC2833 DTMF), mod_conference mixing
- Reproducible infrastructure: Hyper-V bridged VM, static addressing, checkpoint ritual
- Honest engineering: ten troubleshooting case studies, including one OPEN investigation
  (conference video mux client rendering, case 9)

## Architecture

    LAN 192.168.1.0/24
      Windows host (.110): Linphone 1001, MicroSIP 1003, Wireshark
      Android (.102):      Linphone 1002
      VM sip-lab (.250 static): Docker, FreeSWITCH, network_mode: host

<!-- 📷 screenshots/net-topology.png — same diagram as docs/network-configuration.md -->

## Quickstart (Linux + Docker Compose v2, LAN host)

    cp env.example .env        # set passwords; SIGNALWIRE_TOKEN needed only to BUILD
    ./docker-env build         # token consumed as BuildKit secret, never in a layer
    ./docker-env up -d
    # clients: register 1001-1003 @ <this host's LAN IP>, UDP; conference: dial 3000, PIN per .env

Docker Desktop (Win/mac) is NOT supported for the server: host networking must reach
the physical LAN (see docs/network-configuration.md). Published image (v1.0.0 tag):
`docker pull ghcr.io/<owner>/sip-video-lab:1.0.0` — runs without any SignalWire account.

## Documentation

- docs/network-configuration.md — topology, addressing decisions, hygiene policy
- docs/packet-analysis.md — captures, Wireshark walkthrough, SDP/RTP findings
- docs/troubleshooting.md — ten case studies (symptom/diagnosis/fix/lesson)
- tests/test-results.md — test matrix, evidence index, honest limitations

## Security notes

- LAN-only by design; never expose 5060/udp or the RTP range to the internet.
- FreeSWITCH <=1.11.5 has an unreviewed advisory (CVE-2026-152876, mod_sofia presence
  XML injection, CVSS 5.3): no vendor fix confirmed at writing; this lab disables
  presence-facing exposure and treats the image as educational, not production.
- SignalWire token is build-time only; TLS material is runtime-generated and git-ignored;
  per-user random passwords are on the roadmap (lab currently uses a shared .env password).

## License

MIT (configuration and docs). FreeSWITCH itself: MPL-2.0; base image packages: their own terms.
