##The heroimage isn´t displayed:
Make sure that the package name of your app is the same in the
Project Structure (ex. Java/com/Schnettler/exampleUI), the android manifest (packageName, 3rd line, ex. com.schnettler.exampleUI) and in the build.gradle (ApplicationId, line 8, ex: com.schnettler.exampleUI)
![](http://i.imgur.com/wSECENQ.png) *right click and open th images in a new tab to get a bigger version of them.

##My overlays don’t get installed:
### **a) Make sure that the naming of the zip files and the Overlay apk´s is correct.<br/>**
**Zips: ThemeName_General.zip, (ThemeName_AColor.zip)<br/>**
![](http://i.imgur.com/GiUxwpn.png)
**Apk´s: ThemeName_AppWhichGotOverlayed<br/>**
Be aware: The ThemeName has to be exactly the same like the one defined in the Layers Strings (LayersName) only without spaces<br/>
![](http://i.imgur.com/BOFK4R2.png)
Example: The theme is named HeX <br/>
LayersName = “HeX” (Manifest)<br/>
Zips: HeX_General.zip, HeX_Blue.zip, HeX_Green.zip<br/>
Apk´s: HeX_Dialer.apk, HeX_Contacts.apk<br/>
<br/>
---> The beginning of the file names has to be exact the same as the ThemeName defined in the ThemeName string<br/><br/>
### **b)	Make sure that the packageNames are the same (see above)<br/>**