# Prepare a German REDCap translation

Use this workflow to prepare a German translation for a specific REDCap version.

- Run all commands from the repository root.
- Replace `X.Y.Z` in all commands and filenames with the requested REDCap version. Use that version consistently throughout the workflow.
- If the requested version is missing or ambiguous, ask for clarification before fetching or modifying any files. Never silently substitute another REDCap version.
- Follow [Rules/German.md](Rules/German.md) when translating or reviewing language strings.
- Complete the workflow through staging the finished translation for review. Do not commit, create or push a tag, or publish a release unless explicitly requested.

1. Fetch the English strings missing from the repository's German file:

   ```bash
   php Tools/fetch_language_json.php X.Y.Z
   ```

   The tool requests German `untranslated,unused` and English `translated` from the configured LanguageUpdater endpoint (by default `https://dev-redcap/redcap_vX.Y.Z/LanguageUpdater/index.php`). It rejects responses for another language or version. It writes [Todo/English_NEW.ini](Todo/English_NEW.ini) and a temporary, ignored `Todo/English_Keys.json` snapshot. The snapshot is needed to identify keys unused in this REDCap version. If a sandboxed fetch fails because the local endpoint is inaccessible, retry the same command with network access outside the sandbox, subject to the environment's approval mechanism. Stop if the endpoint remains unavailable or its version differs; do not silently use another version.

2. Translate every entry in `Todo/English_NEW.ini` into [Todo/German_NEW.ini](Todo/German_NEW.ini). Follow [Rules/German.md](Rules/German.md), preserve keys, placeholders, action tags, and intentional markup, and consult [Translation/German.ini](Translation/German.ini) for terminology. If `German_NEW.ini` already has content, add new keys and replace existing keys as needed. Keep its keys in natural order (`prefix_9` before `prefix_10`). If no English keys are missing, skip the translation and merge steps.

3. Check that every key in the fetched English file has a German entry with the same placeholders and action tags. Review quoting, markup, and the translation diff. Then merge the translations:

   ```bash
   php Tools/check_translation_batch.php Todo/English_NEW.ini Todo/German_NEW.ini
   php Tools/merge_language_file.php Todo/German_NEW.ini Translation/German.ini
   ```

   Keep `Todo/English_NEW.ini` and `Todo/German_NEW.ini` populated after the merge. They are review aids and should remain unstaged.

4. Set the version, local date, and unused-key comment in the full German file. The tool computes unused keys from the endpoint's English key set and the **local** German file. It retains all unused translations for older REDCap branches:

   ```bash
   php Tools/update_language_header.php X.Y.Z
   php Tools/check_language_file.php Translation/German.ini
   ```

5. Prepare the local submission helper:

   ```bash
   php Tools/prepare_upload.php X.Y.Z
   ```

   The ignored Markdown helper contains a clickable, properly encoded survey URL prefilled with the version, shared metadata from [LANGUAGE_LIBRARY.md](LANGUAGE_LIBRARY.md), and local email/site values from the ignored `UPLOAD.local.ini`. Human maintainer only: On first use, copy `UPLOAD.local.ini.example` to `UPLOAD.local.ini` and fill in both values. Complete the CAPTCHA, upload `German_X.Y.Z.zip`, review the values, and submit the survey manually.

6. Review `git diff -- Translation/German.ini Todo/English_NEW.ini Todo/German_NEW.ini`. Stage only `Translation/German.ini` with `git add Translation/German.ini`, then review `git diff --cached -- Translation/German.ini` and the unstaged batch files. Stop with the translation staged but uncommitted so the result can be reviewed. Keep `Todo/English_NEW.ini` and `Todo/German_NEW.ini` populated and unstaged. After review, commit the finished translation. When it is ready to publish, create and push a tag such as `vX.Y.Z` on that commit. A [GitHub Actions workflow](.github/workflows/release.yml) checks the header version and creates the GitHub release with one uploaded asset, `German_X.Y.Z.zip`, containing `Translation/README.md` as `README.md` and `Translation/German.ini` as `German.ini`. GitHub additionally displays its automatically generated source archives; `.gitattributes` excludes all repository files from them, so the versioned release asset is the intended download. Existing bare version tags are historical and need no changes.

