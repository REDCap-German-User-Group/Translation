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

Translate all keys fetched into `Todo/English_NEW.ini` unless specific omissions have been explicitly approved. Preserve the English source batch unchanged for review. Write the translations to `Todo/German_NEW.ini`. Consult [Translation/German.ini](Translation/German.ini) for established terminology and phrasing.

- Preserve all language keys exactly.
- The completed German batch must contain exactly the keys in the current English batch, excluding only explicitly approved omissions.
- Reuse existing German translations for matching keys where appropriate, after reviewing them against the current English source and translation rules.
- Do not modify `Translation/German.ini` during this step.

If `Todo/German_NEW.ini` contains entries outside the current English batch, preserve any uncommitted translation work before regenerating the batch. Do not silently discard unrelated translations.

## 3. Validate the translation batch

For explicitly approved omissions, use a temporary copy of the English batch without those keys as the validator’s first input file. Keep the original batch intact for step 5. If all keys were explicitly omitted, skip the merge in step 4.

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

```bash
php Tools/update_language_header.php X.Y.Z
php Tools/check_language_file.php Translation/German.ini
```

The header tool updates the REDCap version, current date (Europe/Berlin) and list of unused translation keys using the English key snapshot generated in step 1.

Retain unused translations for compatibility with older REDCap branches.

Aim for complete translation coverage. REDCap falls back to the built-in English strings for missing translations, so deliberate omissions are permissible.

The tool checks only the keys in `Todo/English_NEW.ini` for missing translations in `Translation/German.ini`. If it reports missing translations from the current batch, investigate the cause. Unless the omissions have already been explicitly approved, ask whether they are intentional before proceeding.

Verify that the header contains the requested version and correct date and that the complete German language file passes PHP parsing validation.

## 6. Prepare the local submission helper

```bash
php Tools/prepare_upload.php X.Y.Z
```

The tool generates `UPLOAD.local.md` containing a prefilled Consortium Language Library submission link and manual submission instructions. It uses shared metadata from [LANGUAGE_LIBRARY.md](LANGUAGE_LIBRARY.md) and local configuration from `UPLOAD.local.ini`.

Both local files are ignored by Git. Keep them out of commits and do not disclose the prefilled URL or personal configuration values.

If the local configuration is missing or invalid, report the issue and refer to [Tools/README.md](Tools/README.md) for setup instructions. Continue with the remaining translation workflow.

Submission, including CAPTCHA completion, uploading the release archive and reviewing the submitted information, is performed manually by the maintainer.

## 7. Review and stage the translation

Review the complete translation diff, including the batch files:

```bash
git diff -- Translation/German.ini Todo/English_NEW.ini Todo/German_NEW.ini
```

Verify that the changes are limited to the intended translations and header updates. Investigate unexpected modifications, deletions or formatting changes.

Preserve unrelated staged and unstaged changes. If `Translation/German.ini` contains unrelated modifications, stage only the intended changes. If they cannot be reliably separated, leave the file unstaged and report the issue.

When all changes in `Translation/German.ini` belong to this translation, stage the file:

```bash
git add -- Translation/German.ini
```

Review the staged translation and repository status:

```bash
git diff --cached -- Translation/German.ini
git status --short
```

Keep both batch files populated and unstaged as review aids.

Stop with the translation staged but uncommitted. Report:

- REDCap version and number of newly translated keys.
- Number of unused keys retained and any missing translations.
- Validation results and outstanding issues.
- Whether the local submission helper was generated successfully.
- A suggested commit message.

Use the following commit message convention:

- `Add German translations for REDCap X.Y.Z` when new translations were added.
- `Update German translation metadata for REDCap X.Y.Z` when only the header changed.

## 8. Commit, tag and publish the release

This step is outside the default workflow. Perform only the actions explicitly requested by the maintainer.

After review, commit the finished translation. When it is ready to publish, create and push a tag such as `vX.Y.Z` on that commit. A [GitHub Actions workflow](.github/workflows/release.yml) checks the header version and creates the GitHub release with one uploaded asset, `German_X.Y.Z.zip`, containing `Translation/README.md` as `README.md` and `Translation/German.ini` as `German.ini`. GitHub additionally displays its automatically generated source archives; `.gitattributes` excludes all repository files from them, so the versioned release asset is the intended download. Existing bare version tags are historical and need no changes.
