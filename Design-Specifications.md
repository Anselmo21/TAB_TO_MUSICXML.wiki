This application has been organized through various models, which when put together, completes an instrument. We have repeated this procedure for a Drum, Guitar, and a Bass, which will be explained in detail below.

### Table of Contents
* [Introduction](#Introduction)
* [System Overview](#System-Overview)
  - [System Architecture](#System-Architecture)
  - [Data Design](#Data-Design)
* [Human Interface Design](#Human-Interface-Design)
* [Requirements](#Requirements)

## Introduction
This document is for the software system, Allegro Tab Converter, which converts a guitar, drum, or bass text tablature into a musicXML file, which can be used to play music in various softwares (eg: MuseScore) and websites (eg: SoundSlice). This software was created because there was no simple way to convert a text tablature for an instrument into the desired file type, which is the musicXML file. There are ways to convert it, but it was long and inefficient for the user. The purpose of this document is to break the system down into smaller components and describe them. This includes the Graphic User Interface and its components, as well as the process involved in parsing the tablature into a musicXML file. These are the two main parts that encompasses everything about the software, and you can read all about it in the sections to come. 

## System Overview
This system, as of now, only supports three instruments, namely: Drums, Guitar, and Bass Guitar. We shall discuss the process involved in the parsing of these instruments below.

### System Architecture
This section explains the entire architecture of the internal part of this software system, which is basically the parser. We shall first start with the guitar and bass guitar. The guitar is one instrument, which has six strings, with each string producing a different tune. As seen in the image below, we have a bunch of classes called Parts, Score Partwise, and many others. MusicXML is a type of xml file, and we need certain components of the xml file, which is why we created these classes. They are nothing more but models. We need these models because we are using a library called JacksonXML, which can be used to generate XML files as long as the models are being created for the components of the XML file. 
Now, these classes that are referred to as models contain fields, and their getter and setter methods. They are the elements for the XML tags. For example, as shown below, the pitch tag consists of step, and octave.

![image](https://user-images.githubusercontent.com/48979024/113227921-bd479480-9261-11eb-9aef-df817571c734.png)

If you look at the class diagram below, you will notice that the class Pitch has two fields, step and octave, which are Strings, and their getter and setter methods (which have not been shown due to space limitations). You can assume that for every field shown in the diagram below, we have their getter and setter methods as well.

![image](https://user-images.githubusercontent.com/48979024/113187268-a46dbd80-9226-11eb-8c6d-11612efb4646.png)

The bass guitar xml file has the same components as the guitar xml file, so this document will not go in detail about it. The guitar and the bass guitar are the same, except for a couple of minor differences, such as the octave of the notes, and the number of strings in the bass. The music theory is a bit different, but otherwise the same model can be used for the bass as well. For this software system, we have created a different package for the Bass Model. The purpose is so that we can add any feature that is unique to the Bass only in the future, if we decide to do so.

The Drums is an interesting case, since it consists of most of the features of the guitar. However, unlike the Bass Guitar, it has major differences in its xml file. As mentioned above, the guitar has six strings, each string with a different tune. For the drum, we have multiple instruments combined together, which makes it complicated. The diagram shown below consist of the extra classes that must be implemented in the model in order to construct the xml file.  

![image](https://user-images.githubusercontent.com/48979024/113225853-ae121800-925c-11eb-997c-537e4126eccd.png)

These classes on their own wont be able to generate the XML file, which is why we need more classes. In these classes, we will create objects of these classes and map them together to form an xml file. All of this is possible because of the JacksonXML library. 

![image](https://user-images.githubusercontent.com/48979024/113230444-01896380-9267-11eb-90ee-b3fd45d505b8.png)

In the image above, we have three main classes that we use to parse the information in the text tablature. We need information such as the octave of a fret, the duration of a note, the division of the tablature, the state of a beam in a drum, et cetera. These are just a couple of things we need so that we can assign values to each field and generate a proper xml file. The parsing of information is being done by the GuitarParser, DParser, and BParser classes, while the XML file is being generated in the class called App. 
In the App class, we call methods from the parser class of the respective instrument, and get the required information we need to fill up the fields, which we then assign as we create the objects of each class. 

### Data Design
This software does not have a database which stores any data. It is designed in such a way that you can input a tablature, get its xml file, save that file, save any edits made to the input file, and that is about it. Any data inputted in the system is lost as soon as the application ends if not saved on the user's device. 

### Human Interface Design
The Graphic User Interface (GUI) for this system has been designed using the JavaFX library. There are two classes as shown below.

![image](https://user-images.githubusercontent.com/48979024/113231823-0e5b8680-926a-11eb-98a6-138af784db0b.png)

The Runner class is the main class that launches the application. In this class, we decide the size of the application, and attach the FXML file as well as the CSS file to the stage of the application.
The Controller class is the class where each and every component of the GUI is defined as fields, and the methods in this class handles every action event of the application. An action event is basically any event that occurs by the actions of the user. During these action events, a specific series of actions are implemented by a click of a button, or by typing something on a textbox. 
The GUI has two text boxes, one where the user can paste a tablature if they do not have a file. It is also a place where the user can edit any note or add something in the tablature. The second textbox cannot be edited, and is there for the user to be able to view the generated XML file. The system consists of three buttons: Browse File, Convert, Save Edits and Save File, which, by the name, is self explanatory.

A diagram showing how the GUI is connected with the Parser classes, and the series of events that take place to create the XML file is shown below. It is a large diagram, which is why I advise the reader to zoom in for the series of events to be visible and easy to read.

![image](https://user-images.githubusercontent.com/48979024/113232610-7fe80480-926b-11eb-9fd3-46392d8fbd89.png)

We used an application called SceneBuilder, which is an interactive and intuitive application that can be used to create a GUI.  

## Requirements
To know more about the system requirements for this software, please look at the [Systems Requirements Document](https://github.com/RafaelDolores/EECS2311_GROUP5_TAB_TO_MUSICXML/wiki/System-Requirements-Specification).