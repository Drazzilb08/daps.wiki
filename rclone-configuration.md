### Sync Google Drive

The Sync Google Drive process uses [RClone](https://rclone.org) to sync the posters stored on a contributors Google Drive to your server. This is achieved by the following steps.

1. Get an RClone Client ID and Secret following these [instructions](https://rclone.org/drive/#making-your-own-client-id).

2. Get a token following these instructions:

     - On your server, run `rclone config`

    ![rclone config](https://github.com/Drazzilb08/daps/assets/26662131/59ec360d-4035-456a-8d23-de41da844012)

    - Enter `n` for `n) New remote`

    - Enter a name for the new remote

    ![New Remote](https://github.com/Drazzilb08/daps/assets/26662131/6f9821af-1cd7-4319-97a1-1f716a6dde38)

    - You will be presented with a list of storage options. Enter `18` for Google Drive

    ![Storage Options](https://github.com/Drazzilb08/daps/assets/26662131/4180b9ff-8ec9-4659-9275-43adabe05e47)

    ![Enter Option 18](https://github.com/Drazzilb08/daps/assets/26662131/66d4abfd-8272-47c6-b6dd-71059387b9ec)

    - Enter your Client ID from Step 1

    ![Client ID](https://github.com/Drazzilb08/daps/assets/26662131/27e306dc-91c3-48dc-9c52-98f68fea2410)

    - Enter your Client Secret from Step 1

    ![Client Secret](https://github.com/Drazzilb08/daps/assets/26662131/420e50e7-ff56-40cb-9bbf-6437119e59de)

    - You will be presented with a list of scopes that rclone should use when requesting access from the drive. Choose either option 1 or 2

    ![Option Scope](https://github.com/Drazzilb08/daps/assets/26662131/adba8a07-e508-4638-83ed-9714ce3d0498)

    - You will be presented with an option to enter a filepath for a Service Account JSON file. It is recommended to not use this, however the process in creating a JSON file are listed at the end of these instructions. If you have elected to not use this, leave the field blank and Press Enter.

    ![Service Account File](https://github.com/Drazzilb08/daps/assets/26662131/0c7de0bf-be22-4347-8582-ef4d7eb2b1db)

    - You will be presented with an option to edit the advanced config. Select 'n' for No.

    ![Advanced Config - Select n for No](https://github.com/Drazzilb08/daps/assets/26662131/886ae7c0-2a2c-4bf7-934c-f877c5985c64)

    - You will be presented with an option to use a web browser to automatically authenticate rclone with remote. This is necessary if you are using a headless server, and is recommended even if you are not. To proceed with the recommended process, select `n` for No.

    ![Automatically authenticate rclone with remote - Select n for No](https://github.com/Drazzilb08/daps/assets/26662131/1a293b23-016e-43bf-a5c2-8098d0780273)

    - You will be provided with an an rclone authorization string which needs to be copied and pasted into the terminal of a different machine with rclone installed that also has a web browser available.

    ![Authorization String](https://github.com/Drazzilb08/daps/assets/26662131/de399c05-e80a-409d-933e-16d3536ce7d9)

    - Open a terminal or command prompt software on your different machine with rclone installed and paste the string from the last step.

    ![Paste Authorization String](https://github.com/Drazzilb08/daps/assets/26662131/703f5fb5-655e-40f5-b0c4-7951753900ad)

    - A browser window will open and you will be presented with a screen to select your Google Account to authenticate with.

    ![Google Login](https://github.com/Drazzilb08/daps/assets/26662131/a88fd7c7-bf4b-4be1-9160-a9c2c42cd714)

    - It is likely you will be presented with the following screen, where you will be required to select 'Advanced'.

    ![Select Advanced](https://github.com/Drazzilb08/daps/assets/26662131/bfc09bfc-6b08-4b8f-aa2f-75324c256185)

    - Next, click 'Go to daps (unsafe)'

    ![Select Go to daps (unsafe)](https://github.com/Drazzilb08/daps/assets/26662131/d7cd7eea-aef1-4c9c-8e67-a3326c190744)

    - You will be presented with a screen saying 'daps wants access to your Google Account'. Select 'Continue'

    ![Select Continue](https://github.com/Drazzilb08/daps/assets/26662131/d8bd5978-5a7f-4d30-80fc-006f419be894)

    - Now you will be presented with a message of 'Success! All done. 

    ![Success! All done.](https://github.com/Drazzilb08/daps/assets/26662131/b4e03fc4-0327-4929-b8e1-d00d1176a6fa)
    
    - Go back to rclone.' Now go back to the terminal or command prompt you had on your second machine and you will be provided with a long string of code. This needs to be copied between the arrows.

    ![Copy this string](https://github.com/Drazzilb08/daps/assets/26662131/9e094c51-42ea-4c1f-b6c0-94eacaec90f3)

    - Now paste the string into your server where you created the rclone config.

    ![Paste your string here](https://github.com/Drazzilb08/daps/assets/26662131/57b445ab-63e0-4b11-bff2-383f394f7cb8)

    - You will be presented with the option to configure this as a Shared Drive. Select `n` for No.

    ![Select n for No](https://github.com/Drazzilb08/daps/assets/26662131/74cac3df-7471-4d61-b0da-ae4546fc2c3b)

    - Congratulations! Your configuration is now complete. You now have to copy the `access_token` that has been provided which you need to paste into your Sync Google Drive section of the DAPS config.yaml file. All text between and including the `{}` is required.

    ![Copy the Access Token string](https://github.com/Drazzilb08/daps/assets/26662131/b8d4e0b5-03dc-4c6d-9595-e84f0f5c2f35)

    - Finally select `y`, followed by `q` to exit out of rclone.

    ![Select y followed by q](https://github.com/Drazzilb08/daps/assets/26662131/9f1d830b-3f30-4f23-b867-dabce493293d)


> Alternatively, use Google Cloud Service Account instead of token:

 - Creating and using this option will make it, so you don't need to create the token manually, but I will still strongly recommend to still add the Client ID and Client Secret and just change the token to SA, otherwise you might reach some limits.

> Instructions for creating a Google Cloud Service Account

1. To create a service account and obtain its credentials, go to the Google Developer Console.
2. You must have a project—create one if you don't.
3. Then go to "IAM & admin" -> "Service Accounts."
4. Use the "Create Service Account" button. Fill in "Service account name" and "Service account ID" with something that identifies your client.
5. Select "Create And Continue." Step 2 and 3 are optional.
6. Once created, you will need to go to the Actions of the SA -> Manage Keys and create a JSON key and save it as a file.
7. These credentials are what rclone will use for authentication. If you ever need to remove access, press the "Delete service account key" button.