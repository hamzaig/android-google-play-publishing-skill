# Contributing

Thanks for helping make Google Play publishing less painful for everyone! 🙌

## Good contributions

- **New or changed Console screens.** Google renames fields and adds declarations often. Include the exact label text and, if you can, a link to Google's help page.
- **Policy updates**, such as new target API levels, Data safety taxonomy changes or new declarations.
- **Lessons from a real release** that would change what an agent should check for *other* apps. Add the general rule to `SKILL.md` and, optionally, an anonymized example to `references/worked-examples.md`.
- **Fixes** for wrong or outdated guidance.

## Guidelines

1. **Keep it general.** `SKILL.md` must work for any app and any stack. App-specific details belong only in anonymized examples.
2. **No private data.** Never include real credentials, customer data, private repo links, local file paths or unpublished business details.
3. **Cite Google.** When a rule comes from Google Play policy, link the official `support.google.com` or `developer.android.com` page.
4. **Use Console labels as written.** Write field names exactly as they appear in Play Console, in **bold**.
5. **Markdown only.** This repo intentionally ships no scripts or dependencies, so it stays safe to install.

## How to submit

1. Fork the repo and create a branch: `git checkout -b fix/data-safety-step-3`.
2. Make your change and test it: install your fork locally (see the README) and run the skill against a real or sample Android project.
3. Open a pull request that describes what changed and why, with links to evidence.

## Reporting issues

Open an issue with:
- the Console screen and field (a screenshot helps, but **redact app and account details**);
- what the skill suggested;
- what was correct, with a link to Google's guidance if possible.
