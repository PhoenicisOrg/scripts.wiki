Steps:
* Generate the `.pot`:
    ```bash
   i18n/update_translations.py
    ```
* Create a `.po`:
    ```bash
    msginit -i i18n/keys.pot -o i18n/de.po
    ```
    or update existing `.po`:
    ```bash
    msgmerge -U i18n/de.po i18n/keys.pot
    ```
* Translate
* Generate `.properties`
    ```bash
    msgcat --properties-output i18n/de.po -o i18n/Messages_de.properties
    ```
* Create a pull request with the `.pot`, `.po` and `.properties`