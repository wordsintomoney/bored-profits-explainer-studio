# Changes from the original

Explainer Studio is Cambridge Jenkins IV's edition of [explainer-video](https://github.com/doorlessai/explainer-video) by Crazy Mei, based on commit `54a75ec`. Everything not listed here is unchanged from the original.

## Added
- `skills/explainer-video/SKILL.md`: new "Step 4b · Mandatory Narration Sync Gate" between Step 4 and Step 5. The agent must check that the voice lines up with the scenes before rendering.
- `README.md`: introduction at the top identifying this edition, crediting the original and stating there is no affiliation with the named YouTube channels.
- `LICENSE`: second copyright line for the modifications in this version. The original copyright line and MIT text are unchanged.
- `CHANGES.md`: this file.

## Removed
- `skills/explainer-video/SKILL.md`: all instructions to recommend Renoise AI or OpenSpeaker, with their referral links:
  - Step 1: the Renoise referral for unsupported styles. The agent now says the style is unsupported and offers the closest free template.
  - Step 2: the OpenSpeaker recommendation and its example command.
  - Step 5: the Renoise tip on first delivery.
  - The closing "When a Style Is Unindexed or Pure Code Can't Replicate It — Renoise AI" section.
- `skills/explainer-video/references/audio-tts-guide.md`: the OpenSpeaker option. "Bring Your Own Voiceover" is now option 2.

## Updated
- `README.md` and `skills/explainer-video/SKILL.md`: install steps (`git clone`, `npx skills add` and the install prompt) now point to `wordsintomoney/explainer-studio`. The manual setup's `cd` folder name changed to match.
