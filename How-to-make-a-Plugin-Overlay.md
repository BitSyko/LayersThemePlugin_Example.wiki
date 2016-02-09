## Make a Plugin Overlay: Plugin Version 1.1 (22.07.15)
### Get Android Studio
* Download Android Studio and the Android SDK from: https://developer.android.com/sdk/index.html
* Install Android Studio

### Get the example Plugin and open it
* Download the latest example Project from: https://github.com/BitSyko/LayersThemePlugin_Example/releases
* Open Android Studio, click one File, import project. Select the downloaded project.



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

### Add Images to the App
* Open the drawable folder of the project in a file explorer. Its located under: app\src\main\res\drawable-xxhdpi
* Change the following images to the ones you want to use in your plugin: 
  * **heroimage.png**:
    *  An image displayed at the top of your themes page (dimensions should be about 1598*1052)<br/>
![alt Tag](https://cloud.githubusercontent.com/assets/10466533/8214333/cbb509ba-1528-11e5-9d4c-1e6a6514a474.png) <br/> <br/>
  * **icon:** 
    * An icon displayed in the overlay chooser of the Layers Manager
![alt tag](https://cloud.githubusercontent.com/assets/10466533/8214403/435d392e-1529-11e5-8c83-fb111d3a9fe5.png) <br/> <br/>
  * **screenshots:**
    * Screenshots visible on your themes installation page (height about 750px), use as much as you want, name them like screenshot1, screenshot2, screenshot3,....
![alt tag](https://cloud.githubusercontent.com/assets/10466533/8214474/ce3e376e-1529-11e5-856a-35061c15e069.png) <br/> <br/>

### Name your Overlay apk´s and Zips
* How to name the Overlay apk´s:
    ThemeName_OverlayName.apk (ThemeName: Name of the theme as defined in the strings.xml, OverlayName: Name of the Overlay (Use _ instead of spaces)

Choose how you want to "order" your theme.
*There are 3 possibilities of how to display your Overlay(s)
 a) General Overlays category:
     a) Normally in a list, only one style/color per Overlay --> Copy all Overlays in a zip called ThemeName_General.zip
     b) Add a style/color picker to a single Overlay  --> Create a folder for each color/style you want to use for the Overlay, put the matching Overlay in that folder. Copy the folder into a zip named ThemeName_OverlayName.zip

b) Stile specific Overlays Category
     a) Add a style/color picker which applies to all Overlays in that category ---> Put all Overlays into zip´s called ThemeName_Style/Color.zip


###Move your zips to the right folder
* In a file explorer open the location where you have to put the Overlays: **app\src\main\assets\Files**
* Copy the zips to that folder

### Change the package Name of your Project

* **1. Change Package Name in the project structure:**
  * Look at the **project panel** in android studio (the one on the left). 
  * In the top right corner you will see a little **gear icon**. 
  * Click on it.
  * in the dialog which opens click on **Compact Empty Middle Packages**.
  * Select the **schnettler folder** (in JAVA/com/ and rightclick it. 
  * Choose **refactor** and then **rename**.
  * A warning window will pop up. Just click on **Rename package**.
  * Enter the desired first part of your package name and click refactor.
  * At the bottom of the screen a refactoring preview will appear. Just click on **DO REFACTOR** at the left corner. <br/> <br/>
  * Do the same with the exampleUi folder, name it like your desired second part of the packagename 

* **2. Change package Name in the build.gradle file**
  * Open the build.gradle file
  * Change the **applicationId** according to your package name (line 8.)

### You are ready. Build and sign your project

###Encountered any problems?

* Have a look at the [often encountered problems](https://github.com/BitSyko/LayersThemePlugin_Example/wiki/Often-Encountered-problems) part of this wiki
* Message me on Hangouts and I will try to help you