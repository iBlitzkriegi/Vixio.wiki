**Effects:**
* reply (to|with) [discord ][message ][with ]%string%
* [discord ]set [discord ]user[s] game to %string% 
* delete [discord ]message [with id]%string%
* [discord ]login to [discord ]user with token %string%
* [discord ]logout of [discord ]user
* [discord ]send %string% to [discord ]channel with id %string%
* send discord message [of ]%string% to [user ][with id ]%string%
* [discord ]set [discord ]user[s ]idle state [to ]%boolean%
* (make|create) codeblock %string% [with lang %-string% ]for [channel ]%string%
* discord give user %string% [discord ]role [with id ]%string% [in %-string%]
* discord remove user %string% from [discord ]role [with id ]%string% [in %-string%]
* [discord ]set [discord ]guild %string% name to %string%
* [discord ]set [discord ]channel %string% name to %string%
* [discord ]set [discord ]channel %string% topic to %string%
* [discord ]pin [discord ]message %string%
* [discord ]set [discord ]channel %string% position to %integer%
* [discord ]set nickname of [discord ]user %string% to %string%[ in %-string%]
* [discord ]set [discord ]user[s] avatar to %string
* send typing in [discord ]channel [with id ]%string%

**Conditions:**
* [discord ]user is logged in
* [discord ]user (isnt|isn't) logged in
* %string% (starts|begins) with %string%
* [discord ]user is a bot[ account]
* [discord ]user (isnt|isn't) a bot[ account]
* message contains mentioned users

**Expressions:**
* name of [discord ][guild ]%string%
* id of [discord ]guild %string%
* owner of [discord ][guild ]%string%
* size of [discord ][guild ]%string%
* region of [discord ][guild ]%string%
* [discord ]name of [discord ]channel [with id ]%string%
* [discord ]topic of [discord ]channel [with id ]%string%
* [discord ]pinned messages in [discord ]channel [with id ]%string%
* [discord ]users in [discord ]channel [with id ]%string%
* [discord ]position of [discord ]channel [with id ]%string%
* [discord ]current game of [user ][with id ]%string%
* [discord ]discriminator of [user ][with id ]%string%
* [discord ]status of [user ][with id ]%string%
* [discord ]mention tag of [discord ]role [with id ]%string%
* [discord ]name of [discord ]role [with id ]%string%
* [discord ]avatar url of [discord ]user [with id ]%string%
* [discord ]mention tag of [user ][with id ]%string%
* [discord ]id of [user ][with id ]%string%
* [discord ]username of [discord ][user ][with id ]%string%
* [event-]channel
* [event-]-mentioned
* [event-]string
* [event-]message
* [event-]user
* [event-]guild

**Events:**
* [discord ]guild message [receive][d]
* [discord ]private message [receive][d]
* [discord ]guild [member ]leave
* [discord ]guild [member ]join