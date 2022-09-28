### 1. App Registration

The first element required is an App Registration in order to get access to Azure API. The app is created with no specific permissions beside the default ones and does not even require a Redirect URI. Later we will give access to some elements to this App so that a script can modify them using the Azure API.

- Go to Azure Portal ([Portal](https://portal.azure.com/))

- Select the relevant tenant

	![1 App_Registration-1 Select_Tenant](https://user-images.githubusercontent.com/4635377/192657593-ee0f91ab-b7d5-455d-bab2-333835873828.png)


- Select "App registrations"

	![1 App_Registration-2 App_Registration](https://user-images.githubusercontent.com/4635377/192657628-c57dc69b-584d-4264-ba40-e1a71897aab7.png)


- Click "New registration"

	![1 App_Registration-3 New_App_Registration](https://user-images.githubusercontent.com/4635377/192657645-6b733ea8-707c-486b-85f7-63bc2b226782.png)


- Give the app a name and leave everything else default, when done click "Register"

	![1 App_Registration-4 App_Creation](https://user-images.githubusercontent.com/4635377/192657667-77d845b4-aee8-4a1d-9a57-242289b02d4f.png)


- Save the "Application ID" for later use

	![1 App_Registration-5 Application_ID](https://user-images.githubusercontent.com/4635377/192657687-868567a4-a166-421c-a564-da0d589e7f89.png)


- Create a "New client secret" in "Certificates & secrets"

	![1 App_Registration-6 New_Secret](https://user-images.githubusercontent.com/4635377/192657708-4ddd5925-fe8e-47ea-be7f-ec68252405c1.png)


- Copy the **"Value"** of the client secret that has just been created, you won’t be able to get it if you leave that blade. If ever you didn’t get it or lost it, you will need to create a new secret and delete the existing one

	![1 App_Registration-7 Secret](https://user-images.githubusercontent.com/4635377/192657728-f6d751d4-731a-4aee-960b-c5e0c6dd8207.png)
