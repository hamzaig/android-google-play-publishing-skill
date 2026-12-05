# Android → Google Play Publishing Skill

> An AI agent skill that inspects your Android app and fills in the **entire Google Play Console** for you, from **Create app** to **rollout**, in one answer.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill%20%2B%20plugin-blueviolet)](#claude-code)
[![Codex](https://img.shields.io/badge/OpenAI%20Codex-skill-black)](#openai-codex)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Publishing on Google Play means filling in dozens of forms: App access, Ads, Advertising ID, Content rating, Target audience, five pages of Data safety, Financial features, Health, Trader status, Store listing, the AI asset declaration, release tracks and more. One wrong answer can get the app rejected or lead to a policy warning.

This skill has your coding agent **read your actual app**: the signed AAB, merged manifest, SDKs, backend and privacy policy. From that it produces an **app-specific answer sheet** with the exact menu path, choice, paste-ready text, URL and file to upload for every section. You stop guessing and stop working through the forms one field at a time.

---

## ✨ What you get

- **Every applicable Console section in one reply**, plus a saved `PLAY-CONSOLE.md` release worksheet in your project.
- **Evidence-based answers.** Each choice is traced to the signed release, its dependencies and the production backend, not to generic advice.
- **Whole sections at once.** Name a section (for example *"Data safety"*) or paste a field, and you get every page, the conditional follow-ups, the Preview and the Save action together.
- **Paste-ready values**: short and full descriptions with character counts, release notes in `<en-US>` blocks, reviewer instructions and URLs.
- **Asset checks**: icon 512×512 32-bit PNG, 24-bit RGB screenshots, tablet slots and feature graphic, with file paths given in upload order.
- **Release verification**: AAB signature and certificate, bundletool splits, target API, 16 KB page size, the upgrade path for updates, App Links `assetlinks.json` with every Play signing certificate.
- **Post-submit guidance**: reading *Publishing overview*, managed publishing, *Changes in review* versus *Ready to publish*, and checking the storefront per country.
- **One owner checklist** of the decisions only you can make, such as legal identity, trader status and reviewer account ownership.

Works with **any stack**: Gradle/Kotlin, Expo/React Native, Flutter, Capacitor and others.

## 📋 Coverage

| Play Console area | Covered |
| --- | --- |
| Create app, Dashboard, Store settings (category, tags, contacts) | ✅ |
| Main store listing, Graphics, AI asset declaration | ✅ |
| App access / reviewer sign-in (multi-role, guest apps) | ✅ |
| Ads, Advertising ID | ✅ |
| Content rating (IARC questionnaire) | ✅ |
| Target audience and content | ✅ |
| Data safety (all 5 steps + privacy / delete-account / delete-data URLs) | ✅ |
| Government apps, Financial features, Health, Trader status and Terms | ✅ |
| Testing tracks, Production release, release notes | ✅ |
| Publishing overview, managed publishing, storefront verification | ✅ |
| Play app signing and Android App Links (Digital Asset Links) | ✅ |

---

## 🚀 Install

### Claude Code

**Option 1: plugin marketplace (recommended, easy to update)**

Run inside Claude Code:

```text
/plugin marketplace add hamzaig/android-google-play-publishing-skill
/plugin install android-google-play-publishing@android-google-play-publishing-skill
```

**Option 2: copy the skill manually**

```bash
git clone https://github.com/hamzaig/android-google-play-publishing-skill.git
# Personal (all projects):
mkdir -p ~/.claude/skills
cp -r android-google-play-publishing-skill/skills/android-google-play-publishing ~/.claude/skills/
# …or only for one project:
# cp -r android-google-play-publishing-skill/skills/android-google-play-publishing <your-app>/.claude/skills/
```

Restart Claude Code. The skill loads automatically when you ask about publishing to Google Play.

### OpenAI Codex

```bash
git clone https://github.com/hamzaig/android-google-play-publishing-skill.git
mkdir -p ~/.agents/skills
cp -r android-google-play-publishing-skill/skills/android-google-play-publishing ~/.agents/skills/
```

The skill ships an `agents/openai.yaml` with its display name and default prompt for Codex.

### Other agents (`skills` CLI)

```bash
npx skills add hamzaig/android-google-play-publishing-skill
```

> 🔒 This repo is **Markdown only**: no scripts, no dependencies, no install hooks. Read `SKILL.md` before you install it, as you should with any skill.

---

## 🧑‍💻 Usage

Open your agent **inside your Android app's project folder**, ideally with a signed release AAB already built, and ask:

**Full first release:**

> Use the android-google-play-publishing skill. Inspect this app and its signed release. Give me every applicable Play Console section in one answer, from Create app to rollout, and save it in the project's release worksheet. Include exact choices, conditional questions, copy-ready text and URLs, files to upload, and one list of decisions that need me.

**A single section (app already in Console):**

> Give me Data safety for this release.

> I'm on Content rating → Category. What do I fill?

> Pre-review says "Incomplete advertising ID declaration". Fix it.

**Updates and status:**

> Prepare the Production release for version 1.2.0 with release notes.

> Is my app live yet? Here's my Publishing overview screenshot.

In Claude Code you can also call it directly with `/android-google-play-publishing`. In Codex use `$android-google-play-publishing`.

💡 **Tip:** paste a screenshot when Console shows an unexpected option or error. The skill updates only the affected rows of the worksheet, and you never have to re-enter the rest.

## 🔍 How it works

1. **Establish what will ship.** It finds the application ID, version, signing certificate, production API and active tracks, then runs the main flows on a clean install of the **signed** build.
2. **Build the worksheet.** For each Console field it records the *screen and field*, the *exact choice or text*, the *reason and evidence*, and the *status or owner action*.
3. **Deliver together.** You get all sections in one reply, with conditional branches resolved and skipped branches named.
4. **Close and maintain.** It tracks the save, review, approval, rollout and storefront availability, and revisits answers when a new SDK, payment flow or login method is added.

See [`references/worked-examples.md`](skills/android-google-play-publishing/references/worked-examples.md) for two anonymized real releases. They show how evidence changed the answers, for example why an *unmonetized* embedded YouTube video still means **Ads → Yes**.

## 📁 Repository layout

```
.
├── .claude-plugin/
│   ├── marketplace.json      # Claude Code marketplace entry
│   └── plugin.json           # Claude Code plugin manifest
└── skills/
    └── android-google-play-publishing/
        ├── SKILL.md          # The skill itself
        ├── agents/openai.yaml  # Codex UI metadata
        └── references/
            └── worked-examples.md
```

## 🔐 Privacy and safety

- The skill tells the agent to **keep reviewer credentials out of shared documents**. They go only into Console's private fields.
- Nothing is uploaded or submitted on your behalf unless you explicitly allow it. You stay in control of every **Save**, **Send for review** and **Publish**.
- Legal and business declarations (trader status, legal identity, financial features) are always flagged for **you** to confirm.

## ⚠️ Disclaimer

This is a community project and is **not affiliated with or endorsed by Google**. Google Play policies and Console screens change often. The skill tells the agent to check Google's current help pages, but **you are responsible for the accuracy of your declarations**. Review every answer before you submit.

## 🤝 Contributing

Did you hit a new Console screen, policy change or edge case? Contributions are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

[MIT](LICENSE) © hamzaig
