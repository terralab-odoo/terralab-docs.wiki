We've collected here miscellaneous advice related to using TerraLab with Odoo.

## Odoo Command Line

- When using multiple arguments with the odoo-bin command line, only the last one takes effect. Instead of "odoo-bin -u terralab -u terralab_xxx" you must use "odoo-bin -u terralab,terralab_xxx". This applies to all parameters that take an argument.
- If translation updates are not visible after software update, the language translations for Odoo (Settings -> manage languages) must be installed. Be sure to select "Overwrite terms"
- If unable to save contact because Accounts payable / receivable are not set, install any localization first (Finnish, Mexican, whaterver)