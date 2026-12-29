# Packet Analysis — sip-video-lab

All captures taken on the VM (bridged interface sees every SIP/RTP packet):

    sudo tcpdump -ni eth0 -s0 -w /tmp/cap-<scenario>.pcap 'port 5060 or portrange 16384-32768'

-s0 keeps full packets so SDP bodies are readable. PCAPs are NOT committed
(.gitignore: *.pcap); the commands below reproduce them exactly. Analysis done in
Wireshark on the Windows host after `scp` transfer.

## Capture A — Registration and digest authentication (cap-reg.pcap)

Filter: sip
Sequence observed: REGISTER -> 401 Unauthorized (WWW-Authenticate, digest challenge)
-> REGISTER with Authorization header -> 200 OK. Proves credentials are challenged,
not accepted blindly.

<!-- 📷 screenshots/pcap-reg-401.png — Wireshark: REGISTER / 401 / REGISTER / 200 sequence -->

## Capture B — Two-party video call (cap-call.pcap)

1. Telephony -> SIP Flows: INVITE -> 100 Trying -> 180 Ringing -> 200 OK -> ACK,
   later BYE -> 200 OK.
<!-- 📷 screenshots/pcap-sip-flow.png — SIP flow ladder diagram -->
2. Open INVITE and 200 OK -> SDP: m=audio with opus/48000 (PT 96), m=video with
   H264/90000 (PT 97) as negotiated in this lab; c= lines carry the LAN addresses
   (.110 / .102 / .250) because network_mode: host puts real interfaces in SDP.
<!-- 📷 screenshots/pcap-sdp.png — SDP body of the 200 OK showing m=audio and m=video -->
3. Telephony -> RTP -> RTP Streams: one audio SSRC pair + one video SSRC pair,
   packet counts in both directions, payload types matching the SDP.
<!-- 📷 screenshots/pcap-rtp-streams.png — RTP streams dialog with 4 streams -->

## Capture C — Conference 3000 with PIN (cap-conf.pcap)

1. INVITE to sip:3000@192.168.1.250, 200 OK when the conference answers.
2. PIN digits appear as RTP payload type telephone-event (RFC 2833), NOT as SIP
   INFO in this configuration: filter rtp and look for event packets after answer.
<!-- 📷 screenshots/pcap-dtmf-pin.png — RTP telephone-event packets carrying the PIN -->
3. Statistics -> Conversations: the server RTP ports fan out to each member address;
   each member receives the mixed (or switched, see troubleshooting case 9) stream.
<!-- 📷 screenshots/pcap-conf-conversations.png — Conversations table showing fan-out -->
4. Codec note: members negotiate independently (1001/1002 opus 48k, MicroSIP PCMA 8k);
   mod_conference transcodes each leg to the profile rate (L16 48k internally).

## Reproduce

    sudo tcpdump -ni eth0 -s0 -w /tmp/cap-reg.pcap 'port 5060'
    sudo tcpdump -ni eth0 -s0 -w /tmp/cap-call.pcap 'port 5060 or portrange 16384-32768'
    sudo tcpdump -ni eth0 -s0 -w /tmp/cap-conf.pcap 'port 5060 or portrange 16384-32768'
    scp yigit@192.168.1.250:/tmp/cap-*.pcap <windows-dir>
