# Troubleshooting Case Studies — sip-video-lab

Format: Symptom / Diagnosis / Fix / Lesson. Case numbers are referenced from other docs.

## Case 1 — VirtualBox bridged Wi-Fi: DHCP DISCOVER unanswered
Symptom: VM on bridged Wi-Fi sent DHCPDISCOVER, never received OFFER; static IP gave
one-way reachability. Diagnosis: host runs Hyper-V/WHP; VirtualBox bridging over a
Wi-Fi adapter under that stack is unreliable. Fix: migrated to Hyper-V external vSwitch.
Lesson: pick the hypervisor whose bridge actually works on the host, verify with DHCP
before installing anything.

## Case 2 — Hyper-V Gen 2 VM stops at UEFI boot summary
Symptom: installer ISO never booted. Diagnosis: New-VM -Generation 2 creates NO DVD
drive; also Secure Boot default template rejects non-Windows loaders.
Fix: Add-VMDvdDrive + Set-VMFirmware -SecureBootTemplate MicrosoftUEFICertificateAuthority.
Lesson: Gen 2 = UEFI; check firmware template and device list before blaming the ISO.

## Case 3 — Saved-state corruption (0xC0370027) and disk pressure
Symptom: VM refused to start after host sleep; C: had ~8.7 GB free. Diagnosis: pause/save
states of a 4 GB-RAM VM are multi-GB files; low disk corrupted one.
Fix: Remove-VMSavedState; AutomaticStopAction ShutDown; AutomaticCheckpointsEnabled
$false; checkpoints only with guest shut down; disk cleanup.
Lesson: checkpoints of running VMs cost RAM-sized disk; make off-state checkpoints policy.
<!-- 📷 screenshots/ts-savedstate.png — Hyper-V error 0xC0370027 and disk free space -->

## Case 4 — DHCP lease drift broke clients and server domain
Symptom: after reboot, VM moved .112 -> .104; registrations and directory domain stale.
Diagnosis: FreeSWITCH domain follows local_ip_v4; clients pointed at the old lease.
Fix: static 192.168.1.250 in /etc/network/interfaces; clients configured once.
Lesson: servers get static addresses (or DHCP reservations); never let identity drift.

## Case 5 — Container DNS dead: STUN failure kills mod_sofia
Symptom: after IP change + reboot, sofia status empty; fs_cli: "sofia status Command not
found". Logs: STUN Failed [Remote Address Error] -> Invalid ext-rtp-ip/ext-sip-ip ->
Error Loading module mod_sofia.so. Diagnosis: container /etc/resolv.conf is generated at
container START; it started while host DNS was broken, so it had zero nameservers;
vars.xml used stun:stun.freeswitch.org for external IPs; failed STUN aborts module load.
Fix: fix host resolv.conf; docker compose up -d --force-recreate; replace stun: values
with $${local_ip_v4} (LAN labs need no STUN); disable mod_signalwire.
Lesson: container resolv.conf != host resolv.conf after the fact; remove internet
dependencies from LAN-only configs.
<!-- 📷 screenshots/ts-sofia-stun.png — log lines: STUN failed -> invalid ext ip -> module load abort -->

## Case 6 — External vSwitch deleted: VM silently loses its NIC
Symptom: VM "not working" after the switch was removed from Virtual Switch Manager.
Diagnosis: deleting a vSwitch disconnects dependent VM NICs; recreating the switch does
NOT reattach them. Fix: New-VMSwitch (same name) + Connect-VMNetworkAdapter.
Lesson: the vSwitch is infrastructure; document it as untouchable.

## Case 7 — Mangled multi-line paste overwrote docker-compose.yml
Symptom: docker compose: "yaml: line 10: did not find expected document start".
Diagnosis: a broken backslash-continuation turned a multi-source cp into a 2-arg copy:
Dockerfile content landed in docker-compose.yml (and was then copied into our repo).
Fix: git restore docker-compose.yml in the reference clone; re-copy; validate with
docker compose config before use. Lesson: prefer single-line commands in fragile
consoles; validate YAML after any bulk edit; keep upstream clones pristine for recovery.

## Case 8 — Dialplan shadowing: conference used the wrong profile
Symptom: dialing 3000 joined a rate-8000 conference despite our video profile.
Diagnosis: vanilla nb_conferences (^(30\d{2})$ -> $1-${domain_name}@default) precedes
appended extensions; first match wins. A broad sed also corrupted unrelated fifo lines.
Fix: repoint the 30xx action to $1@video3000; revert fifo damage; restart to clear the
stale dynamic conference. Lesson: read existing dialplan before appending; sed narrowly;
reloadxml does not rebuild live conferences.

## Case 9 — OPEN: conference video mux renders avatars on clients
Symptom: 3 members in 3000@video3000, flags video_muxing, SDP m=video H264/90000
sendrecv, RTP flowing both directions on the video ports, canvas encoder opens
(h264 libx264 640x480) — yet Linphone clients show avatar placeholders.
Tried: video-codec-name VP8 (param not honored; members then joined without video
flags); mid-call video toggle (re-INVITE reset the audio bridge — enable video BEFORE
dialing); VP8-only client codec lists; video-mode transcode.
Status: UNRESOLVED at deadline; demo uses proven two-party video + three-party audio
conference with PIN. Future work: client-side decoder path (openh264 availability),
canvas-to-member codec matrix, fs_cli video debug on a controlled 2-node setup.
Lesson: server-side "video negotiated + packets flowing" does not equal rendered video;
keep client decoder capability in the suspect list.
<!-- 📷 screenshots/ts-conf-avatars.png — Linphone in conference showing avatar tiles instead of video -->

## Case 10 — Client identity vs registrar after server IP change
Symptom: registrations kept showing the OLD domain after updating only the registrar URI.
Diagnosis: SIP AOR (user@domain) and registrar are separate; directory lookup uses the
AOR domain. Linphone 6 locks identity after creation. Fix: delete + recreate the account
with the new domain. Lesson: change identity and transport targets together.
