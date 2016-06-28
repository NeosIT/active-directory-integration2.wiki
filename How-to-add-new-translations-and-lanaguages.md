Translations for other languages than English and German can be easily added. Please follow this guide.

## Adding a new language
1. Fork active-directory-integration2
2. Create a new branch namend "translation-YOUR_LANGUAGE_KEY"
3. Download [Poedit](https://poedit.net/)
4. Start Poedit and select "Create new translation (from PO/POT)"
5. Select languages/ad-integration-2.0-de_DE.po
6. Select the target language of the translation
7. Happy translating
8. Create a new pull request

## Add new translation for existing strings
1. Select *Catalogue* > *Properties* (or Alt + Enter)
2. On tab *Source path* select all directories which contains strings (*classes\*, *views\*, *twig\*)
3. on tab *Keywords from source code* add 
 - __
 - _e
 - esc_html_
4. Apply with *OK*
5. Push the button *Update*
6. not-translated strings should appear