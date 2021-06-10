Please configure Google Drive in Odoo Settings / General Settings / Integrations / Google Drive.

Notes about deployment:

- When deploying to odoo.sh, Copy requirements.txt contents to odoo.sh github project's main folder. Not only to terralab folder
- Create separate google account
- Be sure to enable google drive from general settings
- enable Google Docs project:
-    Create a project, go to **API and services**, top of the screen enable apis and services. Search Google Sheets API


- Must create a DESKTOP google apps app
- Go to https://console.cloud.google.com/
- Go to **API & Services** menu, then submenu **Credentials**
- Under "OAuth 2.0 Client IDs" select the Desktop application (if several)
- Next screen will show Client ID and Client Secret
- Copy Client ID (for example, 580360422520-uhn3g60xxxxxvitp19xxxxtfno4udf9.apps.googleusercontent.com)
- Copy Client secret (for example, 8PZ-o3pBAvF5cc7sQxxxBsH6)
- Enter to Odoo Dev mode
- Go to **Technical** settings menu in odoo and select **System parameters** under Parameters section.
- Edit Odoo's Google client secret and client id to match the ones you copied from Google cloud console.
  The setting names are google_drive_client_id and google_drive_client_secret.
- Go to Odoo settings. Under General settings locate Google Spreadsheet. Enable it.
- In the same section enable Google Drive and and request google drive authentication token
- Apply secret token that google provides
- Accept the permissions requested by Google.
- If Successfull, Odoo will display green checkmark with text "Refresh token set".

- Google sheets url: copy the URL from browser. Remove #gid=0 from the end
  for example:
  https://docs.google.com/spreadsheets/d/1yy4CzBD4txArTzY94vg58ScM-m-GUju-mw0yEvZT77I/edit
