# @virastack/mask

## Unreleased

### Fixed

- **Pasted amounts with another locale's separators**: `1,234.56` pasted into a Turkish field gave `1.23`, and `1234,56` in an `en-US` field gave `123456`. Both now give `1234.56`. In the first number of the text, the last of two different separators is the decimal, and one that repeats is a thousands separator. `parse` and `parseMasked` read text the same way.

## 2.4.1

### Changed

- **npm README**: the hero logo is the new ViraStack lockup, in a light and a dark version. No code changes.

## 2.4.0

### Added

- **`getMaskPlaceholder(spec)`**: placeholder text from a mask, such as `(___) ___ __ __` for `{ preset: "phone", country: "TR" }`. It takes what `createMask` takes. Every character to type is `_`; separators, `{fixed}` parts (`TR__ ____ …`) and escaped characters stay as they are; optional `[...]` parts are left out. A mask that picks its pattern at runtime (`card`, `cvv`, `plate`, a function or an array) is read as it is for an empty field. Number, currency and date masks, `expiry` included, and an unknown preset return `undefined`; so does a mask with at most one required character, such as `fullName`. It is a pure function on the root and `/server` entries; the hook does not set a placeholder on its own.
- **Detailed IBAN error keys**: the `iban` preset now names the reason. `iban.country`: the value does not start with two A–Z letters. `iban.length`: not the length of its country (26 for TR, 22 for DE), or outside 15–34 for a country the IBAN registry does not list. `iban.checksum`: the mod-97 check fails. `{ preset: "iban", country: "TR" }` fixes the country and the length, so its only new key is `iban.checksum`.

### Changed

- **`iban.invalid` is now the fallback key**: a wrong checksum used to return `iban.invalid` and now returns `iban.checksum`. `iban.invalid` remains for a character an IBAN cannot have (a letter outside A–Z) and for a custom `validate` that returns `false`. If your messages map only has `iban.invalid`, add the three new keys or fall back to it for any other `iban.*` key. The keys always start with `iban.`: a preset of your own that spreads `presets.iban.options` used to return `<name>.invalid` for a wrong IBAN and now returns the `iban.*` key. `isValidIBAN` gives the same answers as before; a country the registry does not list still passes on length and mod-97.
- **Bundle size**: the root entry is 10.07 kB min+brotli (was 9.95 kB); its size limit is now 10.2 kB.

## 2.3.0

### Added

