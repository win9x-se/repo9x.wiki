(THIS GUIDE NEEDS TO BE FIXED, DAMMIT)

(I couldn't get NO$GBA going for this, so I'm gonna use my phone for the DSi segments.)

Part 1: The Required Junk

First, we're gonna need this program for Windows that we will use to decrypt the DSiWare.

https://mega.nz/#!ZSgi0LjS!eoXKoXEavAYGRHFbEcQSb_-JQowozBHnAC2DQ08uVWQ

Also, you'll need a DSi and SD card. The max size for SD cards is 32GB according to Nintendo, but any size below that will work. I personally used a 2GB card for this guide.

Step 2: Dumpin' time!

Let's start by grabbing some of the DSiWare we want. We'll start by going into System Settings.
![](https://github.com/win9x-se/repo9x/blob/master/IMG_3296.JPG)

I'm going to use Flipnote Studio as an example.
Navigate to Data Management, and copy the DSiWare you want onto the SD card.
![](https://github.com/win9x-se/repo9x/blob/master/IMG_3301.JPG)


Step 3: Decryption

Get out the DSiWare Decryptor we got at the beginning of the guide, and insert your SD card into the computer.
On the SD, navigate to private\ds\title. In there, you should have a .bin file for every DSiWare you copied to the SD card.
![](https://github.com/win9x-se/repo9x/blob/master/Annotation%202019-07-03%20154414.png)

Now, open a separate window with the dsi_srl_extract.exe file, and drag your .bin into it.

![](https://github.com/win9x-se/repo9x/blob/master/guide.gif)


Step 4: GM9 Time

Put the converted .nds file onto the root of your 3DS' SD card, and boot GodMode9.
In GM9, select the .nds file, then NDS image options, then Build CIA from file.

![](https://github.com/win9x-se/repo9x/blob/master/snap_190703193013.png)

Now, boot FBI, navigate to gm9\out and install the CIA. It's as slightly convoluted as that.
Now, keep in mind that certain things either won't work, or will need hex editing. Most of that stuff is system software, though. If people want it, I'll write another one. Until then, thanks for reading!
-win9x

