
The Allegro Tab Converter is a software that allows the user to input a .txt or a simple text containing a guitar, bass, or drum tablature for a song and produces a .mxl file. This file can be used for sharing sheet music files between applications, and for archiving sheet music files for use in the future. You can count on MXL files being readable and usable by a wide range of music notation applications, now and in the future. MXL complements the native file formats used by Finale and other programs, which are designed for rapid, interactive use. Just as MP3 files have become synonymous with sharing recorded music, MXL files have become the standard for sharing interactive sheet music. With MXL you can create music in one program and share your results – back and forth – with people using other programs. Currently, it is only accessible via desktop computers.

### Table of Contents
* [Getting Started](#Getting-Started)
  - [The Application](#The-Application)
  - [The Browse Button](#The-Browse-Button)
  - [The Convert Button](#The-Convert-Button)
  - [The Save File Button](#The-Save-File-Button)
* [Using Allegro Tab Converter](#Using-Allegro-Tab-Converter)
  - [Importing the project](#Importing-the-project)
  - [Running the Application as a Java Application](#Running-the-Application-as-a-Java-Application)
  - [Running the Application as a Gradle Project](#Running-the-Application-as-a-Gradle-Project)
  - [Running the Application Manually](#Running-the-Application-Manually)
* [Contact Information](#Contact-Information)

## Getting Started

Before we get started, make sure your device is compatible with this application. The system requirements is as follows:
* Windows
  - Java SE 13 or higher
  - Windows Vista or higher
* MAC OS X
  - Intel-based Mac running Mac OS X 10.8.3+, 10.9+
  - Administrator privileges for installation
  - 64 bit-browser

### The Application

This desktop application is user friendly and very simple to use. It consists of three buttons, each having a specific function. Please note that the application does not store any data provided, and it cannot access any file other than the one provided by you. Using it will not corrupt any file in your system. The downloaded file will not contain any virus of any sort, and it will not corrupt your system. It also does not contain any element that might affect your eyesight. The application currently supports guitar and bass tablatures only.

![image](https://user-images.githubusercontent.com/48979024/109775434-81240400-7bcf-11eb-8984-16d1e81f239b.png)

### The Browse Button

The **‘Browse File’** button is self explanatory: once you click on it, it should open your file explorer and should ask you to choose a file. You can always close the file explorer if you do not wish to choose a file.

![image](https://user-images.githubusercontent.com/48979024/109775534-9dc03c00-7bcf-11eb-9be6-cafde6740cb6.png)

Once you choose a file, the application should display that file on the text box as well as the path of the file as shown in the picture. You can edit your file on the text box if you wish to change something. The User Interface also displays the instrument to which the tablature belongs. If you decide to browse again, the text box will clear, and it will show the file that was recently browsed.

![image](https://user-images.githubusercontent.com/48979024/109775620-bcbece00-7bcf-11eb-9b79-9f0cd1a55d0f.png)

**NOTE:** You can also choose to not browse a file if you do not have one. You can simply just copy the tablature and paste it on the left textbox. You can change your tablature on the text box. This method will not display what instrument the tablature belongs to until you click on the convert button.

### The Convert Button

The **'Convert'** button converts the text tablature that was browsed using the browse button, or the text tablature that was pasted on the textbox and converts it to the corresponding MXL file. If you pasted the text tablature, then the convert button detects the instrument. It displays the converted file on the textbox to your right. **It does not save the file on your computer**. Also, you can notice that the **‘Save File’** button was disabled before, but now its enabled.

![image](https://user-images.githubusercontent.com/48979024/109776055-30f97180-7bd0-11eb-8445-916caa7432db.png)

If you attempt to convert without browsing for a file or pasting a text tablature, the application will give you an error alert.

![image](https://user-images.githubusercontent.com/48979024/109776109-3e166080-7bd0-11eb-9c15-8fd59347441a.png)

### The Save File Button

The ‘Save File’ button opens up a window that allows you to choose the location at which you would like your file to be saved. The save button is enabled only after you see the converted MXL file on the right text box.

![image](https://user-images.githubusercontent.com/48979024/109776204-571f1180-7bd0-11eb-98fb-36c2890f6cbd.png)

After you save your file in your device, it gives you a confirmation alert telling you that it has been saved.

![image](https://user-images.githubusercontent.com/48979024/109776264-64d49700-7bd0-11eb-8d35-a6c1f64ab8d1.png)

You will also be asked if you would like to save the file before you close the application. This feature was implemented in case you paste a text tablature on the text box, make changes, and forget to save it to your computer.

![image](https://user-images.githubusercontent.com/48979024/111554370-9a46bc00-875c-11eb-9d88-9d7cda49c7ed.png)

If you click on yes, it opens up the file explorer and asks for the location in which you would like to save the file. If you click on no, it closes the application. If you click on cancel, it cancels the operation and the application stays open.

## Using Allegro Tab Converter

### Importing the project

The ATC project will function on your system using eclipse. To ensure that the project is being imported correctly follow these instructions:

* Download Eclipse. The latest version of eclipse is provided here [https://www.eclipse.org/downloads/](https://www.eclipse.org/downloads/).
* Once eclipse is installed, open the application, and find a suitable workspace to work in.
* Now click file, then import in the top left corner.

![image](https://user-images.githubusercontent.com/48979024/109778180-85055580-7bd2-11eb-805a-d85308c9cbb4.png)

* A window will pop with the different import options. Select **“Projects from Git”**.

![image](https://user-images.githubusercontent.com/48979024/109778254-98b0bc00-7bd2-11eb-9702-c017c8cbc2df.png)

* Now click on **“Clone URI”**

![image](https://user-images.githubusercontent.com/48979024/109778326-b120d680-7bd2-11eb-9cbc-313558f33e55.png)

* After this, the source git repository will be brought up. In the URI section paste in the following link: [https://github.com/RafaelDolores/EECS2311_GROUP5_TAB_TO_MUSICXML](https://github.com/RafaelDolores/EECS2311_GROUP5_TAB_TO_MUSICXML).

![image](https://user-images.githubusercontent.com/48979024/109778482-dd3c5780-7bd2-11eb-96f6-94e897cd3a60.png)

* Now at the bottom, for Authentication enter in your GitHub Username and password. Clicking the “Store in Secure Store” will ensure eclipse will save your credentials for future use.

![image](https://user-images.githubusercontent.com/48979024/109778547-f2b18180-7bd2-11eb-9750-6759ddebc31c.png)

* Once you click next, the different branches will appear on screen. For this project to work the master branch must be imported.

![image](https://user-images.githubusercontent.com/48979024/109778612-05c45180-7bd3-11eb-9ee6-280e028c5668.png)

* Once that is done, click next and now you must select a suitable directory to save this project.

![image](https://user-images.githubusercontent.com/48979024/109778659-15439a80-7bd3-11eb-919a-8a7ef24bc771.png)

* After this is completed, click next and then finish. The project is successfully imported.

### Running the Application as a Java Application

* To run the project open **“TAB_TO_XML”**, then click on **“Gradle”** and then **“Refresh Gradle”**.

![image](https://user-images.githubusercontent.com/48979024/109778858-4f14a100-7bd3-11eb-95ca-9bf9ba1293ad.png)

* After you do that, open the package called **“Interface”** and right click on **“Runner.java”**. Then click **“Run as Java Application”**, and you will be able to run the application. 

![image](https://user-images.githubusercontent.com/48979024/109778959-723f5080-7bd3-11eb-9ec8-93cd4236497a.png)

### Running the Application as a Gradle Project

* To run the project as a Gradle Project, you must first refresh Gradle as mentioned in the section above. 
* After that, you must right click on the project, hover on **“Run As..”** and click on **“Run Configurations”**.

![image](https://user-images.githubusercontent.com/48979024/109779126-a0bd2b80-7bd3-11eb-9e9b-fdfbb0aaaf35.png)

* A new window will open. Scroll all the way to the top and select “Gradle Tasks” and make a new launch configuration.

![image](https://user-images.githubusercontent.com/48979024/109779188-b16da180-7bd3-11eb-83ae-887d25db4b49.png)

* Once you make a new configuration, click on workspace, and choose this project, that is, **TAB_TO_XML**.

![image](https://user-images.githubusercontent.com/48979024/109779278-c813f880-7bd3-11eb-81c2-2c8e9733e16f.png)

* Once you run, the Gradle Execution tab should open up and there should be a Gradle Tasks tab at the bottom where the console is generally located. If in any case you do not see Gradle Tasks or Gradle Execution, then you can click on Window --> Show View --> Other --> Gradle --> Gradle Tasks/Gradle Execution on Eclipse.

![image](https://user-images.githubusercontent.com/48979024/109779390-e7128a80-7bd3-11eb-81ff-1af6ac1632de.png)

* Once you get Gradle Tasks onto your screen, just drop down **“applications”** and click on run. If that does not work for some reason, then you can drop down **“build”** and build the project first before running.

![image](https://user-images.githubusercontent.com/48979024/109779490-00b3d200-7bd4-11eb-82a5-8e837bac66dd.png)

### Running the Application Manually

If you get the warning “Error: JavaFX runtime components are missing” after trying the above mentioned steps, then you must import Javafx separately. Follow these steps to resolve this problem: 
* Download Javafx and extract it in a location.
* In Eclipse go to Window, preferences, Java, Build path, User Library.
* Click New and then enter “javafx”.
* Now click on it and then click on add external jars.
* Now open the javafx folder and click on bins.
* Now highlight all the jar files except the zip file at the bottom.
* Click apply. Now right click on the project and go to build path and then configure build path.
* Click on class path and then click add library.
* Click on user library and then select javafx.
* Apply the following.
* The last step is to click on “run configuration” from the run drop down list.
* You will then see “Arguments” and after clicking this “VM Arguments” at the bottom.In that field type in the path to the javafx folder. 
* As an example --module-path "C:\Users\moham\Downloads\javafx-sdk-15.0.1\lib" --add-modules javafx.controls,javafx.fxml.
* Click apply. Now the problem should be solved.


## Contact Information

If you have any questions, concerns or comments regarding the software or its functionalities, or any complaints regarding it, please feel free to contact any one of the developers:

**Shawn Verma** – [vermas@my.yorku.ca](vermas@my.yorku.ca)  


**Junhyeong Park** – [oakr0414@my.yorku.ca](oakr0414@my.yorku.ca)

 
**Mohammed Fulwala** – [momo01@my.yorku.ca](momo01@my.yorku.ca)

  
**Rafael Dolores** – [rafd47@my.yorku.ca](rafd47@my.yorku.ca)

 
**Yashraj Rathore** – [yash187@my.yorku.ca](yash187@my.yorku.ca) 
