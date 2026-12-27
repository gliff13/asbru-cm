# Translating Ásbrú Connection Manager

This guide explains how to contribute to or add a language translation
of Ásbrú Connection Manager (version 6.4.x, the `loki` branch). It is
based on the hands-on experience of translating the application into
Russian (issue #1213, PR #1221).

## 1. How localization works

Ásbrú uses GNU gettext. The pieces you will meet:

| File | What it is | Where it lives |
|------|------------|----------------|
| `po/asbru-cm.pot` | the template with all translatable strings | repository, `po/` |
| `po/<lang>.po` | the dictionary for one language (e.g. `po/ru_RU.po`) | repository, `po/` |
| `po/<lang>/LC_MESSAGES/asbru-cm.mo` | the compiled dictionary the program reads | built from the `.po`, not edited by hand |

The translation function is `_t()` (a thin wrapper around
`dgettext('asbru-cm', ...)`, defined in `lib/PACUtils.pm`). It is
exported to every module that does `use PACUtils;`, so all translatable
strings in `lib/*.pl` and `lib/**/*.pm` appear as `_t('Some Text')`.

## 2. Improving an existing translation

1. Open the `.po` file of your language (`po/<lang>.po`) in any editor
   that understands PO files — Poedit, Lokalize, or a plain text editor.
2. Fill in or fix `msgstr` entries. Never modify `msgid`: it is the key
   the program looks strings up by.
3. Never touch placeholders and tokens (see section 5).
4. Validate before submitting:
   ```
   msgfmt --check -o /tmp/test.mo po/<lang>.po
   ```
   A classic pitfall: appending a pair whose `msgid` already exists in
   the file. `msgfmt --check` will catch the duplicate — remove the
   second copy and re-run until the check is clean.
5. Commit the `.po` file and open a pull request (section 6).

## 3. Adding a new language

1. Start from the template:
   ```
   msginit -i po/asbru-cm.pot -o po/<lang>.po -l <lang>
   ```
   (or copy `po/asbru-cm.pot` to `po/<lang>.po` and fill in the header:
   `Language`, `Plural-Forms`, charset `UTF-8`).
2. Translate the strings, following the rules of section 2.
3. Build the catalog for local testing:
   ```
   mkdir -p po/<lang>/LC_MESSAGES
   msgfmt -o po/<lang>/LC_MESSAGES/asbru-cm.mo po/<lang>.po
   ```
4. Test locally: run the application with
   `LANG=<lang>.UTF-8 ./asbru-cm` and walk through the main windows —
   connections tree, Preferences, edit dialog, terminal context menu.
   A run with zero GTK/Glib criticals in the log is a good smoke test.
5. Commit and submit (section 6).

## 4. Updating the template (for developers)

When source code changes, the template must be regenerated so that new
strings become available to translators:

```
msgmerge --update po/<lang>.po po/asbru-cm.pot
```

Note: at the moment the `.pot` regeneration and the `.mo` build are not
part of the upstream build process (see #1213). Until that is in place,
translators build `.mo` files manually as shown in section 3.

## 5. Things to know (learned the hard way)

### 5.1. Placeholder tokens must stay untouched

Many strings contain angle-bracket tokens that Ásbrú substitutes at
runtime. They are **not** HTML and must be copied verbatim into the
translation:

| Token | Meaning |
|-------|---------|
| `<UUID>` | a connection UUID |
| `<NAME>`, `<TITLE>`, `<IP>`, `<USER>`, `<PORT>`, `<PASS>` | connection fields |
| `<TIMESTAMP>`, `<DATE_Y>`, `<DATE_M>`, `<DATE_D>`, `<TIME_H>`, `<TIME_M>`, `<TIME_S>` | date/time parts |
| `<ASK:a>` | ask the user for a value at runtime |
| `<GV:var_name>` | a global variable |
| `<CMD:command>` | run a command and use its output |
| `<INTRO>` | the Enter key (in key / send strings) |

### 5.2. HTML markup inside strings

Some strings contain GTK Pango markup (`<b>`, `<i>`, `<span ...>`).
Keep the tags, translate only the words:

```
_t("<b>ATTENTION!!</b> You have dropped some group(s)")
```

The preferred style for new code is to keep markup in the template and
translate bare text: `sprintf('<b>%s</b>', _t('Some Text'))` — see the
discussion in #1213.

### 5.3. CLI syntax in tooltips

Connection-method tooltips contain literal command-line syntax, for
example `[-r disk:<share>=<path>]` (rdesktop) or `[-tn <name>]` (3270).
Translate the *explanation*, keep the option syntax as-is.

### 5.4. Whitespace is part of the msgid

Leading and trailing spaces in msgid are significant (`' <b>%s</b>
command line options'`). Copy them exactly, or the lookup silently
fails and the English original shows through.

### 5.5. Encoding

Save `.po` files as UTF-8 (with or without BOM is acceptable; PO
editors handle both). Russian and other non-ASCII text must survive a
`msgfmt --check` run.

## 6. Submitting your translation

1. Work on a feature branch off `loki`:
   ```
   git checkout -b feature/<lang>-localization origin/loki
   ```
2. Commit the `.po` (and only the `.po`) file with a short message.
3. Open a pull request into `asbru-cm:loki` and reference issue #1213.
4. Wait for a maintainer review; follow-up fixes go into the same
   branch — the PR updates automatically.

## 7. Quick reference

```
msgfmt --check -o /tmp/test.mo po/<lang>.po      # validate the dictionary
msgfmt -o po/<lang>/LC_MESSAGES/asbru-cm.mo po/<lang>.po   # build
msgunfmt po/<lang>/LC_MESSAGES/asbru-cm.mo | grep -A1 msgid  # verify install
grep -rn "_t(" --include="*.pl" --include="*.pm" lib | grep -E "_t\(['\"].*[<>]"  # find markup-bearing strings
```
