**Goal:** enable `@online` tag, which only notifies currently online users (as opposed to `@all`, which sends notifications to everyone and can get annoying!)

**Use case:** Time-sensitive messages only relevant to users who are currently online and therefore can see it immediately, e.g. "`@online` Meeting in Hopper right now!" 

## Questions ##

* `message_store.js [237]: event.flags.indexOf("wildcard_mentioned")`: what/where is setting the event flags?
* Difference btwn `Message` and `UserMessage`?
* `Recipient` types (in `models.py`; relates to `actions.py` > `do_send_messages()`, etc): What is a `HUDDLE`? Seems like it's grouped with `PERSONAL` in some place(s), `STREAM` in others

## Notes ##

* This will later be generalized to the [[Mention group]] feature

* Main logic that needs to be changed is in `process_message_event()` in `event_queue.py`
* User statuses:
  * `active` users are just those who have active accounts - has nothing to do with online
  * `presences` are those who have e.g. moved their mouse recently in a browser window
  * `idle` users (`event_queue.py` > `[529] receiver_is_idle()`) are those who don't have open event queues (e.g. browser window open) and should receive offline notifications if @-mentioned or PMed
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
    * `zerver/fixtures/bugdown-data.json` - this is run by both the frontend and backend, to make sure that they agree

## Log ##

__2015-10-12__
* Create branch `mention-online-users`
* Identify related files (see above)
* Start marking things to change in:
  * `bugdown/__init__.py`
  * `mention.py`

__2015-10-13__
* Get specific pointers from Tim (see Notes)
* In `models.py`:
  * Add `.mentions_online` property to `Message` 
  * Add `'online_mentioned'` flag field in `UserMessage` in 
* In `message.py`: Add `user_mention_matches_online(mention)`
* In `bugdown/__init__.py`: Add logic to set the `mentions_online` property 
* In `actions.py`: Set `'online_mentioned'` flag
* In `./static/js/composebox_typeahead.js`: 
  * [247 ff] Add `online_item` alongside `all_item` and `everyone_item` 
  * [282] Add `online` alongside `all` and `everyone` to prevent it being considered a user mention ( Gets rid of "online is not subscribed to this stream" warning in frontend)
* In `./static/js/message_store.js`:
  * [99] Add `online_mentioned` to set `message.mentioned` flag


__2015-10-14__
* In `./static/js/message_store.js`:
  * [239] Add `online_mentioned` to set `message.mentioned` flag when a message is edited
* In `echo.js`:
  * [319] Add `username === 'online'` alongside `'all'` and `'everyone'` to convert `@**online**` to `<span ...>@online</span>`
