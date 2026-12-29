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

![REGISTER CSeq 20 without credentials answered by 401 Unauthorized: WWW-Authenticate Digest realm 192.168.1.250, nonce 500d5ee7…, MD5, qop=auth](../screenshots/pcap-reg-401-a.png)

![REGISTER CSeq 21 with Authorization digest (nc=00000001) and 200 OK binding the contact for 3600 s — registrar auth is 401/WWW-Authenticate, unlike INVITE auth which is 407/Proxy-Authenticate](../screenshots/pcap-reg-401-b.png)

## Capture B — Two-party video call (cap-call.pcap)

1. Telephony -> SIP Flows: INVITE -> 100 Trying -> 180 Ringing -> 200 OK -> ACK,
   later BYE -> 200 OK.
![SIP flow ladder diagram](../screenshots/pcap-sip-flow.png)

![407 Proxy Authentication Required for the INVITE: Digest realm, nonce, MD5, qop=auth — calls are challenged, not only registrations](../screenshots/pcap-407-challenge.png)

![Authenticated INVITE (CSeq 21) reusing the same nonce, nc=00000001](../screenshots/pcap-invite-auth.png)
![BYE with Reason Q.850 cause=16 NORMAL_CLEARING: clean teardown](../screenshots/pcap-bye.png)
2. Open INVITE and 200 OK -> SDP: m=audio with opus/48000 (PT 96), m=video with
   H264/90000 (PT 97) as negotiated in this lab; c= lines carry the LAN addresses
   (.110 / .102 / .250) because network_mode: host puts real interfaces in SDP.
![SDP body of the 200 OK showing m=audio and m=video](../screenshots/pcap-sdp.png)
3. Telephony -> RTP -> RTP Streams: one audio SSRC pair + one video SSRC pair,
   packet counts in both directions, payload types matching the SDP.
![RTP streams dialog with 4 streams](../screenshots/pcap-rtp-streams.png)

## Capture C — Conference 3000 with PIN (cap-conf.pcap)

1. INVITE to sip:3000@192.168.1.250, 200 OK when the conference answers.
2. PIN digits appear as RTP payload type telephone-event (RFC 2833), NOT as SIP
   INFO in this configuration: filter rtp and look for event packets after answer.
![RTP telephone-event packets carrying the PIN](../screenshots/pcap-dtmf-pin.png)

![RFC 2833 detail: PIN digit as telephone-event PT 101, End bit and duration visible, on the member conference audio leg](../screenshots/pcap-dtmf-pin-detail.png)

![Conference 200 OK (CSeq 22) with Contact ;isfocus (RFC 4579 focus); SDP adds m=video 16548 H264/90000](../screenshots/pcap-isfocus.png)
3. Statistics -> Conversations: the server RTP ports fan out to each member address;
   each member receives the mixed (or switched, see troubleshooting case 9) stream.
![Conversations table showing fan-out](../screenshots/pcap-conf-conversations.png)
4. Codec note: members negotiate independently (1001/1002 opus 48k, MicroSIP PCMA 8k);
   mod_conference transcodes each leg to the profile rate (L16 48k internally).

## Reproduce

    sudo tcpdump -ni eth0 -s0 -w /tmp/cap-reg.pcap 'port 5060'
    sudo tcpdump -ni eth0 -s0 -w /tmp/cap-call.pcap 'port 5060 or portrange 16384-32768'
    sudo tcpdump -ni eth0 -s0 -w /tmp/cap-conf.pcap 'port 5060 or portrange 16384-32768'
    scp yigit@192.168.1.250:/tmp/cap-*.pcap <windows-dir>
