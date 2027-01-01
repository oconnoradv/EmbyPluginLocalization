# Plan: shared localization for the Emby plugins

Status: planning only (2027-01-01). No shared kit has been implemented.

## Goal

A new oconnoradv Emby plugin should get localized settings pages by importing a versioned starter kit, not by writing its own locale handling, catalog loader, or fallback notices. Start with EmbyTuneIn, EpisodeCompass, and EmbyImmich; document the same setup for future plugins.

## Starting point

| Plugin | What to reuse or preserve |
|---|---|
| EmbyTuneIn | Use [RC6.3](https://github.com/oconnoradv/EmbyTuneIn/tree/v1.2.10-music-refresh-resilience-rc.6.3) (`3389c609e46babdca90826b726890ef3db3ed61c`) as the extraction baseline. It has `Configuration/localization.js`, embedded JSON catalogs, localization service/store code, and C# and Node tests. Preserve the dashboard locale and the saved `LibraryLanguage` setting. |
| EpisodeCompass | Compare its self-contained dashboard localization with TuneIn before fixing the shared API. Preserve the English, German, and Japanese dashboard scope, draft labelling for unreviewed Japanese text, and the independent badge language and artwork rendering. |
| EmbyImmich | Use the English-only settings page to prove a plugin can adopt the kit without an existing localization layer. Start with English and German. |

## Design

- **Copy source at a pinned version.** Ship the shared code, notices, and plugin catalogs as part of each plugin's existing single-DLL build. No shared runtime DLL, shared NuGet package, or submodule. Keep TuneIn's upstream contribution self-contained.
- **Keep dashboard and generated-content languages separate.** Read the administrator's Emby display locale in the dashboard through the existing `globalize.getCurrentLocale()` integration. Server-generated names and artwork have no dashboard user context: keep the saved `LibraryLanguage` and `BadgeLanguage` plugin-owned and preserve their existing default and confirmation behavior. Opening a dashboard in a different language must not change a saved server setting.
- **Share machinery, not feature copy.** The kit owns locale matching, catalog loading and validation, placeholders, plurals, safe text and accessibility-attribute rendering, and missing, partial, and draft translation notices. Plugins own their feature strings, supported languages, and settings. Embed JSON catalogs; where a dashboard fetches them through a catalog endpoint, keep it read-only and administrator-only, and give each plugin distinct routes and resource names.
- **Make fallback predictable.** Prefer the requested locale, then a compatible parent or configured alias, then English. Do not silently substitute Simplified Chinese for Traditional Chinese or the reverse. Fall back to English per missing key and show the appropriate notice. Start with the shared notices needed by the first three plugins; expand notice coverage independently of any plugin's translation coverage.
- **Keep v1 small.** Leave TuneIn's catalog downloads and installed overrides, and EpisodeCompass's badge vocabulary and artwork tooling, in their respective plugins. Preserve existing behavior during migration; reconsider sharing these features only if another plugin needs them.

## Implementation and rollout

1. **Extract the core and pin the contract.** Start from the TuneIn tag, compare the EpisodeCompass implementation, and bring over behavior tests. Define the JSON schema and shared fallback fixtures so the JavaScript and C# paths agree on locale resolution. Keep copied C# compatible with the plugins' `netstandard2.0` target; exercise it on .NET 8 and .NET 10.
2. **Build the starter and sync tools.** Add a PowerShell init mode that takes the plugin namespace and page identifier, wires up embedded resources, and seeds an English catalog and example settings page. Make initialization safe to rerun without overwriting plugin-owned files. The update mode copies only managed files from an explicit revision, applies plugin-specific namespace, resource, and page names, marks generated files, and records the full commit in `Localization/SHARED-VERSION`. Add a non-writing CI drift check and `docs/ADOPTING.md` with a walkthrough for adding a label and a locale.
3. **Migrate in order.** [TuneIn #43](https://github.com/oconnoradv/EmbyTuneIn/issues/43) first as a no-visible-change migration; handle upstream integration separately. Then [EpisodeCompass #3](https://github.com/oconnoradv/EmbyEpisodeCompass/issues/3), leaving badge output unchanged. Finally [EmbyImmich #11](https://github.com/oconnoradv/EmbyImmich/issues/11), moving English and German settings text into catalogs, including dynamic status and errors. Leave album names and external data untouched.
4. **Set translation and release rules.** Require a complete English catalog. Fail CI on invalid catalogs, unknown keys, and incompatible placeholders; report coverage gaps for other languages and show English for missing strings. Label AI-drafted translations until reviewed and document where to report corrections. Tag the shared kit without publishing binaries. Make shared fixes here first, then update each plugin through its own pinned sync PR.

## Release criteria

- A minimal new plugin can initialize from a pinned tag, add a translated label and a pluralized message, and ship one DLL without writing locale-handling code.
- The sync can be repeated without changing plugin-owned files. The drift check catches changes to generated files without writing to the checkout.
- Shared Node and .NET 8/10 tests cover regional and script-aware fallback, invalid catalogs, placeholder and plural handling, and safe rendering. Migrated plugin suites pass and existing English behavior is preserved.
- In the Emby web dashboard on Windows and Linux, verify English, German, Japanese where offered, an unsupported locale with English fallback, and a right-to-left notice. Verify that two administrators can use different display languages without changing saved library or badge preferences.
- Install two plugins using different versions of the kit on one Emby server. Both settings pages and catalog routes work without naming conflicts or extra localization DLLs.
