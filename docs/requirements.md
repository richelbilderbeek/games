# Requirements

The requirements of this website.
All requirements are fulfilled.

<!-- markdownlint-disable MD013 --><!-- Tables cannot be split up over lines, hence will break 80 characters per line -->

## Goal

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R1.1 | The goal of this website is to give an overview of Richèl's games, as well as their statuses | Done | [1](https://github.com/richelbilderbeek/games/blob/main/docs/README.md#L9), [2](https://github.com/richelbilderbeek/games/blob/main/docs/statuses.md) |

## Content

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R2.1 | The start page shows a gallery of games, with at least one screenshot per game | Done | [1](https://github.com/richelbilderbeek/games/blob/main/docs/README.md#L9) |
| R2.2 | Each category of games has its own page | Done | [1](https://github.com/richelbilderbeek/games/blob/main/zensical.toml#L22) |
| R2.3 | The start page links to the page of each category | Done | [1](https://github.com/richelbilderbeek/games/blob/main/docs/README.md#L220) |
| R2.4 | The statuses page shows whether each game builds and what its code coverage is | Done | [1](https://github.com/richelbilderbeek/games/blob/main/docs/statuses.md#L12) |
| R2.5 | The statuses page shows the statuses of exactly the games in the gallery on the start page | Done | [1](https://github.com/richelbilderbeek/games/blob/main/docs/statuses.md) |
| R2.6 | There is a page about Richèl | Done | [1](https://github.com/richelbilderbeek/games/blob/main/docs/about_me.md) |

## Website

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R3.1 | The website is built with Zensical | Done | [1](https://github.com/richelbilderbeek/games/blob/main/zensical.toml) |
| R3.2 | A CI script builds and deploys the website to GitHub Pages after each change to the documentation on the `main` branch | Done | [1](https://github.com/richelbilderbeek/games/blob/main/.github/workflows/create_zensical_website.yaml) |

## Continuous integration

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R4.1 | A CI script checks the style of the Markdown files | Done | [1](https://github.com/richelbilderbeek/games/blob/main/.github/workflows/check_markdown.yaml) |
| R4.2 | A CI script checks the spelling of the Markdown files | Done | [1](https://github.com/richelbilderbeek/games/blob/main/.github/workflows/check_spelling.yaml) |
| R4.3 | A CI script checks for broken links in the Markdown files | Done | [1](https://github.com/richelbilderbeek/games/blob/main/.github/workflows/check_links.yaml) |

<!-- markdownlint-enable MD013 -->
