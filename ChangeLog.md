## 0.4 In development

validate it will be useful when it did works as browser's [new tab addon](https://addons.mozilla.org/en-US/firefox/addon/tabwebby/)

### Feature

* support template string
* cache dialogs

### Change
* rename project to webby
* open app in same page
* Not clean input when open app

## 0.3 2016/1/10

validate verbs could be store locally in indexedDB and extensible

### Feature

* let user able to add/remove app to the `open` verb
* add commitizen support
* store and access verbs through indexedDB

### Fix

* clear input field after click suggestion field
* fix auto gh-pages deployment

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
