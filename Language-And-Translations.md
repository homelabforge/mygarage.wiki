# Language & Translations

MyGarage supports multiple display languages. You can switch languages from **Quick settings** (the gear icon in the top bar) and the preference is saved per-user.

## Supported Languages

| Language | Code | Status |
|----------|------|--------|
| English | en | Complete (default) |
| German | de | 85% |
| French | fr | 84% |
| Polish | pl | 42% |
| Brazilian Portuguese | pt-BR | 42% |
| Russian | ru | 42% |
| Ukrainian | uk | 42% |

*Snapshot as of the custom-units release. The always-current figures live in
[TRANSLATIONS.md](https://github.com/homelabforge/mygarage/blob/main/TRANSLATIONS.md),
which is generated from the locale files.*

Anything not yet translated falls back to English, so a partly translated
language is always usable — you'll just see some English mixed in.

Percentages read low even for finished work: a translation identical to its
English source (`VIN`, `Diesel`, `{{size}} MB`) is counted as untranslated, so no
language will ever read 100%. Judge a language by how much English you actually
see rather than by the number.

Every figure above drifts downward as features ship, because a new English string
is untranslated in every language the moment it lands and nothing back-fills it.
German and French are the closest to current. Polish, Portuguese, Russian and
Ukrainian each came from a single contribution round and have not been topped up
since, so more than half of their UI now renders in English.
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
3. Select from 16 supported currencies (USD, EUR, GBP, PLN, UAH, and more)
4. Click **Change Currency** to confirm

Currency only changes how values are displayed -- it does not convert existing amounts.

## Time Format

Choose how times of day are shown throughout the app:

1. Open **Quick settings** (the gear icon)
2. Find **Time Format**
3. Choose **12-hour** (2:30 PM) or **24-hour** (14:30)

The default is 12-hour. The setting applies everywhere a time appears -- fuel fill-up times, LiveLink, backups, analytics, and the calendar's day/week view. Like language, it saves to your account (or your browser when you're not logged in).

## Contributing Translations

Community translations are welcome! See [TRANSLATING.md](https://github.com/homelabforge/mygarage/blob/main/TRANSLATING.md) for the full contributor guide.

**Quick summary:**

1. Fork the repository
2. Copy English files from `frontend/src/locales/en/` to `frontend/public/locales/{your-lang}/`
3. Translate the values (not the keys), preserving `{{variable}}` placeholders
4. Run `bun run validate:translations` to check your work
5. Open a Pull Request

To add an entirely new language, three config files also need updating -- see the guide for details.
