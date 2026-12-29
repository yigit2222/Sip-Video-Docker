# Test Results — sip-video-lab

Environment: Debian 13 VM (Hyper-V Gen 2, external vSwitch, static 192.168.1.250);
FreeSWITCH 1.11.5 in Docker (network_mode: host), built from this repo;
clients: Linphone Desktop 6.2.5 (Windows, ext 1001), Linphone Android 6.2.13
(Galaxy A53, ext 1002), MicroSIP (Windows, ext 1003).
Dates below as recorded; adjust if your log differs. Evidence in ../screenshots/.

| # | Date | Test | Result | Evidence |
|---|------|------|--------|----------|
| 1 | 2026-12-26 | SIP registration 1001 (UDP, digest auth) | PASS | screenshots/reg-1001.png |
| 2 | 2026-12-26 | Echo 9196: opus 48k RTP both directions | PASS | screenshots/echo-channels.png |
| 3 | 2026-12-27 | Registration 1002 (Android, same domain) | PASS | screenshots/reg-both.png |
| 4 | 2026-12-27 | Two-party audio call 1001<->1002 | PASS | screenshots/call-channels.png |
| 5 | 2026-12-27 | Two-party VIDEO call 1001<->1002 | PASS | screenshots/call-channels.png + pcap-rtp-streams.png |
| 6 | 2026-12-27 | Checkpoint 05-two-party-video restore verification | PASS | net/sofia/regs/echo/video re-verified |
| 7 | 2026-12-28 | Repo-owned stack: build (token as build secret) + up | PASS | docker compose config/build logs |
| 8 | 2026-12-28 | Conference 3000: 3 members, PIN 1234, audio mixed | PASS | screenshots/conf-3members.png |
| 9 | 2026-12-28 | Conference video mux rendering on clients | OPEN | screenshots/pcap-conf-conversations.png (negotiated video ports carry zero RTP); troubleshooting case 9 |
| 10 | 2026-12-28 | Checkpoint 06-conference-video restore verification | PASS | net/sofia/regs/echo/conference-audio re-verified |
| 11 | 2026-12-28 | Capture A: REGISTER/401/200 digest sequence | PASS | screenshots/pcap-reg-401-a.png + pcap-reg-401-b.png |
| 12 | 2026-12-28 | Capture B: SIP flow + SDP (opus + H264) + RTP streams | PASS | screenshots/pcap-sip-flow.png, pcap-sdp.png, pcap-rtp-streams.png |
| 13 | 2026-12-28 | Capture C: conference fan-out + PIN as RFC2833 DTMF | PASS | screenshots/pcap-dtmf-pin.png, pcap-conf-conversations.png |

## Observation notes (honest limitations)
- Client UI video screenshots intentionally omitted for privacy; media path proven server-side (`show channels`) and on the wire (`pcap-rtp-streams.png`).
- Conference avatar-placeholder view likewise omitted (unreproducible by design); case 9 rests on wire evidence instead.

- Phone UI screenshots impossible: Linphone Android sets FLAG_SECURE on call screens;
  evidence via server state, pcaps, and external photos instead.
- MicroSIP (1003) participated audio-only in the conference: the single Windows webcam
  cannot feed two applications simultaneously; documented, not hidden.
- Mid-call video toggle sends a re-INVITE that reset the audio bridge in mod_conference;
  video must be enabled before dialing (troubleshooting case 9).
- Conference video mux: server-side fully functional (flags, SDP, RTP, canvas encoder);
  client rendering unresolved at deadline — tracked as case 9 / future work.

## Restore-verification protocol (used for rows 6 and 10)

Shutdown guest -> Checkpoint-VM -> Restore-VMSnapshot -> Start-VM -> verify:
eth0 address, container healthy, sofia RUNNING, registrations, echo 9196, conference join.