* In `event_queue.py`:
  * [608, 614] Add `and not online_mentioned` as a requirement for sending push notifications (so that it won't message idle users if `online_mentioned` is `True`
* In `tests/frontend/node/composebox_typeahead.js`:
  * [42] Modify `test_begins_typeahead` to account for the new `@online` suggestion (tests now passing)
* In `echo.js`, `message_list_view.js` (and possibly other places):
  * Added a bunch of `console.log` statements to try to identify where the `<span>` is being deleted
* With Tim's help, verify that emails do NOT seem to be being sent to offline users when `@online` is used (yay!) - when an email is sent, it prints to the python console, so the (lack of) emails in the console is the confirmation
* Add `@here` option
  * [x] `mention.py`
  * [x] `composebox_typeahead.js` 252, 287
  * [x] `echo.js` 319
  * [x] `zerver/tests/frontend/node/composebox_typeahead.js` 43
* Remove debug statements:
  * `console.log`s from `echo.js` and `message_list_view.js`
  * `print` and comments from `event_queue.py`
* Use breakpoints instead of console prints (approximate locations):
    * `static/js/echo.js`: 89, 91, 134, 138, 149
    * `static/js/message_list_view.js` 330, 483
* Identified the call that's re-rendering the `@online` tag incorrectly (`message_list_view.js:751`)

__2015-10-15__
* Identified problem case: both `@all` and `@online`
* Tim solved my double-processing issue by noticing a really stupid problem in my `if`/`else` logic in `bugdown/__init__.py`

__2015-10-16__
* Change user emails to `online-users` or `all-users` instead of just `*`:
  * `echo.js` 75-80, 317-320
  * `bugdown/__init__.py` 802
  * `message_list_view.js` 343
* In `bugdown/__init__.py`, refactored `handleMatch()` and `find_user_for_mention()` to be a bit less awkward
* Add tests to `zerver/fixtures/bugdown-data.json`:

* Complete rethink
* Start on the "don't push `mentioned` flag" task
  * `echo.js` 79: `add_message_flags(message)` 
  * `message_store.js` 
    * 98: `add_message_metadata(message)`
    * 238: `update_messages(events)`
  * `message_list_view.js` 346: add class `'user-mention-online'` instead of `'user-mention-me'` to online mention `<span>`
    
 
__2015-10-21__
* New test data from `fixtures/bugdown-data.json` (see below) wasn't working, temporarily took it out
* `event_queue.py` (616): reset to what it was originally (still some cleaning up to do)
* `echo.js` `add_message_flags(message)` (83): push `online_mentioned` flag 
* `message_store.js` (99): set `message.online_mentioned` based on message flags
* `notifications.js` (357): in `speaking_at_me` function, take `online_mentioned` flag into account
  * this sets the `message.contains_mention` property
  * `message.contains_mention` is used by `single_message.handlebars` to include the `mention` class on the message row
  * in `message_list_view.js` the `mention` class is needed on the message row to add the `'user-mention-online'` class to the mention `<span>`
* Add one flags test to `tests/frontend/node/echo.js` (193)
* In `event_queue.py` (608):
~~~
    if not mentioned and (online_mentioned and not idle):
        flags.append('mentioned')
~~~

**TODO:**

* Verify that flags are working as expected (by hand and with tests, see below)

* Clean up `event_queue.py`

* Add feature description to `templates/zerver/features.html (62-63)` (?)

__Testing__
* `tests/frontend/node/echo.js` 176: `test_message_flags()`
  * Test that `@online` (or `@here`) sets `online-mentioned` flag
  * Test that `@online` does NOT set `mentioned` flag
  * Test that `@all @online` or `@Person @online` DOES set `mentioned` flag
~~~
  input = "testing this @**online**";
  message = {subject: "No links here", content: echo.apply_markdown(input), raw_content: input};
  echo._add_message_flags(message);

  assert.equal(message.flags.length, 2);
  assert(message.flags.indexOf('read') !== -1);
  assert(message.flags.indexOf('mentioned') === -1);
  assert(message.flags.indexOf('online_mentioned') !== -1);

  input = "testing this @**all** @**online**";
  message = {subject: "No links here", content: echo.apply_markdown(input), raw_content: input};
  echo._add_message_flags(message);

  assert.equal(message.flags.length, 3);
  assert(message.flags.indexOf('read') !== -1);
  assert(message.flags.indexOf('mentioned') !== -1);
  assert(message.flags.indexOf('online_mentioned') !== -1);
~~~
    
  * New data in `fixtures/bugdown-data.json`
~~~
    {
      "name": "user_mention",
      "input": "@**Cordelia Lear** I have something to tell you!",
      "expected_output": "<p><span class=\"user-mention\" data-user-email=\"cordelia@zulip.com\">@Cordelia Lear</span> I have something to tell you!</p>",
      "bugdown_matches_marked": true
    },
    {
      "name": "wildcard_mention_all_users",
      "input": "@**everyone** better come to my party",
      "expected_output": "<p><span class=\"user-mention\" data-user-email=\"all-users\">@everyone</span> better come to my party</p>",
      "bugdown_matches_marked": true
    },
    {
      "name": "mention_online_users",
      "input": "@**online** leaving now",
      "expected_output": "<p><span class=\"user-mention\" data-user-email=\"online-users\">@online</span> leaving now</p>",
      "bugdown_matches_marked": true
    },
    {
      "name": "wildcard_mention_and_online_mention",
      "input": "@**here** @**all** important announcement!",
      "expected_output": "<p><span class=\"user-mention\" data-user-email=\"online-users\">@here</span> <span class=\"user-mention\" data-user-email=\"all-users\">@all</span> important announcement!</p>",
      "bugdown_matches_marked": true
    }
    {
      "name": "user_mention_and_online_mention",
      "input": "@**Cordelia Lear** brought cookies, get them while you can @**online**",
      "expected_output": "<p><span class=\"user-mention\" data-user-email=\"cordelia@zulip.com\">@Cordelia Lear</span> brought cookies, get them while you can <span class=\"user-mention\" data-user-email=\"online-users\">@online</span></p>",
      "bugdown_matches_marked": true
    }
~~~
  * Formal test that push/email notifications aren't being sent to other users?
  * Test for correct flags in `test_messages.py`? 


