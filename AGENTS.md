# German REDCap translation

When translating, reviewing, or revising German REDCap language strings, follow [Rules/German.md](Rules/German.md).

Consult [Translation/German.ini](Translation/German.ini) for established terminology, phrasing, and stylistic consistency when translating or reviewing language strings.

## Versioned translations

When asked to prepare the German translation for a specific REDCap version, follow the complete workflow in [TRANSLATE.md](TRANSLATE.md), including its validation requirements and review checkpoints.

## Standalone translation batches

Read [Todo/English_NEW.ini](Todo/English_NEW.ini) and update [Todo/German_NEW.ini](Todo/German_NEW.ini). Preserve existing entries, replace matching keys, and maintain natural key ordering (e.g., `prefix_9` before `prefix_10`).

Validate completed translation batches using `php Tools/check_translation_batch.php Todo/English_NEW.ini Todo/German_NEW.ini`. Do not merge standalone batches into the full translation unless requested.
