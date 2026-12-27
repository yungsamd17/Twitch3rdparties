# Contributing

Thanks for helping keep this list accurate. Please read this guide before opening a pull request or issue.

## What to add

- Clients, mods, patches, web front-ends, browser extensions, ad-blocking tools, and other software for Twitch.
- Each entry must link to somewhere people can get or check the software: a repository, store page, or official website.
- Discontinued or unfinished projects are welcome. Mark them 🔴 so people know they exist and why they are not recommended.
- Do not add sites that only offer pre-modded APKs with no source, no maintainer, and no reports you can link to. If there are verified reports of malware or scams, add the entry with a ⛔ warning instead.

## Submission policy

This is a curated list, not a place to advertise a new project. A project is listed because people already use it and it is good enough to recommend, not because its author wants users.

### No self-promotion

- Do not submit a project you made, maintain, contribute to, or have a financial interest in. Maintainer submissions for a new entry will be closed.
- If a project is genuinely widely used, an independent user can submit it. The maintainer can then help correct facts about an existing entry, update its status, or report a safety problem.
- Do not ask friends, alt accounts, or your own community to submit or upvote a project for you. That is still self-promotion.
- Stars, forks, and download counts bought, begged for, or produced by bots do not count as adoption.

### Adoption and maturity

A new entry needs evidence that people other than the author actually use the project. Link to that evidence in the pull request. Useful evidence includes:

- a store listing with real installs, ratings, or reviews;
- sustained downloads or active users over time, not one launch-day spike;
- independent reviews, guides, or mentions by people who are not the author;
- issues, pull requests, translations, or support questions from real users;
- packaging by a store, distro, or other third party.

No single number guarantees a listing. A few GitHub stars, a new repository, or a recent burst of commits is not enough on its own.

The project also needs to be mature enough to recommend:

- a public, usable release, not only source code or a demo;
- clear install and usage instructions;
- maintenance over time, with releases or fixes that respond to real use;
- permissions and network services explained where they are broad or unusual.

New, early, or little-used projects are normally not listed, even as 🔵. 🔵 is for a project with real adoption that is still in beta, not a way around this policy. Discontinued projects that were once widely used can still be listed as 🔴, because the list also records what existed.

### Required disclosures

Entries must state plainly, in the entry itself:

- **ToS-relevant automation or workarounds:** auto-claiming channel points or drops, ad blocking or ad avoidance, automated viewing or chat, proxies, and anything else that may violate Twitch's Terms of Service. Mark it with ⛔ where there is a real account or ToS risk.
- **Manual installation:** no store listing, sideloading, loading an unpacked browser extension, unsigned builds, or manual updates. Manual-only installation counts against maturity and is normally a reason not to list a little-used project.

Hiding either of these, in the entry or in the pull request, is grounds for closing the pull request or removing the entry.

### Review

Listing is at the maintainers' discretion. A closed submission is not a judgement that a project is bad, only that it does not meet this policy yet. It can be submitted again by an independent user once there is real adoption to link to. Existing entries may be reviewed against this policy and removed if they no longer meet it, with safety warnings kept where people need to see them.

## Required fields

Every entry needs these columns:

| Field | What to write |
| ----- | ------------- |
| Name | The project name, linked to its repository or store page |
| Features | One or two short sentences about what it does. Keep it neutral; no marketing wording. |
| Language(s) | The language badges from [badges.md](badges.md). Use the Closed Source badge from [badges.md](badges.md) for closed-source software. |
| Development Status | One status symbol from the legend below, plus a short note if needed |

## Status legend

| Symbol | Meaning |
| ------ | ------- |
| 🟢 | Active |
| 🔵 | Active, but in beta / early / still in development |
| 🟠 | Slow, on hiatus, or activity not confirmed |
| 🔴 | Discontinued, archived, abandoned or outdated |
| ⛔ | Warning (malware risk, ToS risk, privacy concern) |

## Choosing a status

- Check the project's recent commits and releases yourself. Do not copy a status from an older list or from a README.
- Avoid version numbers and last-push dates in entries where they would go stale on every release. Exceptions: a pinned supported Twitch version for patch sources, and a date that is the reason for a status (for example development ceasing or a long inactivity gap). Keep those short and check them when auditing.
- Describe the state with the symbol and, where it helps, a short qualifier such as "stable releases are outdated, use the dev build".
- If a project is still developed but its stable release is old, say so in the status note.
- If you are not sure, use 🟠 and say what you could not confirm.

