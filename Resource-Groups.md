# 2. Resource Groups

A resource group is used to group different features of Azure together and we will use it to give special permissions to the App created at the previous step so that the script used to automate the changes in the alert can work.

- Click Home and click "Resource groups" (or search if it’s not on your recent resources)

	![2 Resource_Groups-1 Resource_groups](https://user-images.githubusercontent.com/4635377/192657841-76e3bcc0-d9b6-4a52-8278-2d38b016246f.png)

- Click "Create" to create a new Resource group

	![2 Resource_Groups-2 Create_Resource_group](https://user-images.githubusercontent.com/4635377/192657879-87841874-a584-4363-b62f-c5deaa46ed07.png)

- Give it a name and assign it to a region and a subscription and click "Review + Create" and "Create"

	![2 Resource_Groups-3 Resource_group_infos](https://user-images.githubusercontent.com/4635377/192657897-0f0841a5-2969-480f-bbdb-376d3eec2542.png)

We need to give the App Registration access to the Resource Group to modify the Alert Rule (created later) through the API using an automation.

- This is what the permission model looks like once everything is in place

	![2 Resource_Groups-3bis Permissions](https://user-images.githubusercontent.com/4635377/192657952-f8cd9f49-86da-4331-945d-da31051a8b62.png)

- In the resource group you created, click "Access control (IAM)"

	![2 Resource_Groups-4 Access_control](https://user-images.githubusercontent.com/4635377/192657983-5d6bda66-dfcd-44e3-8374-4c449f0e1048.png)

- Click "Add role assignment" in "Grant access to this resource"

	![2 Resource_Groups-5 Role_Assignment](https://user-images.githubusercontent.com/4635377/192658002-03b97fea-69de-4163-922c-f2da0ddf3894.png)

- In the search field type "Monitoring Contributor" and select "Monitoring Contributor" in the list. Click "Next"

	![2 Resource_Groups-6 Role_selection](https://user-images.githubusercontent.com/4635377/192658015-90b33bde-121d-4ef6-9dd7-bde2b666986b.png)

- In "Members" click "+ Select members" and in the blade on the right search for the App Registration name (see above). Click "Select"

	![2 Resource_Groups-7 Find_app](https://user-images.githubusercontent.com/4635377/192658030-c06d50c0-4d81-4854-b23d-d4d02c41dfb9.png)

- Once the app has been added, click "Review + Assign" and "Review + Assign"

	![2 Resource_Groups-8 Assign](https://user-images.githubusercontent.com/4635377/192658063-71c0abce-adc8-45ed-b6e4-b548252164d5.png)


This assignment will be inherited by the Logs Analytics workspace and the Alert Rule created later