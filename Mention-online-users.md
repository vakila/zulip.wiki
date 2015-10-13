**Goal:** enable `@online` tag, which only notifies currently online users (as opposed to `@all`, which sends notifications to everyone and can get annoying!)

**Use case:** Time-sensitive messages only relevant to users who are currently online and therefore can see it immediately, e.g. "`@online` Meeting in Hopper right now!" 

## Questions ##

* What does the `user-mention-me` class in the HTML do?
* Difference btwn `Message` and `UserMessage`?
* `actions.py`: What are `message['active_recipients']` (459), `user_presences` and `presences` (503 ff.)?
* `Recipient` types (in `models.py`; relates to `actions.py` > `do_send_messages()`, etc): What is a `HUDDLE`? Seems like it's grouped with `PERSONAL` in some place(s), `STREAM` in others

## Notes ##

* This will later be generalized to the [[Mention group]] feature

* HTML for `@` mentions:
    ~~~
    <span class="user-mention user-mention-me" data-user-email="*">@all</span>
    <span class="user-mention user-mention-me" data-user-email="me@gmail.com">@Anjana Sofia Vakil (F2'15)</span>
    <span class="user-mention" data-user-email="someperson@email.com">@Some Other Person (F2'15)</span>
    ~~~
* Related files (possibly not a comprehensive list):
  * Backend:
    * `zerver/lib/mention.py`
    * `zerver/lib/event_queue.py`
    * `zerver/lib/actions.py` > 
    * `zerver/lib/bugdown/__init__.py` > `[785] UserMentionPattern`
  * Frontend:
    * `zerver/static/js/echo.js`
    * `zerver/static/js/message_store.js`
  * Testing:
    * `zerver/test_messages.py` > `[438] test_message_mentions`
    * `zerver/tests/frontend/node/echo.js` > `[104] test_marked`, `[176] test_message_flags`
    * `zerver/test_bugdown.py` maybe?

## Log ##

__2015-10-12__
* Create branch `mention-online-users`
* Identify related files (see above)
* Start marking things to change in:
  * `bugdown/__init__.py`
  * `mention.py`
  