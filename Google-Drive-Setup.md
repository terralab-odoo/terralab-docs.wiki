Please configure Google Drive in Odoo Settings / General Settings / Integrations / Google Drive.
- In Odoo enable Google drive from general settings

Notes about deployment:

- When deploying to odoo.sh, Copy requirements.txt contents to odoo.sh github project's main folder. Not only to terralab folder
- Create separate Google account and copy the configuration Excel / Google sheet to that account's Google drive

- To allow TerraLab to write to Google sheet, you have to create a Google Cloud project for it
- Go to https://console.cloud.google.com/
- Create a DESKTOP google apps app

- Enable Google Docs project:
-    Create a project, 
go to **+API and services** (top of the screen) to enable apis and services.
- Search Google Sheets API and enable it.
Now Google Cloud Platform notifies that credentials are needed. ("To use this API, you may need credentials. Click 'Create credentials' to get started."). Select "Create credentials" (right hand side of the screen)
- Google Cloud Platform is now asking "Which API are you using?". Select Google Sheets API from the dropdown list.
- For the question "What data will you be accessing?" select User data.
- in OAuth Client ID selection you have to select the application type. Select DESKTOP application

Now Google Cloud Platform is showing section "OAuth 2.0 Client IDs". Open it and look for Client ID and Client Secret.

You need also to go to Oauth concent screen in Google console and Publish your app.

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