## Discontinued projects

Archived, discontinued, and long-inactive projects go in [DISCONTINUED.md](DISCONTINUED.md), with a 🔴 row in the README pointing to the details there. An entry qualifies for DISCONTINUED.md if it is archived, if its last commit or release is about six years old or more, if it has been abandoned with no progress for years, or if it is pinned to an old Twitch version that is no longer usable as a current client. State the last activity and a current alternative where one exists. A project that was once widely used can stay listed as 🔴 even though new little-used projects are not added.

## Warnings (⛔)

- Mark an entry with ⛔ instead of removing it. People should still be able to find it and see the warning.
- Give a reason in the status cell, for example "uses a third-party proxy", "may violate Twitch ToS", or "reported malware".
- Link to a source for the warning, such as a report, issue, store review, or official documentation.

## Opening a pull request

1. Fork the repository and create a branch for your change.
2. Keep each pull request to one entry or one status change.
3. Put the entry in the right section and table. Check the existing sections first.
4. In the pull request description, link to the project's repository or store page and say how you checked its status.
5. For a new entry, also link to the adoption evidence required by the submission policy above, and state that you are not the project's author, maintainer, or contributor.
6. Disclose any ToS-relevant automation and any manual-only installation in both the entry and the pull request description.
7. Use a short title such as `Add <Name>`, `Update status: <Name>`, or `Add warning: <Name>`.
8. Keep the wording neutral and factual.
9. Always update [llms.txt](llms.txt) in the same change whenever the list or the submission policy changes, so agents and other tools reading it do not get stale entries or rules.

## Commit messages

This is a suggestion, not a strict rule. A clear message in any format is fine, and a pull request will not be rejected just for not following it exactly.

If you want a format to copy, this repository generally uses [Conventional Commits](https://www.conventionalcommits.org/):

```text
type(scope): short summary
```

Common types and scopes here:

| Example | Use for |
| ------- | ------- |
| `docs(list): add ThystTV Android client` | Adding, removing, or updating entries in the list |
| `docs(list): update status of SmartTwitchTV` | Status changes and audit fixes |
| `docs(policy): ban self-promo submissions, require adoption evidence` | Submission policy and contributing guide changes |
| `docs(discoverability): add llms.txt and README keywords` | `llms.txt`, README intro, and search or agent discoverability |
| `docs(discontinued): correct ReVanced entry` | `DISCONTINUED.md` changes |

Keep the summary short, lowercase, and in the imperative where it reads naturally, for example `add`, `update`, `remove`, or `correct`. Add a longer body only when the reason is not obvious from the diff.

## Removing entries

Open an issue with the [Update an entry](https://github.com/yungsamd17/Twitch3rdparties/issues/new/choose) form, or a pull request, and explain why the entry should go. Common reasons are that the project has been removed from all official sources and has no working build, or that it is confirmed to be malicious. Malware entries should normally stay with a ⛔ warning rather than being deleted.

## Language badges

- Use the badges already in [badges.md](badges.md).
- If a language is missing, add its badge to `badges.md` using the format described there, then use it in your entry.
- For closed-source software, use the Closed Source badge from `badges.md` instead of a language badge. Copy its snippet exactly; the badge image lives in `assets/closed-source.svg`.

## Opening an issue

Use the issue forms on the [New issue](https://github.com/yungsamd17/Twitch3rdparties/issues/new/choose) page. Each form asks for the information needed to act on it:

- **Add an entry:** for a project that is not in the list yet. Label: `add`.
- **Update an entry:** for a broken link, a wrong or outdated status, missing feature info, or a wrong language badge. Label: `update`.
- **Report a safety, ToS, or privacy concern:** for an entry that should get a ⛔ warning. Label: `warning`.
- **Blank issue:** for anything else. Use it only when none of the forms fit.

Always include the evidence you found, such as a link to a commit, release, store page, or report.

## Code of conduct

Be respectful in issues and pull requests. Focus on the software and the evidence, not on the people who maintain it.
