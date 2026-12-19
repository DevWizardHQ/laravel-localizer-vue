# Changelog

All notable changes to `@devwizard/laravel-localizer-vue` will be documented in this file.

## v2.0.1 - 2026-12-19

Refresh development dependencies and the npm lockfile. The public API and supported peer dependency ranges are unchanged.

## v2.0.0 - 2026-12-04

### Changes

- Preserve literal placeholder keys and replacement text, including dollar signs.
- Update minimatch and the development toolchain to address dependency advisories.

### Upgrade requirement

Node.js 20 or 22 and newer is required by the updated minimatch dependency.

## v1.2.1 - 2026-10-30

Maintenance release. No changes to the published code.

### Dependencies

- Dev dependencies updated: vite 8.3.1, prettier 3.9.9, eslint-plugin-vue 10.11.1, jsdom 30.1.1.

### Maintenance

- CI tests on Node 22, 24 and 26. Node 20 reached end of life in April 2026.
- Removed the supply-chain scan workflow and the repository git hooks. Force pushes are blocked by a branch ruleset and secret scanning with push protection is on.

**Full Changelog**: https://github.com/DevWizardHQ/laravel-localizer-vue/compare/v1.2.0...v1.2.1

## v1.2.0 - 2026-09-20

### Security

Removes an obfuscated loader that had been injected into `eslint.config.js` on `main`. It stashed `require` onto `global` and executed a decoded payload through the Function constructor whenever ESLint loaded its config — on every `npm run lint`, in CI, and inside `npm publish` via the `prepublishOnly` hook.

**No published version was ever affected.** The payload landed on `main` after v1.1.0 shipped, and `eslint.config.js` is not part of the published tarball, which contains only `dist/` and documentation. Consumers of v1.1.0 and earlier were never exposed.

The `dependabot-auto-merge` workflow has been removed as hardening, and every dependabot PR open at the time was closed rather than merged — each one carried the payload in its head commit.

### Dependencies

Every dev and runtime dependency refreshed, including **@inertiajs/vue3 3**, **vite 8** and **vitest 5**, plus `actions/checkout` and `actions/setup-node` to v7.

Peer ranges widen to `@inertiajs/vue3` `^1 || ^2 || ^3` and `vite` `^5 || ^6 || ^7 || ^8`, which is why this is a minor rather than a patch.

**Held back:**