- **`@virastack/mask/testing` entry**: generators for tests and seed data. The root and `/server` entries don't export them, so they never reach production bundles. No React and no `"use client"`, so seed scripts and Server Components can import it. About 2 KB. A generated value can belong to a real person or account; use it only in tests and seed data.
- **`generateTCKN({ seed })`**: a TCKN that passes `isValidTCKN`. The check digits use the same rule as `isValidTCKN`; no list is kept.
- **`generateIBAN(country = "TR", { bank, seed })`**: an IBAN without spaces that passes `isValidIBAN`. A Turkish IBAN follows the national layout with a bank from `turkishBanks` (`bank: "0062"` picks Garanti), so `getTurkishBank` finds its bank. Other countries in the IBAN registry get a digits-only account part of the registry length: it passes the length and mod-97 checks, not national rules such as letters in a UK bank code. An unknown country, an unknown bank code or `bank` outside Turkey throws.
- **`seed` option**: an integer seed gives the same value on every run and platform (mulberry32, no dependency). Each generator keeps its own stream, so one seed gives unrelated digits for a TCKN and an IBAN.
- **`plate` preset and `isValidPlate()`**: Turkish registration plates, shown as `34 ABC 123` and stored as `34ABC123`. The rules come from article 34 of the [Araçların Satış, Devir ve Tescil Hizmetlerinin Yürütülmesi Hakkında Yönetmelik](https://www.mevzuat.gov.tr/anasayfa/MevzuatFihristDetayIframe?MevzuatTur=7&MevzuatNo=24356&MevzuatTertip=5): province code 01–81, then 1 letter and 4–5 digits, 2 letters and 3–4 digits, or 3 letters and 2–3 digits. Once a digit follows the letters, the mask asks for the right number of digits, so `34 AB 12` is `plate.incomplete` and `82 AB 123` is `plate.invalid`. Letters are the Latin A–Z; the regulation excludes none, so Q, W and X pass, and a Turkish keyboard's `ı` and `i` become `I`. Name and trade-name plates (article 37) and special plates (article 36) are not checked.

### Fixed

- **Bundles that only import `getTurkishBank`** no longer carry every preset: the presets are marked pure, so that import drops from 2.3 KB to under 1 KB.

## 2.2.0

### Added

- **`fullName` preset**: letters of any language and single spaces, starting with a letter, 70 characters at most. It sets `autoComplete: "name"`. On a card form use `{ preset: "fullName", autoComplete: "cc-name" }`. To allow `'` or `-`, spread `presets.fullName.options` into `definePreset` with your own `n` token.

### Fixed

- **Negative `max` on `signed` numbers**: typing `-10` with `max: -5` gave `-50`, because `-1` was clamped to `-5` as soon as it was typed. A negative `max` now applies on blur. On the server, `parseMasked` returns `number.max` for `-3` instead of changing it to `-5`. A `max` of zero or above works as before.
- **Turkish phone with `0` and `90` together**: pasting `0905551234567` into `{ preset: "phone", country: "TR" }` showed `(905) 551 23 45`, and the value did not match the display. It now gives `(555) 123 45 67`.

## 2.1.0

### Added

- **Bank from IBAN**: `getTurkishBank(iban)` and `turkishBanks` give the bank behind a Turkish IBAN, read from its bank code, with the full list of TCMB payment system participants (70, last change 18.09.2026). It answers as soon as the bank digits are typed, works with spaces and lowercase, and is on the `/server` entry too. The table is a plain literal, so bundles that never call it do not grow.

### Changed

- **Monorepo**: `@virastack/mask` now lives in [virastack/form](https://github.com/virastack/form) under `packages/mask`. `repository.directory`, the issue link and the README links point there. No code changes.

## 2.0.0

A rewrite of the engine, the hook and the presets. See [MIGRATION.md](MIGRATION.md).

### Breaking Changes

- **Signature**: `useViraMask(form, schema)`. Field names, `from` and `rules` are typed from the form.
- **Single source of truth**: the hook keeps no value state; React Hook Form holds the raw value. `rawValue` is removed.
- **Presets**: `phone` is E.164 (Turkish layout after `+90`), `{ preset: "phone", country: "TR" }` is `(555) 123 45 67`; `iban` works for every country, `{ preset: "iban", country: "TR" }` keeps `TR` in the value; `currency` formats `1,234.56` and `{ preset: "currency", country: "TR" }` gives `₺1.234,56` (Intl); `number` uses `en-US` unless `country: "TR"`; `date` stores ISO. `email`, `url`, `username`, `alpha`, `password`, `text`, `zipCode` are removed, `taxNumber` → `vkn`, `numeric` → `number`.
- **Errors** are keys (`tckn.invalid`), not messages.
- **Peers**: React Hook Form 7.55+, Node 20+.

### Features

- **Slot-based engine**: custom tokens, `\` escapes, `[optional]` parts, `{fixed}` parts kept in the value, pattern arrays and functions.
- **Linked fields (`from`)**: CVV follows the card, currency follows a select, end date can't be before start date.
- **Number and currency**: `min`/`max`, `scale`, `signed`, `Intl` separators and symbols, `toMinorUnits`.
- **Date**: `min`/`max` (`"today"`), `minAge`, auto-correct while typing (`4` → `04/`, month 13 rejected), formats `DD/MM/YYYY`, `MM/DD/YYYY`, `YYYY-MM-DD`, `DD.MM.YYYY`, `MM/YY`, `MM/YYYY`.
- **`@virastack/mask/server`**: `parseMasked(schema, formData, standardSchema?)`, validators and `createMask` without `"use client"`.
- **`maskResolver`**: keeps mask errors with Zod/Valibot resolvers or any Standard Schema.
- **Validators**: `isValidIBAN` works for every country: the country code sets the length (TR → 26, DE → 22…), then mod-97.
- **`createMask`, `definePreset`**: the same pure mask in the hook, on the server and in tests.
- **`output: "masked"`**, **`onComplete`**, development warnings.

### Bug Fixes

- TRY currency kept kuruş as typed; `1.234,56` parsed to `1234.56`.
- `register` rules (`required`, `deps`, `setValueAs`, `disabled`, `onChange`) are passed through.
- `reset()` and `setValue()` update the input.
- Validators no longer depend on `TR` (IBAN) or scan the schema (CVV).
- `aria-describedby` no longer points at an element that doesn't exist.

### Quality

- CI on Linux, macOS and Windows with Node 20/22/24: typecheck, ESLint (`no-explicit-any`), unit tests, real-browser tests (Chromium), `attw`, `publint`, `size-limit`.
- ESM and CommonJS builds with `.d.mts` and `.d.cts` types.

## 1.1.1

### Documentation

- **README**: Removed the Bundlephobia badge (Shields.io often rate-limits the upstream API on npm).

## 1.1.0

### Breaking Changes

- **Currency default locale**: Preset and helper defaults are now **US/English** (`1,234.56` — thousand `,`, decimal `.`). Turkish (`1.234,56` / `₺`) is an options override.
- **Phone default mask**: Preset `phone` is now NANP-style `(999) 999-9999`. Turkey grouping `(999) 999 99 99` is a mask override on the `phone` preset.

### Bug Fixes

- **IME / dead-key lock**: Recover when `compositionstart` fires without `compositionend` (e.g. `^` on dead-key layouts). `onChange` trusts `nativeEvent.isComposing`, clears a stuck flag, and resets composition state on blur.
- **Raw value pollution on blur**: `rawValue` / form state no longer pick up masked DOM values (spaces, parentheses) after blur when using `register`. Canonical raw is kept in an internal ref and re-asserted on blur.
- **Mask raw literals**: Card/phone/etc. raw values are scrubbed with `allowedChars` so mask literals never remain in form state.
- **Dependent CVV length**: When card type changes from Amex (4-digit CVV) to a non-Amex card, CVV `rawValue` and form state truncate to 3 digits (not only the display value).
- **Mixed custom masks**: Masks that combine letter and digit slots (e.g. `aaa-999`) no longer strip letters via a digits-only allowlist.

### Improvements

- **`rawValuesRef` source of truth**: Display formatting and sibling `resolveMask` lookups prefer canonical raw over possibly masked form/DOM values.
- **`syncDependentRaws`**: After a field updates, sibling fields with `resolveMask` (e.g. CVV) are re-processed immediately.

## 1.0.0

### Initial Release

- **@virastack/mask**: A lightweight, zero-dependency masking library for React Hook Form is now live!
- **Architecture**: Custom masking engine built for performance and reliability.
- **Hook**: `useViraMask` provides a simple, type-safe API for React Hook Form.
- **React Server Components**: Added `'use client'` directive for Next.js App Router and TanStack Start compatibility.

### Features

- **Full Type Support**: Enhanced TypeScript definitions for better developer experience.
- **Validation**: Built-in algorithmic validation for Credit Cards (Luhn) and Turkish Identity Number (TCKN).
- **Enhanced Card Validation**: Strict length checks based on card type (15 digits for Amex, 16 digits for others).
- **Card Type Detection**: Added `onCardTypeChange` callback to detect card issuer (Visa, Mastercard, Amex, Troy).
- **Dynamic CVV**: CVV field automatically adjusts length (3 or 4 digits) based on the entered card number.
- **Dynamic Masking**: Support for Amex cards (auto-switches to 4-6-5 format).
- **Presets**: Includes `card`, `expiry`, `cvv`, `tckn`, `phone`, `email`, `url`, `username`, `iban`, `taxNumber`, `zipCode`, `date`, `numeric`, and `currency`.
- **Currency Formatting**: Advanced currency handling with precision, decimal/thousand separators, and prefix/suffix symbol support.
- **Alpha Formatting**: Built-in support for alphabetical inputs with space handling.
- **UX Improvements**: 
  - Enhanced cursor stability during typing.
  - Improved backspace handling for currency fields with suffixes.
  - Prevented validation errors from triggering immediately while typing.
- **Customization**: Options for `allowedChars`, `forbiddenChars`, `transform`, and detailed currency configuration.
