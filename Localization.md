# Localization

The interface — TUI labels, CLI headers, summary, legend and `--help` — is
available in **22 languages**. The README is translated into the same 22
languages.

```sh
fpm-monitor --lang fr --help
fpm-monitor --lang ja -t
```

## Languages

| Code | Language | Native name | README |
| --- | --- | --- | --- |
| `en` | English | English | [README.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.md) |
| `fr` | French | Français | [README.fr.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.fr.md) |
| `zh` | Chinese (Simplified) | 简体中文 | [README.zh.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.zh.md) |
| `ar` | Arabic | العربية | [README.ar.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.ar.md) |
| `es` | Spanish | Español | [README.es.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.es.md) |
| `it` | Italian | Italiano | [README.it.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.it.md) |
| `ja` | Japanese | 日本語 | [README.ja.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.ja.md) |
| `de` | German | Deutsch | [README.de.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.de.md) |
| `ru` | Russian | Русский | [README.ru.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.ru.md) |
| `hi` | Hindi | हिन्दी | [README.hi.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.hi.md) |
| `id` | Indonesian | Bahasa Indonesia | [README.id.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.id.md) |
| `ko` | Korean | 한국어 | [README.ko.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.ko.md) |
| `no` | Norwegian Bokmål | Norsk | [README.no.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.no.md) |
| `sv` | Swedish | Svenska | [README.sv.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.sv.md) |
| `fi` | Finnish | Suomi | [README.fi.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.fi.md) |
| `da` | Danish | Dansk | [README.da.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.da.md) |
| `el` | Greek | Ελληνικά | [README.el.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.el.md) |
| `tr` | Turkish | Türkçe | [README.tr.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.tr.md) |
| `pl` | Polish | Polski | [README.pl.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.pl.md) |
| `uk` | Ukrainian | Українська | [README.uk.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.uk.md) |
| `th` | Thai | ไทย | [README.th.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.th.md) |
| `vi` | Vietnamese | Tiếng Việt | [README.vi.md](https://github.com/filoucrackeur/fpm-monitor/blob/main/README.vi.md) |

## Aliases

Long names are accepted, in French and in English:

| Code | Aliases |
| --- | --- |
| `en` | `us`, `english`, `anglais` |
| `fr` | `francais`, `français`, `french` |
| `zh` | `cn`, `chinois`, `chinese` |
| `ar` | `arabe`, `arabic` |
| `es` | `espagnol`, `spanish` |
| `it` | `italien`, `italian` |
| `ja` | `japonais`, `japanese` |
| `de` | `allemand`, `german` |
| `ru` | `russe`, `russian` |
| `hi` | `hindi` |
| `id` | `indonesien`, `indonésien`, `indonesian` |
| `ko` | `coreen`, `coréen`, `korean` |
| `no` | `nb`, `norvegien`, `norvégien`, `norwegian` |
| `sv` | `suedois`, `suédois`, `swedish` |
| `fi` | `finlandais`, `finnish` |
| `da` | `danois`, `danish` |
| `el` | `grec`, `greek` |
| `tr` | `turc`, `turkish` |
| `pl` | `polonais`, `polish` |
| `uk` | `ukrainien`, `ukrainian` |
| `th` | `thai`, `thaï` |
| `vi` | `vietnamien`, `vietnamese` |

Values are matched case-insensitively, with the accents stripped for the
unaccented alias (`indonesien`, `coreen`, `norvegien`, `suedois`). An unknown
value exits with code `2` and prints the list of accepted codes, in the
interface language already selected.

## Adding a language

Interface locale:

1. Create `src/i18n/<code>.rs`:

   ```rust
   use super::Labels;

   pub(super) const LABELS: &Labels = &Labels {
       tab_monitoring: "...",
       // all 37 fields, same names and order as the Labels struct
   };

   pub(super) const USAGE: &str = "\
   fpm-monitor — ...
   ";
   ```

   Keep the `{}` placeholders (`last_measurements`, `older_lines`,
   `more_workers`, `read_proc`) and every technical token (`fpm-monitor`,
   `/proc`, `static`, `ondemand`, flags, arrows).

2. Declare the module and the `Lang` variant in `src/i18n.rs`.
3. Add the code/aliases to `set()`, and extend its error message.
4. Add the arms to `l()` and `usage()`.
5. Extend the language lists in `tests/cli.rs` (`help_is_localized`,
   `every_locale_lists_all_language_codes`,
   `mock_output_is_translated_for_every_language`).
6. Run `cargo fmt`, `cargo test --locked --all-targets`,
   `cargo clippy --locked --all-targets -- -D warnings`.

Documentation:

1. Copy `README.md` to `README.<code>.md` and translate the prose, headings and
   table cells; keep commands, flags, paths and target triples unchanged.
2. Copy the language switcher line verbatim from `README.md` — it lists all 22
   languages in the same order.
3. Localize the screenshot alt text (use `docs/screenshot.en.animated.svg` when
   no localized capture exists).
4. Run `python3 scripts/check-readmes.py`: it fails if a translation is missing
   a link to another language, references a missing image, or keeps a
   placeholder.

CI runs the README check with the formatting job, so a forgotten translation is
caught before merge.

## Next steps

- [Usage](Usage) — `--lang` in context
- [Development](Development) — local checks
- [Architecture](Architecture) — how locales are wired
