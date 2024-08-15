# Introduction

Raggle integrates with Google OAuth for both authentication and as an integration for Gmail and Google docs data.

## Instructions

Create a new Google OAuth application that can be used to authenticate your team and allow their Google data to be integrated into Raggle. Creating an OAuth app is free and does not require that you host the application on GCP. 

1. [Create a new project](https://console.cloud.google.com/projectcreate) in your Google Cloud account.

1. Enable both the [Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com) and [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com) in the Google Cloud Console.

1. Once initialized, configure the consent screen for users that sign up to your Raggle instance.

   ![image](https://github.com/user-attachments/assets/f131660d-d664-40d6-af2a-eeb4581019e7)

1. In the next screen, configure the OAuth application according to how you want it to be displayed to your users.

1. Ensure that 'Authorized Domains' is setup to point at the URL where your Raggle instance will be deployed. For example, if you want your application to be available at `https://search.acmeco.com`, add "acmeco.com" URL as an authorized domain.
    > NB: This step can be skipped for a localhost deployment.
    >
    > If you see the error "Must be a top level domain" when adding your authorized domain, you may need to authenticate your domain with Google. To do so, add your domain as a property with Google Search Console.
    > 
    > ![image](https://github.com/user-attachments/assets/b1303e62-0552-42c8-8c1d-5fedb4e6fa97)

1. Enable all of the default scopes for your application. In addition, add scopes that will allow Raggle to ingest Gmail and Google Drive data.
   - https://www.googleapis.com/auth/drive.readonly
   - https://www.googleapis.com/auth/gmail.readonly
      
   Once your scopes have been added, the add/remove scopes table should look like this:

   ![image](https://github.com/user-attachments/assets/79bc7ef8-67e9-4044-975d-34979e739a0a)

1. Create credentials for the Google OAuth application. 

   1. On the [OAuth credentials screen](https://console.cloud.google.com/apis/credentials), click 'Create Credentials' and then 'Client OAuth ID'.

      ![image](https://github.com/user-attachments/assets/1ffb67f5-3128-41e3-b5f4-7aa15ef3a780)
     
   1. Select 'Web Application' and fill in the "Authorized Javascript Origin" and "Authorized Redirect URIs" fields.

      1. In "Authorized Javascript Origin", add the URL where you will host this application. Eg: "https://search.acmeco.com"
      2. In "Authorized Redirect URIs" add the following paths with your URL prefixed. 

           - `/auth/google_oauth2/callback`
           - `/_/permissions/google_with_google_drive/callback`
           - `/_/permissions/google_with_gmail/callback`

         For example, if your base URL is  `https://search.acmeco.com`, add `https://search.acmeco.com/auth/google_oauth2/callback`, `https://search.acmeco.com/_/permissions/google_with_google_drive/callback`, and `https://search.acmeco.com/_/permissions/google_with_gmail/callback` as an authorized redirect URI.

        > NB: For a localhost deployment, add `http://localhost:3000` as the Authorized Javascript Origin and the base URL for the redirect URI suffixes.

   1. Create the credentials and copy the Client ID and Secret. Add these as environment variables to your deployment under `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`.

      <img src="https://github.com/user-attachments/assets/14eaf5c9-f2cd-4a0a-8fb6-515868dc255a" width="600">


Once you have the credentials you are ready to [deploy the Raggle instance](https://github.com/contextco/raggle?tab=readme-ov-file#deployment).
