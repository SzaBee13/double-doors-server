# AGENTS.md — AI Agent Guide for DoubleDoors

This file tells AI coding agents how to work effectively in this repository.

## Repository at a glance

| Item | Value |
| --- | --- |
| Language | Java 25+ |
| Framework | Bukkit/Spigot 1.21.x, 26.1.x, 26.2.x, 26.3.x, 26.4.x |
| Build | Gradle (`./gradlew build`) |
| Output | `loaders/bukkit/build/libs/doubledoors-bukkit-<version>.jar`, `loaders/velocity/build/libs/doubledoors-velocity-<version>.jar` (shaded) |

## Source Control (Git)

- Every change should be committed with a clear, descriptive commit message.
- Use branches for feature development and pull requests for code review.

## Key source files

| File | Purpose |
| --- | --- |
| [`DoubleDoors.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/DoubleDoors.java) | Plugin lifecycle, command handling, tab completion |
| [`PluginConfig.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/config/PluginConfig.java) | Reads/writes `config.yml` (server-wide settings) |
| [`PlayerPreferences.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/config/PlayerPreferences.java) | Reads/writes `players.yml` (per-player settings, persistent) |
| [`DoorInteractListener.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/listeners/DoorInteractListener.java) | Player right-click linking logic |
| [`RedstoneListener.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/listeners/RedstoneListener.java) | Redstone power changes + villager AI door events |
| [`DoorUtil.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/util/DoorUtil.java) | Block-search utilities (mirrored partner, BFS connected set) |
| [`ProtectionCompat.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/util/ProtectionCompat.java) | Reflective GriefPrevention integration |
| [`TranslationManager.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/i18n/TranslationManager.java) | Locale-aware translation lookups (player vs. console) |
| [`TranslationCatalog.java`](loaders/bukkit/src/main/java-common/me/szabee/doubledoors/bukkit/i18n/TranslationCatalog.java) | Language file loading, available-languages list |

## Coding conventions

- Java 25+ features are expected (records, switch expressions, pattern-matching `instanceof`).
- All public methods require Javadoc.
- `final` on classes/fields unless mutability is necessary.
- No wildcard imports.
- Use **2 spaces** for indentation throughout the repository.
- Block data must only be read **after** a scheduled delay — never inline in an event handler (see delay constants in `RedstoneListener`).

## Versioning

### Version bumping checklist

When releasing a new version:

1. Update `version` in `gradle.properties`.
2. Update `version:` in `loaders/bukkit/src/main/resources/plugin.yml`.
3. Create `assets/releases/v<major>/<minor>/<patch>/RELEASE-NOTE.md` using `assets/releases/RELEASE-NOTE-EXAMPLE.md` as a template. DO NOT add a release date to the top of the file.
4. If `javaRelease` changed, call out the new required Java runtime in release notes/upgrade guide and notify operators before deployment.

### Release notes

You should update `assets/releases/v<major>/<minor>/<patch>/RELEASE-NOTE.md` with any changes from `assets/releases/FOR-LATER.md` before releasing.
If the release date is in the past, instead of updating the file with the release notes, put the changes in `assets/releases/FOR-LATER.md` and update the file with the release notes when the release date is updated.

What you should add to the release notes:

- Fixed hook for xy plugin
- Enhanced performance
- Added new feature

What you should add to the developer notes (in release notes dropdown): 

- Refactoring
- Internal code changes
- Updates to testing infrastructure
- Updated 3rd party configuration (eg. editor, build tools)
- Updates to dependencies

## Dangerous areas

- `ProtectionCompat` uses unchecked reflection — changes here need careful null/exception handling.
- `PlayerPreferences.save()` writes to disk; only call it via `saveAsync()` from the main thread.
- The Geyser/Floodgate duplicate-interaction debounce in `DoorInteractListener` uses nanosecond timestamps — do not remove it without understanding Bedrock client double-fire behavior.

## Localization

- Only `en_US` is updated by default; other locales inherit from it until explicitly localized, but add the keys in the other language files and leave it empty.
- When adding/modifying message keys, update `core/src/main/resources/lang/defaults.json` and `core/src/main/resources/lang/en_US.json` first.  
- If localization for other languages is requested, propagate changes to all regional variants (en_GB, fr_FR, de_DE, etc.) to maintain consistency.
- See `website/docs/contributing/Translating.mdx` and skill translation for details on contributing translations via Crowdin.

## Documentation

Updates to the documentation should be made in `website/docs/` not in the versioned docs, because those are for the past versions only.
