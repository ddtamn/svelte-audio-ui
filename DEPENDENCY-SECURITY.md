# Dependency advisory triage

Last reviewed: 2026-12-23. This is a snapshot of the npm advisory database for
the lockfile in this branch, not a claim that each finding is exploitable by
this application. `npm audit` metadata counts affected package entries, not
unique CVEs or advisories.

## Result

On the branch based on PR #86 commit `95664ec`, the installed lockfile reported
104 affected package entries: 12 critical, 24 high, 66 moderate, and 2 low.
After the compatible updates in this branch, the current checks report 28
entries: 0 critical, 6 high, 15 moderate, and 7 low. `npm audit --omit=dev`
changed from 41 entries (5 critical, 11 high, 23 moderate, 2 low) to 5
(0 critical, 1 high, 0 moderate, 4 low). npm's advisory database is live, so
counts can change between runs; this snapshot reflects the final clean install.

The updates stayed within the existing major-version lines: SvelteKit 2.70.4,
Vite 7.3.8, Svelte 5.55.7, Zod 4.6.7, PostHog JS 1.467.9, Tailwind 4.3.5,
Changesets CLI 2.31.1, ESLint 9.39.5, adapter-vercel 6.3.5, and tar 7.5.24.
The Svelte Vite plugin is explicitly kept on 6.2.4 because plugin 7 requires
Vite 8, while this project remains on Vite 7. No `npm audit fix --force` or
major framework upgrade was used.

## Remaining higher-severity findings

- **SvelteKit 2.70.4 (high, production dependency):** npm still flags four
  advisories, including two whose affected range is `<3.0.0` and two covering
  versions through 3.1.0. Clearing them requires the SvelteKit 3 line. That is
  a framework major upgrade and needs a separate compatibility review and
  release plan. See [GHSA-pfhg-q3qv-9q6r](https://github.com/advisories/GHSA-pfhg-q3qv-9q6r),
  [GHSA-27mw-82g8-phjj](https://github.com/advisories/GHSA-27mw-82g8-phjj),
  [GHSA-3r8g-jcqq-3p5j](https://github.com/advisories/GHSA-3r8g-jcqq-3p5j), and
  [GHSA-6cf5-gc4q-fm3x](https://github.com/advisories/GHSA-6cf5-gc4q-fm3x).
- **sharp 0.34.5 / Velite 0.3.1 (high, build-time):** the installed Velite
  dependency range is `sharp ^0.34.5`; the current advisories require sharp
  0.35.5 or newer. The override would leave Velite's declared dependency range,
  so this branch does not force it. See
  [GHSA-f88m-g3jw-g9cj](https://github.com/advisories/GHSA-f88m-g3jw-g9cj),
  [GHSA-rgj7-g3m4-5g8c](https://github.com/advisories/GHSA-rgj7-g3m4-5g8c), and
  [GHSA-wq5f-xc86-pv6w](https://github.com/advisories/GHSA-wq5f-xc86-pv6w).
- **tar 7.5.24 (high, build-time):** npm currently lists multiple 7.x advisory
  matches. It is pulled through
  `@mapbox/node-pre-gyp` → `@vercel/nft` → `@sveltejs/adapter-vercel`; overriding
  that chain across a major is deferred.
- **Moderate/low entries:** npm still reports 22 package entries.
  They include SvelteKit's `cookie` range, `glob`/`minimatch` and eslint-related
  toolchain packages. Their affected ranges cross the versions currently
  allowed by the parent dependencies; revisit as those parents publish
  compatible fixes.

These findings are advisory matches, not proof that attacker-controlled data
can reach the vulnerable code paths in production. The `--omit=dev` result
shows that no critical advisory remains in the production dependency tree;
the remaining production high finding is SvelteKit 2.x.
