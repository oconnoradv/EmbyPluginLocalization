# Plan: shared localization for the Emby plugins

Written 2027-01-01. Planning only; to be picked up later.

## Goal

One tested implementation of the localization code that EmbyTuneIn already has, reused by EmbyTuneIn, EmbyImmich and
EpisodeCompass for Emby, so each plugin does not maintain its own copy of locale matching, catalog handling and
fallback notices.

## Starting point

| Plugin | Localization today |
|---|---|
| EmbyTuneIn | Full implementation on `oconnoradv-recovery-and-discovery-improvements` (RC6.x): `Configuration/localization.js`, catalogs in `Localization/*.json`, `TuneInLocalizationService`/`Store`/`Download`, tests `LocalizationTests.cs`, `localization.test.cjs`. The control panel follows the administrator's Emby display language via `globalize.getCurrentLocale()`; server-generated library names use a saved `LibraryLanguage` setting. |
| EpisodeCompass | In progress: control panel in English, German and Japanese (Japanese AI-drafted and labelled until reviewed) following the administrator's Emby language, plus a saved server-wide **badge language** for artwork text. Its localization code is being kept in a self-contained folder to make extraction easy. |
| EmbyImmich | English only. |

## Design decisions

- **Source copies, not a runtime dependency.** Emby loads every plugin into the same server, and each plugin ships one
  DLL. A shared assembly at different versions could conflict, and upstream PRs (MediaBrowser/TuneIn) must be
  self-contained. A sync script copies a pinned version into each plugin and renames it.
- **Two kinds of language, kept separate:**
  - the **control panel** follows the administrator's own Emby display language, read in the browser;
  - **server-generated content** (TuneIn library names, EpisodeCompass badges) uses a saved server-wide setting, because
    Emby gives the server no user or language when it builds that content. It defaults to the administrator's
    language and is highlighted until confirmed.
- **Translations stay in each plugin.** Only the mechanism and the common notices are shared.
- **AI-drafted translations are labelled** until a native speaker reviews them; users can report corrections.

## What goes in this repository

```text
src/js/localization.js          locale matching and fallback, catalog validation, placeholders, plurals,
                                static-text rendering, "not available / incomplete" notices
src/cs/LocalizationCatalog.cs   parse and validate catalogs, fallback chain, embedded-resource lookup
src/cs/LocalizationService.cs   admin-only endpoint serving a catalog, optional installed overrides
notices/*.json                  "this language is not available; shown in English" and "translation is
                                incomplete" in every Emby display language (about 45)
tests/js, tests/cs              tests for both parts, run on .NET 8 (Emby's runtime) and .NET 10
tools/sync.ps1                  copy a pinned version into a plugin and apply its names
docs/ADOPTING.md                how a plugin adopts and updates it
```

Later candidate, only if a second plugin needs it: the offline generator that turns short words into vector outlines
for drawing text on images without server fonts (from EpisodeCompass).

## Sync model

- `tools/sync.ps1 -Plugin <path> -Namespace <ns> -PageName <name>` copies the files, replaces placeholder namespace,
  resource prefix and configuration-page names, and writes `Localization/SHARED-VERSION` with the source commit.
- Copied files start with a "generated from EmbyPluginLocalization <commit>; do not edit" header.
- Each plugin's CI checks that the copied files still match the recorded commit, so local edits are caught.
- Fixes are made here first, then synced to each plugin in its own PR.

## Steps

1. **Wait for EpisodeCompass** to finish its English/German/Japanese control panel and badge-language work, so there are two real
   implementations to compare.
2. **Extract** the common parts of TuneIn's `localization.js` and its C# catalog/service classes, and the common pieces
   of EpisodeCompass. Keep TuneIn's behaviour and tests as the reference.
3. **Build** the sync script, placeholder renaming, version stamp and the CI drift check. Add `ADOPTING.md`.
4. **Adopt in EmbyTuneIn** on a branch, replacing its own copy, with no visible change. Handle the upstream PR separately.
5. **Adopt in EpisodeCompass**, replacing its self-contained copy.
6. **Adopt in EmbyImmich**: English and German control panel first, using the same pattern. No server-generated text
   is planned for it.
7. **Release** each plugin normally; this repository has tags only, no binaries.

## Validation

- The shared tests pass on .NET 8 and .NET 10 and in Node.
- Each plugin's existing tests pass after syncing, and its control panel looks the same in English.
- Manual check in the Emby web app on Windows and Linux: German, Japanese, one language without a translation (English with the
  notice), and one right-to-left language for the notice text.
- Two plugins installed together on one server, each with its own copy, load without conflicts.

## Open questions

- Which EmbyTuneIn branch becomes the reference once RC6 lands on `main`.
- Whether the installed-override catalogs and downloads in TuneIn are shared or stay TuneIn-only.
- Whether EmbyImmich needs more than English and German.

## Tracking issues

- EmbyTuneIn: https://github.com/oconnoradv/EmbyTuneIn/issues/43
- EmbyImmich: https://github.com/oconnoradv/EmbyImmich/issues/11
- EpisodeCompass: https://github.com/oconnoradv/EmbyEpisodeCompass/issues/3
