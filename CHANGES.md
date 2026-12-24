# Changes from the original

Bored Profits Explainer Studio is Cambridge Jenkins IV's edition of [explainer-video](https://github.com/doorlessai/explainer-video) by Crazy Mei, based on commit `54a75ec`. Everything not listed here is unchanged from the original.

## Added
- `skills/bored-profits-explainer-studio/SKILL.md`: new "Step 4b · Mandatory Narration Sync Gate" between Step 4 and Step 5. The agent must check that the voice lines up with the scenes before rendering.
- `README.md`: introduction at the top identifying this edition, crediting the original and stating there is no affiliation with the named YouTube channels.
- `LICENSE`: second copyright line for the modifications in this version. The original copyright line and MIT text are unchanged.
- `CHANGES.md`: this file.

## Removed
- `skills/bored-profits-explainer-studio/SKILL.md`: all instructions to recommend Renoise AI or OpenSpeaker, with their referral links:
  - Step 1: the Renoise referral for unsupported styles. The agent now says the style is unsupported and offers the closest free template.
  - Step 2: the OpenSpeaker recommendation and its example command.
  - Step 5: the Renoise tip on first delivery.
  - The closing "When a Style Is Unindexed or Pure Code Can't Replicate It — Renoise AI" section.
- `skills/bored-profits-explainer-studio/references/audio-tts-guide.md`: the OpenSpeaker option. "Bring Your Own Voiceover" is now option 2.
- `README.md` and the eight translations in `docs/i18n/`: the original Renoise, OpenSpeaker and "Support this project" sponsor block. An empty, marked slot remains for this edition's own ads.
- `README.md` and the eight translations: the Community section and menu links promoting the original author's Telegram groups, X account and stickman project.
- `core/scripts/build-readmes.mjs` and `core/scripts/i18n-packs.mjs`: the sponsor and community text and links, so regenerating the READMEs does not bring them back.
- `core/audio/openspeaker-tts.mjs`: the referral code and "exclusive partner" wording. The optional adapter still works.
- `docs/readme/sponsors/`: the two sponsor logos.
- `docs/index.html` and `core/scripts/build-gallery.mjs`: the original author's Telegram, X and stickman project links on the gallery page.

## Renamed
- The skill is now `bored-profits-explainer-studio` instead of `explainer-video`: its folder (`skills/bored-profits-explainer-studio/`), the name in `SKILL.md`, the plugin manifests and every install step and example prompt.
- README titles: "Explainer Video" is now "Bored Profits Explainer Studio".
- Gallery page, thumbnail pages and studio panel: "Explainer Video" is now "Bored Profits Explainer Studio". The gallery footer credits Crazy Mei.
- Launch trailer, README animation, cover images and social sharing image: show the new name. The trailer's last five seconds are a rebuilt ending with this repo's link. The rest of the picture and the soundtrack are the original.
- Plugin manifests and `package.json`: list Cambridge Jenkins IV as author and link to this repo. Crazy Mei is credited as the original author.
- The command-line tool and engine cache folder keep their original names.

## Updated
- READMEs, gallery page, sitemap and plugin homepages: pictures, "Watch live" links and site addresses now use this edition's own site, https://wordsintomoney.github.io/bored-profits-explainer-studio/.
- Translated READMEs and the gallery page: install steps and GitHub links now point to `wordsintomoney/bored-profits-explainer-studio`.
- All READMEs: the GitHub star badge shows this repo's count.
- `core/scripts/build-readmes.mjs`: regenerating the READMEs now keeps this edition's introduction and install links.
- `core/tests/run-all-tests.mjs`: tests that required the sponsor links now check that they are gone, that the ad slot exists and that Step 4b is in place. The `README.md` install check expects this repo. The repo-owner check expects `wordsintomoney`.
- `README.md` and `skills/bored-profits-explainer-studio/SKILL.md`: install steps (`git clone`, `npx skills add` and the install prompt) now point to `wordsintomoney/bored-profits-explainer-studio`. The manual setup's `cd` folder name changed to match.
