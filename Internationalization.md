# Introduction

Internationalization in SAFE front-end code relies on [Angular Internationalization](https://angular.io/guide/i18n-overview).

Angular is using [ngx-translate](http://www.ngx-translate.com/) library in order to provide translations of content, and switch between them.

During development, you should avoid putting any static text in a component or a service. All content must use Internationalization.

Angular can be translated in different ways. This page explains the solution we agreed on for SAFE platform.

# Structure

Content translation is based on key / value pairs. Each language to translate to must have a dedicated JSON file, called '<language-short-code>.json' ( ex: en.json for English ), located in projects/safe/src/i18n folder.

Each Angular component / service that needs translation must use the TranslateModule provided by @ngx-translate/core library.

The text can be translated in the template:
```html
<div class="toolbar">
    <div class="toolbar-buttons">
        <safe-button variant="danger" (click)="onClose()">{{'common.close' | translate}}</safe-button>
    </div>
</div>
```

or in the typescript class:
```typescript
const name = this.translate.instant('common.settings')
```

Depending on putting text dynamically or not in the platform, implementation may vary. You are encouraged to look at Angular documentation about that, if you don't find a suitable example in SAFE code.

The test.json file is only used during development, in order to quickly see what would not be translated in the platform, replacing all texts by '*****' dummy text.

The assets are shared between the projects, making it easy to translate all modules at the same time. This is done in the angular.json file, by including the assets in the build of the projects:

```json
              {
                "glob": "**/*",
                "input": "projects/safe/src/i18n/",
                "output": "/assets/i18n/"
              }
```

## Key / Value logic

At the moment, translation files are divided into 4 categories:
* common: All texts that can define a generic action, a simple reusable word, or a common feature, like filtering or pagination
* pages: All texts that are linked to a specific page, like title of application list page
* components: All texts that are linked to a specific component, like record history component content, or new form modal
* models: Specific actions on a model, and fields of objects

Whatever the category your content should fall under, try to keep the key simple. It is fine to nest the properties in the JSON, but each part of the path of the key should permit to quickly know what is the usage of the key, by reading segments from left to right.

It is also important to avoid using too many characters in a segment. The key should not be the English content put in a JSON format.
For example:

```json
"components.queryBuilder.hint.style": "Styling rules make records with important information stand out. When a record matches more than one rule, the first rule is used."
```
is fine, but we should avoid to use something like:

```json
"stylingRuleHighlightsImportantInformation": "Styling rules make records with important information stand out. When a record matches more than one rule, the first rule is used."
```

# Dev tools

## I18n Ally

If you're working with VSCode ( and this is what we recommend as IDE ), you can download the [i18n Ally extension](https://marketplace.visualstudio.com/items?itemName=Lokalise.i18n-ally).

Features of this extension:
- Translation progress: it detects the keys, and can determine if any key is used by the system without being covered by other translation files
- Annotate translation keys with values: if the translation key is found in the translation files, the value will appear in your current file:
![Capture d’écran 2022-03-30 à 18 30 56](https://user-images.githubusercontent.com/50317271/160885390-801e3723-7196-4429-8ffb-f6ebb41f7c49.png)

## Test file

It is not required to work on test file. This file will automatically be completed, whenever a new commit is created.

The command that will do the trick is:
```
npm run check-i18n
```
It can be executed manually if needed.


