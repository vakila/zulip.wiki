**Goal:** enable `@online` tag, which only notifies currently online users (as opposed to `@all`, which sends notifications to everyone and can get annoying!)

**Use case:** Time-sensitive messages only relevant to users who are currently online and therefore can see it immediately, e.g. "`@online` Meeting in Hopper right now!" 

## Notes ##

* This will later be generalized to the [[Mention group]] feature

* Related files:
  * Backend:
    * `zerver/lib/mention.py`
    * `zerver/lib/event_queue.py`
    * `zerver/lib/actions.py` > 
    * `zerver/lib/bugdown/__init__.py` > `UserMentionPattern`
  * Frontend:
    * `zerver/static/js/echo.js`
    * `zerver/static/js/message_store.js`

## Log ##

__2015-10-12__
* Create branch `mention-online-users`
* Identify related files (see above)
  