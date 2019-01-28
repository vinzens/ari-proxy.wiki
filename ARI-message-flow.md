# Channel Handling
## Answer Incoming Call
![Incoming Call](https://github.com/vinzens/ari-proxy/wiki/flow_diagramm/basic_call_A_Asterisk.svg)

<!-- participant A
participant Asterisk
participant Stasis
A -> Asterisk: Invite
Asterisk -> A: Try
Asterisk -> Stasis: ARI Event StasisStart
Asterisk -> Stasis: ARI Event A Channel ChannelStateChane "Ring"
Stasis -> Asterisk: ARI CMD POST Channel/ID/answer
Asterisk -> A: SIP 200 OK
Asterisk -> Stasis: ARI RSP 204 OK
Asterisk -> Stasis: ARI Event A Channel ChannelStateChane "UP"
A -> Asterisk : SIP ACK
Note over A,Asterisk: RTP
Stasis -> Asterisk: ARI CMD DELETE Channel/ID
Asterisk -> Stasis: ARI RPS 204 OK
Asterisk -> Stasis: ARI Event A Channel ChannelHangupRequest
Asterisk -> A: SIP Bye
A -> Asterisk: SIP ACK...
-->
## Initiate NON staged Call
![Non Staged outgoing Call](https://github.com/vinzens/ari-proxy/wiki/flow_diagramm/basic_call_Asterisk_A_non_staged.svg)

<!--
participant B
participant Asterisk
participant Stasis
Stasis -> Asterisk: ARI CMD /channel
Asterisk -> Stasis: ARI RSP 200 OK (w/ ID)
Asterisk -> B: SIP REQ Invite
Asterisk -> Stasis: ARI Event Dial (DIALSTATUS: ?)
B -> Asterisk: SIP REP 100 Try
B -> Asterisk: SIP REP 180 Ringing
Asterisk -> Stasis: Event Dial (DIALSTATUS: RINGING)
B -> Asterisk: SIP REP 183 Progress
Asterisk -> Stasis: Event Dial (DIALSTATUS: PROGRESS)
B -> Asterisk: SIP REP 200
Asterisk -> Stasis: Event Dial (DIALSTATUS: ANSWER)
Asterisk -> Stasis: ARI Event StasisStart (able to modify via ARI from here)
-->

## Initiate staged Call
![Non Staged outgoing Call](https://github.com/vinzens/ari-proxy/wiki/flow_diagramm/basic_call_Asterisk_A_staged.svg)

<!--
participant B
participant Asterisk
participant Stasis
Stasis -> Asterisk: ARI CMD /channel/create
Asterisk -> Stasis: ARI RSP 200 OK (w/ ID)
Asterisk -> Stasis: ARI Event StasisStart (able to modify via ARI from here)
Note over Asterisk,Stasis: If bridge needed, bridge here in order to let bridge forward  SIP 183
Stasis -> Asterisk: ARI CMD /channel/ID/vaiable
Asterisk -> Stasis: ARI RSP 204 OK
Stasis -> Asterisk: ARI CMD /channel/ID/dial
Asterisk -> B: SIP REQ Invite
Asterisk -> Stasis: ARI REP 204 OK
Asterisk -> Stasis: ARI Event Dial (DIALSTATUS: ?)
B -> Asterisk: SIP REP 100 Try
B -> Asterisk: SIP REP 180 Ringing
Asterisk -> Stasis: Event Dial (DIALSTATUS: RINGING)

B -> Asterisk: SIP REP 183 Progress
Asterisk -> Stasis: Event Dial (DIALSTATUS: PROGRESS)

B -> Asterisk: SIP REP 200
Asterisk -> Stasis: Event Dial (DIALSTATUS: ANSWER)
-->

# Bridge Handling
## Initiate a Bridge
```
participant Asterisk
participant Stasis
Stasis -> Asterisk: ARI CMD POST bridges/ (w/ body: type, name, id)
Asterisk -> Stasis: ARI RSP 200 OK
Note over Asterisk,Stasis: No Events since no focus/subscription on stasisbus until channel is placed into bridge
```
