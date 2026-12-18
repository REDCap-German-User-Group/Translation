# German REDCap translation

When translating, reviewing or revising German REDCap strings, follow [Rules/German.md](Rules/German.md). Consult [Translation/German.ini](Translation/German.ini) for established terminology, phrasing and style.

## Versioned translations

For a specific REDCap version, follow [TRANSLATE.md](TRANSLATE.md) through the review checkpoint in step 7. Perform only explicitly requested actions from step 8.

## Standalone translation batches

Translate [Todo/English_NEW.ini](Todo/English_NEW.ini) into [Todo/German_NEW.ini](Todo/German_NEW.ini). Add new keys, update matching entries and preserve unrelated entries.

Validate the batch from the repository root. Additional German keys are allowed in this mode.

```bash
php Tools/check_translation_batch.php Todo/English_NEW.ini Todo/German_NEW.ini
```

Merge a standalone batch into the full translation only when explicitly requested.
