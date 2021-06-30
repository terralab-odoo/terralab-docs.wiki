Odoo requires a patched wkhtmltopdf https://wkhtmltopdf.org/downloads.html

The patched wkhtmltopdf uses an old forked Qt 4.8 WebKit (from 2012): https://github.com/wkhtmltopdf/qt

All HTML and CSS used in reports should be ensured to be compatible with the old Qt 4.8 WebKit.

Note: If you use a non-patched wkhtmltopdf (e.g. included in Ubuntu), reports will look different and will be missing e.g. header and footer.

Latest patched version of wkhtmltopdf is currently: wkhtmltopdf 0.12.6 (with patched qt)

odoo.sh uses: wkhtmltopdf_paas_wrapper 0.12.5