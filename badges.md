# Language badges

Badges used in the **Language(s)** column of the README tables. Language badges use [shields.io](https://shields.io) with [Simple Icons](https://simpleicons.org) logos. The Closed Source badge is a local SVG in `assets/`.

| Language | Badge |
| -------- | ----- |
| Kotlin | ![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white) |
| Java | ![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white) |
| Swift | ![Swift](https://img.shields.io/badge/-Swift-F05138?style=flat&logo=swift&logoColor=white) |
| Dart | ![Dart](https://img.shields.io/badge/-Dart-0175C2?style=flat&logo=dart&logoColor=white) |
| Flutter | ![Flutter](https://img.shields.io/badge/-Flutter-02569B?style=flat&logo=flutter&logoColor=white) |
| JavaScript | ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) |
| Ember.js | ![Ember.js](https://img.shields.io/badge/-Ember.js-E04E39?style=flat&logo=emberdotjs&logoColor=white) |
| TypeScript | ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) |
| Deno | ![Deno](https://img.shields.io/badge/-Deno-000000?style=flat&logo=deno&logoColor=white) |
| C++ | ![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white) |
| Qt | ![Qt](https://img.shields.io/badge/-Qt-41CD52?style=flat&logo=qt&logoColor=white) |
| Python | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white) |
| Go | ![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat&logo=go&logoColor=white) |
| Rust | ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat&logo=rust&logoColor=white) |
| Vue.js | ![Vue.js](https://img.shields.io/badge/-Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white) |
| Closed Source | ![Closed Source](assets/closed-source.svg) |

## Markdown snippets

Copy the snippet for a language into the table cell, separated by a space when an entry uses more than one language.

```markdown
![Kotlin](https://img.shields.io/badge/-Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Swift](https://img.shields.io/badge/-Swift-F05138?style=flat&logo=swift&logoColor=white)
![Dart](https://img.shields.io/badge/-Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/-Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Ember.js](https://img.shields.io/badge/-Ember.js-E04E39?style=flat&logo=emberdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Deno](https://img.shields.io/badge/-Deno-000000?style=flat&logo=deno&logoColor=white)
![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/-Qt-41CD52?style=flat&logo=qt&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat&logo=rust&logoColor=white)
![Vue.js](https://img.shields.io/badge/-Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![Closed Source](assets/closed-source.svg)
```

## Adding a new language

1. Pick the language's brand colour as a 6-digit hex code, without the `#`.
2. Find the logo name on [simpleicons.org](https://simpleicons.org). If there is no logo, leave out `&logo=...&logoColor=...`.
3. Use this format:

```markdown
![Name](https://img.shields.io/badge/-Name-RRGGBB?style=flat&logo=logoname&logoColor=white)
```

Use `logoColor=black` on light backgrounds such as JavaScript's yellow.

## Closed Source badge

Use the Closed Source badge in the Language(s) column for closed-source software instead of a language badge:

```markdown
![Closed Source](assets/closed-source.svg)
```

Simple Icons has no generic lock logo, and shields.io custom-logo data URIs do not render reliably through GitHub, so this badge is hosted in the repo at `assets/closed-source.svg`. Copy the snippet exactly as shown.
