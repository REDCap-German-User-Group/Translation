# Prepare a German REDCap translation

Use this workflow to prepare a German translation for a specific REDCap version. Stop after step 7 for maintainer review. Committing, pushing, tagging and publishing require explicit instructions.

- Run all commands from the repository root.
- Replace `X.Y.Z` in commands and filenames with the requested REDCap version throughout the workflow.
- If the version is missing or ambiguous, ask for clarification before fetching or modifying files. Never silently substitute another version.
- Follow [Rules/German.md](Rules/German.md) when translating or reviewing language strings.

## 1. Fetch English source strings

Check the working tree and index before fetching. Preserve unrelated work, including any uncommitted batch entries that the fetch or subsequent translation would overwrite.

```bash
git status --short
```

Fetch the English strings for the requested version.

```bash
php Tools/fetch_language_json.php X.Y.Z
```

The tool retrieves the requested version’s language data from the configured LanguageUpdater endpoint and generates two files.

- `Todo/English_NEW.ini` contains the English strings whose keys are missing from the repository’s [Translation/German.ini](Translation/German.ini).
- `Todo/English_Keys.json` is a temporary, ignored snapshot of all English keys for the requested version. Step 5 uses it to identify unused translations.

Use the generated batch as the basis for translation. The untranslated and unused key counts reported by the installed German translation are informational.

If the fetch fails, investigate and resolve the cause where possible. Do not proceed with stale files, substitute another REDCap version or bypass the tool’s validation.

If the fetched batch is empty, skip steps 2–4 and continue with step 5. Leave any previous German batch untouched.

## 2. Translate the batch

Translate all keys in `Todo/English_NEW.ini` unless specific omissions have been explicitly approved. Preserve the English source batch unchanged for review and for step 5.

- Write the translations to `Todo/German_NEW.ini`. Include exactly the fetched keys, excluding only approved omissions. Preserve unrelated work separately before replacing any existing batch.
- Keep each language key unchanged. Consult `Translation/German.ini` for established terminology and phrasing.
- Reuse existing translations for matching keys where appropriate, after reviewing them against the current English source and translation rules.
- Do not modify `Translation/German.ini` during this step.

## 3. Validate the translation batch

If omissions were explicitly approved, make a temporary copy of the English batch and remove only the approved omissions from that copy. Use the copy as the first input file below. Keep the original intact for step 5. If all keys were explicitly omitted, validate the two empty inputs and skip step 4.

```bash
php Tools/check_translation_batch.php Todo/English_NEW.ini Todo/German_NEW.ini --strict
```

The validator checks that PHP can parse both files, their key sets are identical, and placeholders and Action Tags match for each entry.

Review every translation against its English source, including reused entries. A Git diff or automated check alone cannot establish that the text is correct. Check the following:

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

Leave the batch files intact after merging.

## 5. Update and validate the translation header

```bash
php Tools/update_language_header.php X.Y.Z
php Tools/check_language_file.php Translation/German.ini
```

The header tool sets the REDCap version and current date (Europe/Berlin). It compares the full English key snapshot from step 1 with the local German file to list unused translations. Retain these entries for compatibility with older REDCap branches.

Aim for complete coverage. REDCap falls back to the built-in English strings for missing translations, so deliberate omissions are permissible.

The tool warns only about keys from the original `Todo/English_NEW.ini` that are missing from `Translation/German.ini`. Investigate any warning even if the command succeeds. Unless the omissions have already been explicitly approved, ask whether they are intentional before proceeding.

Check the version and date in the header. Confirm that PHP can parse the complete German file.

## 6. Prepare the local submission helper

```bash
php Tools/prepare_upload.php X.Y.Z
```

The tool generates `UPLOAD.local.md` containing a prefilled Consortium Language Library submission link and manual submission instructions. It uses shared metadata from [LANGUAGE_LIBRARY.md](LANGUAGE_LIBRARY.md) and local configuration from `UPLOAD.local.ini`.

Git ignores both `UPLOAD.local.ini` and `UPLOAD.local.md`. Keep them out of commits and do not disclose the prefilled URL or personal configuration values.

If the local configuration is missing or invalid, report the issue and refer to [Tools/README.md](Tools/README.md#prepare_uploadphp) for setup instructions. Continue with the remaining translation workflow.

The maintainer completes the CAPTCHA, uploads the release archive, reviews the values and submits the survey manually.

## 7. Review and stage the translation

Review both staged and unstaged changes to the translation and batch files.

```bash
git diff --cached -- Translation/German.ini Todo/English_NEW.ini Todo/German_NEW.ini
git diff -- Translation/German.ini Todo/English_NEW.ini Todo/German_NEW.ini
```

Verify that the changes for this version are limited to the intended translations and header updates. Investigate unexpected modifications, deletions or formatting changes.

Preserve unrelated staged and unstaged changes. If `Translation/German.ini` contains unrelated modifications, stage only the intended changes. If they cannot be reliably separated, leave the new changes unstaged and report the issue.

When all changes in `Translation/German.ini` belong to this translation, stage the file:

```bash
git add -- Translation/German.ini
```

Review the staged translation and repository status. Keep the current batch files intact and unstaged for review.

```bash
git diff --cached -- Translation/German.ini
git status --short
```

Stop before committing. Report:

- REDCap version and number of newly translated keys.
- Number of unused keys retained and any missing translations from the current batch.
- Validation results, staging status and outstanding issues.
- Whether the local submission helper was generated successfully.
- A suggested commit message using the convention below.

Use `Add German translations for REDCap X.Y.Z` when new translations were added and `Update German translation metadata for REDCap X.Y.Z` when only the header changed.

## 8. Commit, tag and publish the release

This step is outside the default workflow. Perform only the actions explicitly requested by the maintainer.

If the requested version has already been released, discuss how to publish the correction before modifying an existing tag or release.

- Commit the reviewed translation using the commit message convention from step 7. Exclude unrelated changes and the temporary batch files.
- Before tagging, verify that the intended commit contains the correct REDCap version in the `Translation/German.ini` header.
- Create a lightweight tag named `vX.Y.Z` on the reviewed translation commit.
- Push the requested commit and tag when authorized. Never move or overwrite an existing release tag without explicit approval.
- After pushing the tag, verify that the [release workflow](.github/workflows/release.yml) completes successfully and that the expected `German_X.Y.Z.zip` asset is available.

Pushing the tag triggers the workflow, which checks the tag against the committed translation header and creates a GitHub release. Use the versioned ZIP containing `German.ini` and `README.md` for distribution and submission. The automatically generated source archives are unsuitable for this purpose.
