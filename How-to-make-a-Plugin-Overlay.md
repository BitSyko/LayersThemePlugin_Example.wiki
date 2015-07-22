### Get Android Studio
* Download Android Studio and the Android SDK from: https://developer.android.com/sdk/index.html
* Install Android Studio

### Get the example Plugin and open it
* Download the latest example Project from: https://github.com/BitSyko/LayersThemePlugin_Example/releases
* Open Android Studio, click one File, import project. Select the downloaded project.

### Changes to the Android Manifest
* Inside Android Studio find the **AndroidManifest.xml** file and Open it.
* Inside the Android Manifest have a look for the **android:sharedUserId="android.uid.ExampleUi"** line (should be **line 6.**)
* **Remove** the **"ExampleUi"** and **change** it to your **themes Name** (I will use my theme (HeX) as an example: android:sharedUserId="android.uid.HeX"

### String Changes
* Navigate to the **strings.xml** file which is located at **app/values/strings.xml**
* Change the following Strings according to yout Theme: <br/><br/>
  * **ThemeName**: 
     * This is the Name of your Theme. 
     * BE AWARE: It has to be the same as the name you will use later to name your Overlay apk´s and zips <br/><br/>
  * **ThemeAuthor:**
     * Your name<br/><br/>
  * **ThemeDescription:**
     * A short description of you theme. 
     * For example a slogan.
     * Example: HeX - simple but beautiful<br/><br/>
  * **Theme Changelog:**
     * A short summary of whats new since the last update.<br/><br/>
  * **NormalOverlayNames:**
     * Names of the apps overlayed by a normal Overlay. 
     * Normal Overlays are the Overlays which are only available in one color. 
     * KEEP EMPTY IF YOU DONT HAVE ANY NORMAL OVERLAYS<br/><br/>
  * **StyleSpecificOverlayNames:** OPTIONAL
     * Names of apps overlayed by overlays available in different Styles 
     * Style specific Overlays are Overlays which are available in for example different colors or different Styles
     * KEEP EMPTY IF YOU DONT HAVE ANY STYLE SPECIFIC OVERLAYS<br/><br/>
  * **Styles:** OPTIONAL
     * Styles available for the stylespecific Overlays
     * For example different colors
     * KEEP EMPTY IF YOU DONT HAVE ANY STYLE SPECIFIC OVERLAYS<br/><br/>

### Add Images to the App
* Open the drawable folder of the project in a file explorer. Its located under: app\src\main\res\drawable-xxhdpi
* Change the following images to the ones you want to use in your plugin: 
  * **heroimage.png**:
    *  An image displayed at the top of your themes page (dimensions should be about 1598*1052)
![alt Tag](https://cloud.githubusercontent.com/assets/10466533/8214333/cbb509ba-1528-11e5-9d4c-1e6a6514a474.png) <br/> <br/>
  * **icon:** 
    * An icon displayed in the overlay chooser of the Layers Manager
![alt tag](https://cloud.githubusercontent.com/assets/10466533/8214403/435d392e-1529-11e5-8c83-fb111d3a9fe5.png) <br/> <br/>
  * **screenshot1,2,3:**
    * Screenshots visible on your themes installation page (height about 750px)
![alt tag](https://cloud.githubusercontent.com/assets/10466533/8214474/ce3e376e-1529-11e5-856a-35061c15e069.png) <br/> <br/>

### Name your Overlay apk´s and Zips
* In a file explorer open the location where you have to put the Overlays: **app\src\main\assets\Files**
* **How to name the apk´s:**
  * ThemeName_OverlayedAppNameWithoutSpaces.apk
    * ThemeName: The same as the themename you put in the string.xml file (but without spaces). If it isnt the same as in strings.xml the Plugin won´t work.
    * OverlayedAppNameWithoutSpaces: The app Overlayed by the Overlay, without spaces (it has to be somewhere defined in the strings.xml file too)
    * Example: HeX_PlayStore.apk