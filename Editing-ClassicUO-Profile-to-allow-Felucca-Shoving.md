In order to enable shoving through things with our new rules, a small change has to be done to the ClassicUO profile settings. You will use a standard text editor, such as Notepad, to do these changes.

First, find the folder where you installed the Classic UO Launcher. Inside that folder, navigate into the "ClassicUO" folder, shown below:

<img src="https://github.com/user-attachments/assets/9c4869d0-81a4-4a8b-8f08-e9f71cd307c3" width="300"/>

From within that folder, navigate into the "Data" folder, as shown here:

<img src="https://github.com/user-attachments/assets/1990c1aa-1eb3-4ce0-9231-5dcc7d13fcfe" width="300" />

From there, enter the "Profiles" folder. There, you will find a file named `default.json`:

<img src="https://github.com/user-attachments/assets/37b4cb34-9ca4-4ca6-ae8b-66bbf786939f" width="300" />

This is the default settings file. Right-Click and choose "Edit in Notepad":

<img src="https://github.com/user-attachments/assets/50037c34-e91f-4498-a2b7-97db3a2cb4e6" width="450" />

Press `Control-F` and search for `ignore_stamina_check`. Change the value from `false` to `true` as shown here:

<img src="https://github.com/user-attachments/assets/2dd2e2b5-599f-496f-b2e6-e203102f1344" width="600" />

Save the file. This will make sure all your new characters you create in the client will use this setting. If you have not created any characters before doing this change, you are done. However, if you already have created any characters, you will also need to edit their settings.

In this same directory, you will see a folder with your shard account name(s). Open that folder, and you should see a folder named `Rucci's`. Open that folder, and inside are folders for each character you may have created.

In each of those folders, look for `profile.json` and edit it in the same manner as you edited `default.json` above.