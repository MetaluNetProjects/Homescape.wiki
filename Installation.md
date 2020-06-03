For an android device, you have to install the apk which is on the github, and the best thing is that after having cloned the whole project on your hard drive, you can launch the syncPatchesToDevice.sh script which will update the apk of the github (which is rather old) to have the last version, to do this you will have to install ADB to chat your Android, then configure your android as a developer, and activate the debugging usb, after you plug it into your computer, launch the script in console, accept permissions etc, and presto ... you will have a brand new Homescape!

For the hacker, or to watch how it works inside, or use it with the mouse with your good sound card and your good microphone to make crazy sounds, or even if you want to help us improve the model, the best is to launch it with pure data (a recent PD is better).

From pd you have to open: 0EditMaster.pd
but for it to work, you have to go to Help / installer_des_objets_supplémentaires, type the name of the missing libraries, and install them one by one (you obviously have to have a network ...)

you must therefore install the following libraries: zexy, creb, moonlib, iemlib, cyclone, maxlib, abl_link ~, and pof. (we see those in the "declare" in 0EditMaster.pd)

And normally, when we relaunch all the contraption, you should hear my sweet voice say to you: "Welcome to Homescape" (in french!)!
If there are lots of errors on the console like couldn't create "something", it means that a library is missing ...

It would be really cool if one of you managed to install it, we would love to have feedback! and then it's a pretty funny app, which you can even play with children, or old people!