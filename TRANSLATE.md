# Prepare a German REDCap translation

Use this workflow to prepare a German translation for a specific REDCap version.

- Run all commands from the repository root.
- Replace `X.Y.Z` in all commands and filenames with the requested REDCap version. Use that version consistently throughout the workflow.
- If the requested version is missing or ambiguous, ask for clarification before fetching or modifying any files. Never silently substitute another REDCap version.
- Follow [Rules/German.md](Rules/German.md) when translating or reviewing language strings.
- Complete the workflow through staging the finished translation for review. Do not commit, create or push a tag, or publish a release unless explicitly requested.

## 1. Fetch English source strings

```bash
php Tools/fetch_language_json.php X.Y.Z
```

The tool retrieves the requested version's language data from the configured LanguageUpdater endpoint and generates:

- `Todo/English_NEW.ini` — English strings whose keys are missing from the repository's `Translation/German.ini`.
- `Todo/English_Keys.json` — Temporary, ignored snapshot of all English keys for the requested version, required for updating the translation header.

Use the generated batch as the basis for translation. The untranslated and unused key counts reported by the installed German translation are informational.

If the fetch fails, investigate and resolve the cause where possible. Do not proceed with stale files, substitute another REDCap version, or bypass the tool's validation.

If no English keys are missing, skip steps 2–4 and continue with the translation header update in step 5.

## 2. Translate the batch

Translate every entry in `Todo/English_NEW.ini` into `Todo/German_NEW.ini`. Consult [Translation/German.ini](Translation/German.ini) for established terminology and phrasing.

- Preserve all language keys exactly.
- The completed German batch must contain exactly the keys present in the current English batch.
- Reuse existing German translations for matching keys where appropriate, after reviewing them against the current English source and translation rules.
- Do not modify `Translation/German.ini` during this step.

If `Todo/German_NEW.ini` contains entries outside the current English batch, preserve any uncommitted translation work before regenerating the batch. Do not silently discard unrelated translations.

## 3. Validate the translation batch

```bash
php Tools/check_translation_batch.php Todo/English_NEW.ini Todo/German_NEW.ini --strict
```

The validator checks that both files are parseable by PHP, contain identical key sets, and have matching placeholders and Action Tags for each entry.

Review every translation in the current batch against its English source, including entries reused from previous work. Do not rely solely on the Git diff or automated validation.

Review the completed translation batch for:

- Accuracy, completeness, terminology and consistency with the translation rules.
- Correct quoting and escaping.
- Preserved HTML structure, technical attributes and other functional markup.
- Appropriate translations of user-facing text within HTML attributes.

Resolve all validation errors and review findings before merging. Repeat validation after corrections.

## 4. Merge the translations

```bash
php Tools/merge_language_file.php Todo/German_NEW.ini Translation/German.ini --insert-only
```

If any batch key already exists in the target, the tool reports the conflicting keys and stops without writing the file. Investigate the discrepancy and repeat validation after any corrections. Do not retry without `--insert-only`.

Verify that the number of inserted keys matches the validated batch size and that no keys were replaced. Preserve existing translations, comments and unrelated changes in `Translation/German.ini`. Do not reformat or reorder unrelated entries.

Keep `Todo/English_NEW.ini` and `Todo/German_NEW.ini` populated and unstaged as review aids.

## 5. Update and validate the translation header

Set the version, local date, and unused-key comment in the full German file. The tool computes unused keys from the endpoint's English key set and the **local** German file. It retains all unused translations for older REDCap branches:

```bash
php Tools/update_language_header.php X.Y.Z
php Tools/check_language_file.php Translation/German.ini
```

## 6. Prepare the local submission helper

```bash
php Tools/prepare_upload.php X.Y.Z
```

The ignored Markdown helper contains a clickable, properly encoded survey URL prefilled with the version, shared metadata from [LANGUAGE_LIBRARY.md](LANGUAGE_LIBRARY.md), and local email/site values from the ignored `UPLOAD.local.ini`. Human maintainer only: On first use, copy `UPLOAD.local.ini.example` to `UPLOAD.local.ini` and fill in both values. Complete the CAPTCHA, upload `German_X.Y.Z.zip`, review the values, and submit the survey manually.

## 7. Review, stage and publish the translation

Review `git diff -- Translation/German.ini Todo/English_NEW.ini Todo/German_NEW.ini`. Stage only `Translation/German.ini` with `git add Translation/German.ini`, then review `git diff --cached -- Translation/German.ini` and the unstaged batch files. Stop with the translation staged but uncommitted so the result can be reviewed. Keep `Todo/English_NEW.ini` and `Todo/German_NEW.ini` populated and unstaged. After review, commit the finished translation. When it is ready to publish, create and push a tag such as `vX.Y.Z` on that commit. A [GitHub Actions workflow](.github/workflows/release.yml) checks the header version and creates the GitHub release with one uploaded asset, `German_X.Y.Z.zip`, containing `Translation/README.md` as `README.md` and `Translation/German.ini` as `German.ini`. GitHub additionally displays its automatically generated source archives; `.gitattributes` excludes all repository files from them, so the versioned release asset is the intended download. Existing bare version tags are historical and need no changes.
