**Effects:**
* [discord ]login to [discord ]user with token %string%
* [discord ]logout of [discord ]user
* [discord ]send %string% to [discord ]channel with id %string%
* send discord message [of ]%string% to [user ][with id ]%string%
* reply (to|with) [discord ][message ][with ]%string%
* send typing in [discord ]channel [with id ]%string%
* [discord ]set [discord ]user[s] game to %string%
* (make|create) codeblock %string% [with lang %-string% ]for [channel ]%string%
* [discord ]set [discord ]user[s ]idle state [to ]%boolean%
* delete [discord ]message %string%

**Conditions:**
* [discord ]user is logged in
* [discord ]user (isnt|isn't) logged in
* %string% (starts|begins) with %string%
* [discord ]user is a bot[ account]
* [discord ]user (isnt|isn't) a bot[ account]
* message contains mentioned users

**Expressions:**
* [event-]message
* [event-]mentioned
* [discord ]username of [discord ][user ][with id ]%string%
* [event-]string
* [event-]channel
* [event-]user
* mentioned user at %number%
* [discord ]id of [user ][with id ]%string%
* [discord ]mention tag of [user ][with id ]%string%
* [discord ]mention tag of [discord ]role [with id ]%string%

**Events:**
* [discord ]guild message [receive][d]
* [discord ]private message [receive][d]
* [discord ]guild [member ]leave
* [discord ]guild [member ]join