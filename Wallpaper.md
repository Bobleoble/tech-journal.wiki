# Wallpaper Policy
## Wallpaper Image Share
* Create a folder on mgmt01's C: drive.
* Place an image of your choice in that folder.
* Right the folder, and go to Properties > Sharing, and select **Share**.
* Ensure everybody has Read access, and select share.
## Creating the Wallpaper Policy
* Right click it, 
* There doesn't need to be an Organization Unit active here, as only the wks01, wks02, and mgmt01 machines have visible desktops.
* Open the Group Policy Manager, and right click **unlucky.local**.  Select **Create a GPO in this domain, and Link it here...**.
* Name it whatever.  Right click it and **Edit**.
* User Configuration > Administrative Templates > Desktop > Desktop.  Double click **Desktop Wallpaper**.
* **Enable** it.  For the Wallpaper Name, enter the network share path from the previous stage, and add the image file itself.  For example **//MGMT01-UNLUCKY/Wallpaper/wallpaper.jpg**.