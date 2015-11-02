**Issue**: https://github.com/zulip/zulip/issues/217

**Goal**: Add a button or link that enables the user to toggle between "edit" and "preview" views when composing a message. The "edit" view displays the raw text, including e.g. markdown operators, while the "preview" view displays the HTML rendered from processing the markdown.

**Use case**: I'm writing a message with markdown elements such as links, emoji, or images, and I want to make sure that they render correctly in the message before posting it. This saves me from needing to go back and edit the message if something renders in an unexpected/unintended way.

## Questions ##
* Which files need to be modified/added? 
  * to add the toggle link: `templates/zerver/compose.html`
  * to do the processing
  * to replace the editing composebox with a preview 


## Notes ##
* Ilona's [emoji feature](https://github.com/zulip/zulip/pull/191/files) modified these files:
  * `static/js/click_handlers.js`
  * `static/js/hotkey.js`
  * `static/js/popovers.js`
  * `static/js/ui.js`
  * `static/styles/zulip.css` 
  * `templates/zerver/compose.html`
  * `zerver/tests/frontend/node/templates.js`
  * added: `static/templates/emoji_popover_content.handlebars`


## Log ##

__2015-11-02__
* Checkout new `preview` branch for this feature
* Start identifying files to modify

## TODO ##

* Add link to area under composebox (in `templates/zerver/compose.html`?)
  * Initial text: "Preview"
  * Toggle text: "Edit"