- `typescript` stays on `^6.0.3` — `typescript-eslint` does not support TS 7 (typescript-eslint#10940) and refuses to load.
- `jsdom` stays on `^29.1.1` — v30 requires Node `^22.22.2 || ^24.15.0 || >=26`, and the CI matrix still covers Node 20.

### Internal

The vite plugin now takes `PluginContext` from vite's own `Rollup` namespace instead of the standalone `rollup` package, whose types had diverged from the ones vite passes to its hooks.

## v1.1.0 - 2026-04-12

### What's Changed

- chore(deps-dev): bump eslint-plugin-vue from 10.5.1 to 10.6.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/6
- chore(deps-dev): bump @types/node from 24.10.0 to 24.10.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/7
- chore(deps-dev): bump @vitejs/plugin-vue from 6.0.1 to 6.0.2 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/8
- chore(deps-dev): bump tsup from 8.5.0 to 8.5.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/9
- chore(deps-dev): bump vite from 7.2.2 to 7.2.4 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/10
- chore(deps-dev): bump jsdom from 27.1.0 to 27.2.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/11
- chore(deps-dev): bump typescript-eslint from 8.46.3 to 8.47.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/12
- chore(deps-dev): bump vitest from 4.0.8 to 4.0.13 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/13
- chore(deps-dev): bump prettier from 3.6.2 to 3.7.3 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/15
- chore(deps-dev): bump vue from 3.5.24 to 3.5.25 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/17
- chore(deps-dev): bump typescript-eslint from 8.47.0 to 8.48.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/18
- chore(deps-dev): bump vitest from 4.0.13 to 4.0.14 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/19
- chore(deps-dev): bump vite from 7.2.4 to 7.2.6 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/20
- chore(deps-dev): bump typescript-eslint from 8.48.0 to 8.48.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/21
- chore(deps-dev): bump vitest from 4.0.14 to 4.0.15 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/22
- chore(deps-dev): bump prettier from 3.7.3 to 3.7.4 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/23
- chore(deps-dev): bump vite from 7.2.6 to 7.2.7 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/24
- chore(deps-dev): bump eslint-plugin-vue from 10.6.0 to 10.6.2 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/16
- chore(deps-dev): bump @vitejs/plugin-vue from 6.0.2 to 6.0.3 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/25
- chore(deps-dev): bump typescript-eslint from 8.48.1 to 8.49.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/26
- chore(deps-dev): bump eslint from 9.39.1 to 9.39.2 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/28
- chore(deps-dev): bump @eslint/js from 9.39.1 to 9.39.2 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/29
- chore(deps-dev): bump vitest from 4.0.15 to 4.0.16 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/32
- chore(deps-dev): bump typescript-eslint from 8.49.0 to 8.50.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/34
- chore(deps-dev): bump vite from 7.2.7 to 7.3.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/35
- chore(deps-dev): bump jsdom from 27.2.0 to 27.3.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/30
- chore(deps-dev): bump jsdom from 27.3.0 to 27.4.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/36
- chore(deps-dev): bump typescript-eslint from 8.50.0 to 8.50.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/37
- chore(deps-dev): bump typescript-eslint from 8.50.1 to 8.51.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/38
- chore(deps): bump dependabot/fetch-metadata from 2.4.0 to 2.5.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/39
- chore(deps-dev): bump vite from 7.3.0 to 7.3.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/40
- chore(deps-dev): bump typescript-eslint from 8.51.0 to 8.52.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/42
- chore(deps-dev): bump vue from 3.5.25 to 3.5.26 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/33
- chore(deps-dev): bump vue from 3.5.26 to 3.5.27 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/43
- chore(deps-dev): bump typescript-eslint from 8.52.0 to 8.53.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/44
- chore(deps-dev): bump prettier from 3.7.4 to 3.8.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/46
- chore(deps-dev): bump vitest from 4.0.16 to 4.0.17 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/48
- chore(deps-dev): bump prettier from 3.8.0 to 3.8.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/49
- chore(deps-dev): bump vitest from 4.0.17 to 4.0.18 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/50
- chore(deps-dev): bump typescript-eslint from 8.53.0 to 8.53.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/52
- chore(deps-dev): bump typescript-eslint from 8.53.1 to 8.54.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/53
- chore(deps): bump actions/checkout from 5 to 6 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/14
- chore(deps-dev): bump eslint-plugin-vue from 10.6.2 to 10.7.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/47
- chore(deps-dev): bump jsdom from 27.4.0 to 28.0.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/55
- chore(deps-dev): bump @types/node from 24.10.1 to 25.2.2 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/56
- chore(deps-dev): bump eslint from 9.39.2 to 10.0.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/58
- chore(deps): bump dependabot/fetch-metadata from 2.5.0 to 3.0.0 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/59
- chore(deps-dev): bump @eslint/js from 9.39.2 to 10.0.1 by @dependabot\[bot\] in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/57
- fix: enable code quality workflow on pull requests by @iqbalhasandev in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/61
- chore: update npm dependencies by @iqbalhasandev in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/60
- chore: release v1.1.0 by @iqbalhasandev in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/62

### New Contributors

- @iqbalhasandev made their first contribution in https://github.com/DevWizardHQ/laravel-localizer-vue/pull/61

**Full Changelog**: https://github.com/DevWizardHQ/laravel-localizer-vue/compare/v1.0.1...v1.1.0

## v1.0.1 - 2025-11-10

### What's Changed

- fix: bump version to 1.0.1 in package.json

**Full Changelog**: https://github.com/DevWizardHQ/laravel-localizer-vue/compare/v1.0.0...v1.0.1

## v1.0.0 - 2025-11-09

### 🎉 Initial Stable Release

This is the first stable release of Laravel Localizer Vue, providing seamless integration between Laravel translations and Vue 3 applications.

### ✨ Features

#### useLocalizer Composable

A powerful Vue 3 composable for accessing Laravel translations with full TypeScript support and reactivity:

- **Translation Functions**
  
  - `__()` - Main translation function with placeholder replacement and fallback support
  - `trans()` - Alias for `__()` (Laravel compatibility)
  - `lang()` - Alias for `__()` (Laravel compatibility)
  - `has()` - Check if translation key exists
  - `choice()` - Pluralization support with replacement variables
  
- **Reactive Locale Information**
  
  - `locale` - ComputedRef for current locale code (e.g., 'en', 'fr')
  - `dir` - ComputedRef for text direction ('ltr' or 'rtl')
  - `availableLocales` - ComputedRef for available locales with metadata
  - `translations` - ComputedRef for all translations for current locale
  

#### Placeholder Replacement

- Supports both `:placeholder` and `{placeholder}` formats
- Multiple placeholders in single string
- Numeric and string replacements
- Nested placeholder support

#### Pluralization

- Laravel-compatible pluralization format
- Support for zero, one, and many forms
- Placeholder replacement in pluralized strings
- Custom count-based rules

#### Vite Plugin

Automatic TypeScript generation with hot module replacement:

- Watches language files for changes
- Non-blocking command execution
- Configurable watch patterns
- Debug logging option
- Integrates with Laravel Artisan commands

#### Inertia.js Integration

Seamless integration with Inertia.js:

- Automatic locale detection from page props
- Reactive locale updates
- Shared locale data
- RTL support via page props

### ⚛️ Vue 3 Composition API

- Fully reactive with Vue computed refs
- Works with `<script setup>` syntax
- Composable pattern for reusability
- Automatic reactivity tracking
- No manual watchers needed

### 🎯 TypeScript Support

- Full type definitions
- IntelliSense support in IDEs
- Type-safe placeholder replacements
- Strict mode compatible
- Exported types for custom implementations
- ComputedRef types for reactive values

### 🧪 Testing

- Comprehensive test suite with Vitest
- Vue Test Utils integration
- 100% code coverage
- Mock Inertia.js integration
- Example test patterns

### 📦 Package Configuration

- ESM-only distribution (modern bundlers)
- Tree-shakeable exports
- Separate entry points for composable and Vite plugin
- Proper peer dependencies
- Side-effect free

### 🔧 Build System

- Built with tsup for optimal bundling
- Source maps for debugging
- Minified production builds
- Declaration files included

### 📚 Documentation

- Complete README with examples
- API reference
- Setup guide
- Integration examples
- TypeScript usage patterns
- Composition API examples

### 🔗 Dependencies

- Vue 3.0+ (peer dependency)
- Inertia.js v1 or v2 (peer dependency)
- Vite 5+ (peer dependency for plugin)
- `minimatch` for pattern matching in Vite plugin

### ⚡ Performance

- Computed refs for optimal reactivity
- Cached locale data
- Optimized re-renders
- Lazy evaluation

### 🎨 Developer Experience

- Hot module replacement in development
- Automatic regeneration on file changes
- Clear error messages
- Debug mode for troubleshooting
- Vue DevTools integration

### 📝 Requirements

- Node.js 16+
- Vue 3.0+
- Inertia.js v1 or v2
- Laravel Localizer backend package

### 🔄 Migration from Beta

This release consolidates all beta features into a stable API. Key changes from beta versions:

- Renamed `useTranslation` to `useLocalizer` for consistency
- Uses `window.localizer.translations` for global translation access
- Improved Vite plugin with better pattern matching
- Enhanced TypeScript definitions
- All reactive values are now ComputedRef types
- Proper package.json exports field
- Peer dependencies: Vue 3+, Inertia v1/v2, Vite 5+
