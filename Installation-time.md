# Let's begin the installation!
Starting of we need to flash the OpenWRT firmware onto the router. Now there are 2 ways to flash it the first being using "x.x.x.x/fwupdate.html" and the second being using the CA support link which essentially does the same thing all it does is give you the option to manually choose an image from the web UI. We will be using the second option. Open your browser and type in the following "http://192.168.1.1/ui/1.0.99.192419/dynamic/home.html#casupport" once you have done this you will be greeted with a page looking like this:

![manual firmware install](https://user-images.githubusercontent.com/28673187/211215488-4452a1ac-4fc3-4472-ab98-cc64a1473ad5.png)

Click on choose file and select the downloaded OpenWRT firmware from my repo. Once you've chosen the file click on start. You will then get a popup asking whether you want to install the image or not. Select yes and then your screen should look like the following: 

![firmware installing](https://user-images.githubusercontent.com/28673187/211215615-64c980e4-9768-489e-8671-165ddfb7a298.png)

Upon completion of OpenWRT installing on your router it will then prompt for a reboot which looks like this:

![router rebooting](https://user-images.githubusercontent.com/28673187/211215660-006c4504-fbcf-4f7b-b017-417cc719ac2d.png)

Please allow 5 minutes for the router to reboot. Once 5 minutes has passed the router should now have booted into the OpenWRT firmware. To access the interface for OpenWRT the default IP is 192.168.1.1. You will be greeted with a bare bones login page looking like this:

![openwrt luci login](https://user-images.githubusercontent.com/28673187/211215802-be614266-364c-49b1-9391-2cb043929d97.png)

What we want to do here is login, the default username and password for the router will be 'root'. Once logged in you will enter a page that has a status overview of the router which looks like this:

![LuCi screen after logging in](https://user-images.githubusercontent.com/28673187/211215863-9e2035ea-53b0-404b-a0ea-9b1d26b93cb2.png)

We do not need to do anything on the UI of OpenWRT. But now we need to use PuTTY to SSH into the router. This is pretty simple to setup all you need to do is enter the IP of the router. Here is what it should look like:

![putty setup](https://user-images.githubusercontent.com/28673187/211215964-31595fbf-e421-4e75-a97f-61cf1b742d4b.png)

Once you have setup PuTTY to connect to the router it will throw a prompt which will ask you to trust the host being the router, go ahead and press accept. It looks something like this:

![putty security alety](https://user-images.githubusercontent.com/28673187/211216031-d40f92f7-16ea-4868-a46a-e4469e5cc0db.png)

Once you have connected to the router, the PuTTY window will update and show the OpenWRT SSH splash screen which looks like this:

![putty login](https://user-images.githubusercontent.com/28673187/211216099-a1b28e07-bac9-4b0c-a8a6-05003d5daf02.png)

Now here comes the second program which we need to use to transfer the retail Linksys image onto the routers internal storage temporarily. WinSCP is the program I used to transfer the retail image. Upon opening WinSCP it will require you to enter the routers ip which is 192.168.1.1 you will also need to enter the username and password which is 'root'. The setup is similar to PuTTY's setup. Your screen should look something like this:

![winscp login](https://user-images.githubusercontent.com/28673187/211216268-b4e99883-1a47-4560-89ab-4b51707c4231.png)

Similarly to PuTTY, WinSCP will ask to verify you want to connect to the host (router). Press Yes. It will look like this:

![winscp login auth](https://user-images.githubusercontent.com/28673187/211216345-7cfd8518-cc01-4ab8-8e51-ca1560aa91fb.png)

Once logged into the router via WinSCP you will be greeted with the directory of both your PC and the routers internal storage which looks like this:

![winscp root](https://user-images.githubusercontent.com/28673187/211216409-45c24db7-58e2-4547-b931-e7b3d2e41f70.png)

Now from here you need to locate the retail firmware which can be done by navigating to the location of the downloaded firmware using the left pane of WinSCP. Once you have located the firmware on the right hand side pane on WinSCP you need to enter the /tmp folder this is easily done by double clicking the folder named 'tmp' on the right hand side pane. Once you have opened the /tmp folder all you need to do is drag and drop the firmware from the downloaded location to the tmp folder. It will upload the firmware image onto the routers storage and look like this:

![winscp transfer](https://user-images.githubusercontent.com/28673187/211216601-0d7f466f-52ae-4883-84f9-717cd1a0b23f.png)

Once the firmware has been uploaded to the router we need to verify that it has transferred. We can do this by switching back to PuTTY and entering the following " cd /tmp " and then " ls -a ". What you should see is the firmware image listed in the tmp directory which looks like this:

![verifying image has transferred](https://user-images.githubusercontent.com/28673187/211216808-4806d1b7-c652-4143-8ad6-8a4bfdda6609.png)

Now what we want to do after verifying the image has been transferred is to change our directory back to the root folder which can be done using " cd /root " It will look like this:

![going back to root directory](https://user-images.githubusercontent.com/28673187/211216956-2455092a-f518-4ded-a8f5-80c9244dcefb.png)

Now what we need to do from here is assign a variable for the firmware that we have uploaded to the router. Reason being is that we will call this variable when we install the firmware. To do this all you need to do is type " FIRMWARE_IMAGE=/tmp/CHANGETONAMEOFFIRWMARE.img " replace 'CHANGETONAMEOFFIRWMARE.img' to the name of the firmware you have uploaded to the router. Your screen should look like this:

![assgining variable to image](https://user-images.githubusercontent.com/28673187/211217202-519f41fc-5f83-49de-a7b4-d99f06576618.png)

Once that has been done now we get to flashing back the retail Linksys firmware! To do this there are a few commands which you need to enter in PuTTY these commands will erase the data on these partitions replacing them with retail firmware data. Enter the following commands:

* mtd erase alt_rootfs
* mtd write $FIRMWARE_IMAGE alt_rootfs
* mtd erase alt_kernel
* mtd write $FIRMWARE_IMAGE alt_kernel

* mtd erase rootfs
* mtd write $FIRMWARE_IMAGE rootfs
* mtd erase kernel
* mtd write $FIRMWARE_IMAGE kernel

It should look like this:

![flashing retail image on openwrt ssh](https://user-images.githubusercontent.com/28673187/211217410-d952ccf6-b5b8-41e3-8689-5b917246e5ad.png)

Once done type in reboot in PuTTY, this will reboot the router and terminate the connection on PuTTY. It will look like this:

![reboot openwrt](https://user-images.githubusercontent.com/28673187/211217454-085412f1-57c2-405f-9d94-3607904d04b4.png)

Once done what I did was hard reset the router by pressing and holding the red button on the underneath of the router. Once that is done you should be able to enter the setup for the router via 192.168.1.1 and just like that you are now running the latest Linksys retail firmware. You now can flash retail firmware via 192.168.1.1/fwupdate.html without getting the unable to flash retail firmware error!

![firmware latest update shown](https://user-images.githubusercontent.com/28673187/211217585-95fca650-adc1-4d86-9a21-5b9f930a95f1.png)



 



























