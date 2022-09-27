### 1. App Registration

The first element required is an App Registration in order to get access to Azure API. The app is created with no specific permissions beside the default ones and does not even require a Redirect URI. Later we will give access to some elements to this App so that a script can modify them using the Azure API.

- Go to Azure Portal ([Portal](https://portal.azure.com/))

- Select the relevant tenant

	![](Images/1.App_Registration-1.Select_Tenant.png)

- Select "App registrations"

	![](Images/1.App_Registration-2.App_Registration.png)

- Click "New registration"

	![](Images/1.App_Registration-3.New_App_Registration.png)

- Give the app a name and leave everything else default, when done click "Register"

	![](Images/1.App_Registration-4.App_Creation.png)

- Save the "Application ID" for later use

	![](Images/1.App_Registration-5.Application_ID.png)

- Create a "New client secret" in "Certificates & secrets"

	![](Images/1.App_Registration-6.New_Secret.png)

- Copy the **"Value"** of the client secret that has just been created, you won’t be able to get it if you leave that blade. If ever you didn’t get it or lost it, you will need to create a new secret and delete the existing one

	![](Images/1.App_Registration-7.Secret.png)