# Language & Translations

MyGarage supports multiple display languages. You can switch languages from **Quick settings** (the gear icon in the top bar) and the preference is saved per-user.

## Supported Languages

| Language | Code |
|----------|------|
| English | en (default) |
| German | de |
| French | fr |
| Italian | it |
| Malay | ms |
| Polish | pl |
| Brazilian Portuguese | pt-BR |
| Russian | ru |
| Ukrainian | uk |

How complete each translation is changes with every release. The current figures
live in [TRANSLATIONS.md](https://github.com/homelabforge/mygarage/blob/main/TRANSLATIONS.md),
which is generated from the locale files.

Anything not yet translated falls back to English, so a partly translated
language is always usable — you'll just see some English mixed in.

Strings that stay the same in every language (brand names, abbreviations like
`VIN`, placeholder-only values) count as translated, so a finished language reads
100%. Other text left identical to English (`Diesel`, `{{size}} MB`) still counts
as untranslated, so judge a language by how much English you actually see.

Every figure drifts downward as features ship, because a new English string is
untranslated in every language the moment it lands and nothing back-fills it.
Russian is complete, then French, Italian and Malay, then German. Polish,
Portuguese and Ukrainian each came from a single contribution round and have not
been topped up since, so more than half of their UI now renders in English.
[Contributions very welcome](#contributing-translations).

## Changing Your Language

1. Click the gear icon in the top bar to open **Quick settings**
2. Find the **Language** dropdown
3. Select your preferred language
4. The UI switches immediately and your preference is saved to your account

If you're not logged in, the preference is saved in your browser's local storage.

## Currency

Independent of language, you can set your preferred currency for displaying costs:

1. Open **Quick settings** (the gear icon)
2. Find the **Currency** dropdown
3. Select from 19 supported currencies (USD, EUR, GBP, PLN, UAH, RUB, MYR, and more)
4. Click **Change Currency** to confirm

Currency only changes how values are displayed -- it does not convert existing amounts.

## Time Format

Choose how times of day are shown throughout the app:

1. Open **Quick settings** (the gear icon)
2. Find **Time Format**
3. Choose **12-hour** (2:30 PM) or **24-hour** (14:30)

The default is 12-hour. The setting applies everywhere a time appears -- fuel fill-up times, LiveLink, backups, analytics, and the calendar's day/week view. Like language, it saves to your account (or your browser when you're not logged in).

## Date Format

English dates can be month first or day first:

1. Open **Quick settings** (the gear icon)
2. Find **Date Format**
3. Choose **Month first** (10/24/2026) or **Day first** (24/10/2026)

The default is month first, and PDF reports follow it. Every other language already writes dates day first, so the choice only shows in English. Like language, it saves to your account (or your browser when you're not logged in).

## Number Format

Choose your decimal mark:

1. Open **Quick settings** (the gear icon)
2. Find **Number Format**
3. Choose **Language** (your language's own mark), a period (**1,234.56**) or a comma (**1.234,56**)

It controls how the numbers you type are read and how numbers are shown. The default is **Language**. Like language, it saves to your account (or your browser when you're not logged in).

## Contributing Translations

Community translations are welcome! See [TRANSLATING.md](https://github.com/homelabforge/mygarage/blob/main/TRANSLATING.md) for the full contributor guide.

**Quick summary:**

1. Fork the repository
2. Copy English files from `frontend/src/locales/en/` to `frontend/public/locales/{your-lang}/`
3. Translate the values (not the keys), preserving `{{variable}}` placeholders
4. Run `bun run validate:translations` to check your work
5. Open a Pull Request

To add an entirely new language, three config files also need updating -- see the guide for details.
