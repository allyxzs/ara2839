# Contributing to ARA 2839 — Heritage Guide to Castles

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history & heritage agent. Contributions of visit-planning content, accessibility knowledge, translations and interface fixes are all welcome.

## Ground rules

- **Local-first stays local.** The agent must keep working fully in the browser from `index.html`, with no accounts, no tracking and no network calls for core features. Visit plans and notes belong on the user's device.
- **Honest heritage.** Distinguish original fabric, restoration and modern interpretation in every route and caption. Never present a romantic-era rebuild as medieval, and flag access limits honestly instead of promising step-free routes that are not.
- **i18n parity.** Any user-visible string or documentation change must land in English, Portuguese (pt-BR) and Spanish together. If you can only write one language, say so in the pull request and a maintainer will help with the other two.

## Development

1. Open `index.html` directly in a browser — there is no build step.
2. Run the test suite before and after your change:

   ```bash
   node tests/run.mjs
   ```

3. Keep changes small and focused: one route improvement, one translation pass, or one accessibility fix per pull request.
4. Update `CHANGELOG.md` under "Unreleased" and, for user-facing behaviour, the relevant section of `docs/guide.md` in all three languages.

## Content guidelines for castle visits

- Sequence routes by energy, light and crowd flow, not just by geography; name regroup points and resting places.
- Include safety boundaries: wall walks, loose masonry, nesting birds and bats, and photography or drone restrictions to verify.
- Write for real audiences — school groups, wheelchair users, photographers, rainy-day visitors — with honest alternatives when part of a castle is unreachable.
- Remind readers to verify opening hours and access with the site before travelling; never hard-code times as permanent facts.

## Pull requests

Describe what changed, which languages were updated, and how you tested it (`node tests/run.mjs` output). Screenshots help for UI changes. By contributing you agree that your work is licensed under the repository's MIT license.
