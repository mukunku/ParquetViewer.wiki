Starting with [v3.5.1](https://github.com/mukunku/ParquetViewer/releases/tag/v3.5.1.1) ParquetViewer supports basic localization features. This allows users to switch the UI language from the Help → Language menu. 

# How to Submit Translations for a New Language

If you'd like to help improve ParquetViewer by providing translations for a language that is currently not supported:
1. Download [translation_template.csv](https://github.com/mukunku/ParquetViewer/blob/main/.github/ISSUE_TEMPLATE/translation_template.csv)
   * This template is kept up-to-date via [this workflow](https://github.com/mukunku/ParquetViewer/actions/workflows/generate-translations-template.yaml).
2. Fill out the `NewLanguageValue` column for all line items.
   * Your translations should be based on the `EnglishValue` column.
   * The `TurkishValue` column can be ignored. It is only provided as an additional example of how to structure your translations.
   * Machine translations are not accepted. Please only provide translations if you are intimately familiar with the target language and English.
3. Open a new translation ticket in the repo: https://github.com/mukunku/ParquetViewer/issues/new?template=translation_proposal.md
   * Put the ISO language (e.g. `es`) or culture (e.g. `es-UY`) code in the title.
      * List of language codes: http://www.lingoes.net/en/translator/langcode.htm
   * Attach your `.csv` file to the issue for review.
