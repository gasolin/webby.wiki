## 0.6 In development

validate with commands concept, web service api can be run as alias or batch executed


## 0.5 2016/1/25

validate its possible to wrap web service api as command

**CACHED VERBS MAY CLEANED WHEN DEFAULT VERBS GET UPDATE**
Note the prototype is not stable yet, your cached entry will be cleaned when default verbs is updated

### Feature

* add IFTTT as new verbOpen type option 
* able to add/remove search provider locally
* user will got updated version without manually reset verbs when verbs updated

credit: gasolin

## 0.4 2016/1/17
**NEED RESET TO DEFAULT VERBS**
Note the protoype is not stable yet, the syntax will changing and cause cached data obsolete. When you met issue, please run `config > config addons` and tap `RESET TO DEFAULT VERBS`

validate the prototype will be useful when it did works as Firefox browser [new tab addon](https://addons.mozilla.org/en-US/firefox/addon/tabwebby/)

### Feature

* Available as Firefox browser [new tab addon](https://addons.mozilla.org/en-US/firefox/addon/tabwebby/)
* support template string
* cache last 8 messages when reopen the page
* type address could open url directly

### Fix
* always scroll to the latest dialog
* Not clean input when open app
* can search term with multiple spaces
* type full 'open' or 'config' to show correct suggest tag
* suggestion field should list all providers when type verb name on searchbar
* show tip when typing only matched keyword but with on search term

### Change
* rename project to webby
* open app in same page
* use custom template string for search terms and bot conversations
* move bot response in a module so we can change personality in the future
* add version to each verb so we can update them when version pumped in the future
* store timestamp in chat object so we can show times in each dialog in the future
* refactor _renderChatBox to DialogManager 
* refactor wrap verb handlers to verbXxxHandler.runCommand/.createSuggestion methods

credit: gasolin, shinglyu

## 0.3 2016/1/10

validate verbs could be store locally in indexedDB and extensible

### Feature

* let user able to add/remove app to the `open` verb
* add commitizen support
* store and access verbs through indexedDB

### Fix

* clear input field after click suggestion field
* fix auto gh-pages deployment
* fix 2-column layout

### Change

* change to 2 column UI
* add MPL 2.0 license
* refactor core functions
* add `config settings` command to see detail attributes of each verb plugin

credit: gasolin, youwenliang

## 0.2 2016/1/3

validate the prototype structure could be more extensible

### Feature
* add weather widget
* run eslint check on travis

### Fix
* hide iframe border #14 

### Change
* add google tasks widget
* refactor renderTags/renderSuggestion/queryInstantSuggestions to parse with parseResult object

credit: gasolin

## 0.1 2016/1/1

Validate what if we use it as a browser new tab

### Feature
* support open url with iframe in dialog (**widget**)

### Change
* fork from [moonbar](https://github.com/gasolin/moonbar) to chat like interface
* update library versions

credit: gasolin, shinglyu

## Prototype

Validate search bar could be more useful with [tag suggestion](https://github.com/gasolin/webby#order-tag-suggestion-interface)
