# Language & Translations

MyGarage supports multiple display languages. You can switch languages from Settings and the preference is saved per-user.

## Supported Languages

| Language | Code | Status |
|----------|------|--------|
| English | en | Complete (default) |
| Russian | ru | 99% |
| Ukrainian | uk | 99% |
| Polish | pl | 98% |
| Brazilian Portuguese | pt-BR | 98% |

## Changing Your Language

1. Go to **Settings**
2. Under **System**, find the **Language** dropdown
3. Select your preferred language
4. The UI switches immediately and your preference is saved to your account

If you're not logged in, the preference is saved in your browser's local storage.

## Currency

Independent of language, you can set your preferred currency for displaying costs:

1. Go to **Settings**
2. Find the **Currency** dropdown
3. Select from 16 supported currencies (USD, EUR, GBP, PLN, UAH, and more)

Currency only changes how values are displayed -- it does not convert existing amounts.

## Time Format

Choose how times of day are shown throughout the app:

1. Go to **Settings**
2. Under **System**, find **Time Format**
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
