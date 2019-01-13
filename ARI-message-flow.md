Initiate staged Call

```
participant B
participant Asterisk
participant Stasis
Stasis -> Asterisk: ARI CMD /channel/create
Asterisk -> Stasis: ARI RSP 200 OK (w/ ID)
Asterisk -> Stasis: ARI Event StasisStart (able to modify via ARI from here)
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
```