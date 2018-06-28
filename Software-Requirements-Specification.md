               VRelax: Investigation of Relaxing Software Requirements Specification
                              Görkem Narinoğlu & Umut Efiloğlu
                 c1411041@student.cankaya.edu.tr, c1311016@student.cankaya.edu.tr

Table of Contents
=================

1. [Introduction](#1-introduction)    

   1.1. [Purpose](#11-purpose)    
   
   1.2. [Scope](#12-scope)  
 
   1.3. [Glossary](#13-glossary)  
 
   1.4. [References](#14-references)  
 
   1.5. [Overview](#15-overview)   

2. [Overall Description](#2-overall-description)
  
   2.1. [Product Perspective](#21-product-perspective)  
 
   2.2. [User Characteristic](#22-user-characteristic)  
  
      1. [Participants (Generic User)](#221-participants-generic-user)  
 
   2.3. [Operating Environment](#23-operating-environment)  

3. [Requirements Specification](#3-requirements-specification)

   3.1. [External Interface Requirements](#31-external-interface-requirements)  
      1. [User Interfaces](#311-user-interfaces)  
      
      1. [Hardware Interfaces](#312-hardware-interfaces)

      1. [Software Interfaces](#313-software-interfaces)  

      1. [Communications Interfaces](#314-communications-interfaces)  

   3.2. [Functional Requirements](#32-functional-requirements)  
 
   3.3. [Performance Requirements](#33-performance-requirements)  
 
   3.4. [Safety Requirements](#34-safety-requirements)  
 
   3.5. [Software System Attributes](#35-software-system-attributes)  
  
      1. [Portability](#351-portability)  
  
      1. [Usability](#352-usability)  
  
      1. [Adaptability](#353-adaptability)  
  
      1. [Scalability](#354-scalability)  
  
      1. [Performance](#355-performance)  
  
      1. [Interoperability](#356-interoperability)  

4. [References](#4-references)

## **List of Figures**  
Figure 1: Use Case Diagram of Main Menu  
Figure 2: Use Case Diagram of Seaside Scenario  
Figure 3: Use Case Diagram of Creek in a Forest Scenario  

# 1. INTRODUCTION
## 1.1. Purpose
The purpose of this document is describing the VR application which is called VRelax: Investigation of Relaxing. This application aims to reduce stress with relaxation scenarios to help consultants comfort themselves easily with experiencing their favorite sights and by recognizing their voice; analyze their stress amount and make inferences from it to analyze stress better. This document includes detailed information about requirements of the project. It explains user characteristics, software and hardware requirements, interfaces, project development methodologies. This document identifies the concerns of the stakeholders and how users interact with the application.
## 1.2. Scope
Staying calm under effects of strong stimuli is not an easy challenge for patients who suffer intense anxiety problem. This issue makes almost impossible to do psychological treatment under stressful conditions, at the same time, it makes so difficult for patient to maintain these intense stressful situations on his own. This project allows psychologists to understand their stressful moments, and patients to relax themselves on their own.

VRelax aims to detect participant's stress level, and automatically start relaxing scenario. Due to the advanced sense of reality that VR headsets can provide, VRelax can comfort participants more effectively than trying to comfort the participant via talking with him/her. Because of its advanced technical features according to other associates, and its fully functional supportive properties for Unreal Engine; HTC Vive headset is used for this project.

VRelax will automatically detect the stress level of participants via their voice signals. This functionality will eliminate the need of manual intervention by external system or user, and simplifies using of this system. After detecting critical stress interval for participant, VRelax automatically start the relaxation scenario including visual and audio contents.
## 1.3. Glossary
|Term |Definition |
| :------- | :------- |
|PARTICIPANT| The user who interacts with the simulation environment. Mostly students in this case|
|STAKEHOLDERS|Person who contributes anything to the project|  
|VIRTUAL ENVIRONMENT|Computer-generated, three-dimensional representation of a real world |
|VIRTUAL REALITY (VR) |A realistic and immersive simulation of a three-dimensional environment which the user interacts|
|VOICE RECOGNITION|The computerized analysis of spoken words in order to identify the speaker <sup>[1]</sup>| 
|VOICE STRESS ANALYSIS (VSA)|Deception of stress measured in the voice using voice recognition |  
|HTC VIVE|Head-mounted virtual reality glasses with motion sensors | 
|STIMULI|An event or a thing that evokes a reaction in a person|
## 1.4. References
<sup>[1]</sup> Dictionary.com "speech recognition," in Dictionary.com Unabridged. Source location: Random House, Inc. http://www.dictionary.com/browse/speech-recognition. Available: http://www.dictionary.com/. Accessed: November 14, 2017.
## 1.5. Overview
The remainder of this document includes two parts. The second part of the document provides overall description about VRelax: Investigation of Relaxing including development methodology and user characteristics. The third part explains functionalities of VRelax: Investigation of Relaxing. Brief descriptions are provided and use cases explained in detail with diagrams. This section also includes software system attributes described in technical terms.
  
# 2. OVERALL DESCRIPTION
## 2.1. Product Perspective 
VRelax: Investigation of Relaxing is a VR application that has the purpose of detecting voice signals, analyzing stress from those signals and reduce stress with scenarios created in virtual environment. Application includes different environments to reduce stress and for measuring stress it uses voice signals. The project can be divided into two parts: stress analysis with voice and reducing stress with simulations in VR. Application measures stress from participants voice and tries to reduce it with built-in scenarios.
## 2.2. User Characteristic 
### 2.2.1. Participants (Generic User)
2.2.1.1. Participant must read English language due to stress analyze database is English.  
2.2.1.2. Participant is expected to be able to use VR Application.  
2.2.1.3. Participant is expected to be stressed for application to achieve its purpose. 
## 2.3. Operating Environment
The application will operate on Microsoft Windows and will be exported to HTC Vive as VR application. Early production demos and prototypes will be work on only Microsoft Windows without VR.
 
# 3. REQUIREMENTS SPECIFICATION 
## 3.1. External Interface Requirements
### 3.1.1. User Interfaces 
The only user interface the application has is the main menu and the GUI in the scenarios. They both will be built-in to the application and will be worked on Microsoft Windows.
### 3.1.2. Hardware Interfaces
Scenarios requires a powerful PC with external graphics card and a HTC Vive. HTC Vive requires necessary drivers installed for Windows and 1 USB and HDMI port to work.
### 3.1.3. Software Interfaces
There is only operating system to make connection and there is no external software to communicate so there are no external software interface requirements.
### 3.1.4. Communications Interfaces
An internet connection is not required so there are no external communication interface.
## 3.2. Functional Requirements
### 3.2.1. Main Menu Use Case

**Use Case:**

* Start Voice Test
* Apply Automated Scenario
* Choose Scenario
* Start Selected Scenario
* Change Volume
* Exit

![Figure 1: Use Case Diagram of Main Menu](https://image.ibb.co/bFUG4w/main_menu_use_case_2.jpg)

_Figure 1: Use Case Diagram of Main Menu_

**Brief Description:**

In the Main Menu Use Case diagram above (Figure 1), basic operations -that participant can do- are represented. Participant would choose from four distinct functions (and two additional included function), which are Start Voice Test, Apply Automated Scenario, Choose Scenario, Start Selected Scenario, Change Volume, and Exit functions.

**Initial Step by Step Description:**

1. Participant shall start voice test to stress analysis.

   1.1. If participant presses Start Voice Test button, then participant shall be redirected to voice test screen.

   1.2. Participant shall apply a scenario that will automatically start if participants stress level crosses the pre-defined level.

2. Participant can choose from two different relaxing scenarios which shall be visible with their thumbnails.

   2.1. Participant shall select the relaxing scenario that s/he desires. Then s/he can start the selected scenario.

3. Participant shall determine the volume level.

   3.1. If participant presses “+” button, voice level shall increase up to maximum voice level.

   3.2. If participant presses “-” button, voice level shall decrease up to minimum voice level.

4. Participant shall exit from the system.

   4.1. If participant presses Exit button, then VRelax: Investigation of Relaxing application shall terminate.

### 3.2.2. Seaside Scenario Use Case

**Use Case:**

* Throw a Rock
* Show Options Menu
* Resume Scenario
* Start Voice Stress Analysis
* Exit
* Teleport to a Location

![Figure 2: Use Case Diagram of Seaside Scenario](https://i.imgur.com/jARkKRC.png)

_Figure 2: Use Case Diagram of Seaside Scenario_

**Brief Description:**

In the Seaside Scenario Use Case diagram above (Figure 2), basic operations -that participant can do- are represented. Participant would choose from three distinct functions (and four additional included function), which are Throw a Rock, Show Options Menu, Resume Scenario, Start Voice Stress Analysis, Exit and Teleport to a Location functions.

**Initial Step by Step Description:**

1. Participant shall throw a rock into the sea to interact with the environment.

   1.1. Participant can get the rock and throw it by pressing trackpad button.

2. Participant shall open the options menu to access sub-functions.

   2.1. Participant can choose resume scenario to continue with opened scenario.

   2.2. Participant can choose start voice stress analysis to enter stress analysis page.

   2.3. Participant can choose exit to return main menu.

3. Participant shall teleport to the location that s/he desires.

   3.1. If participant holds down the trigger button, a teleport location indicator shall be shown on the virtual environment.

   3.2. If participant releases the trigger button, participant shall be teleported to selected location.

### 3.2.3. Creek in a Forest Scenario Use Case

**Use Case:**

* Collect Fruit
* Eat Fruit
* Show Options Menu
* Resume Scenario
* Start Voice Stress Analysis
* Exit
* Teleport to a Location

![Figure 3: Use Case Diagram of Creek in a Forest Scenario](https://i.imgur.com/vpyaQCC.png)

_Figure 3: Use Case Diagram of Creek in a Forest Scenario_

**Brief Description:**

In the Creek in a Forest Scenario Use Case diagram above (Figure 3), basic operations -that participant can do- are represented. Participant would choose from three distinct functions (and four additional included function), which are Collect Fruit, Eat Fruit, Show Options Menu, Resume Scenario, Start Voice Stress Analysis, Exit and Teleport to a Location functions.

**Initial Step by Step Description:**

1. Participant shall collect fruit(s) to interact with the environment.

   1.1. If participant doesn’t hold the fruit inside his/her hand, s/he shall get the fruit by collecting with teleporting over the fruits in the map.

   1.2. If participant holds the fruit inside his/her hand, then s/he shall eat the fruit by pressing trackpad button.

2. Participant shall open the options menu to access sub-functions.

   2.1. Participant can choose resume scenario to continue with opened scenario.

   2.2. Participant can choose start voice stress analysis to enter stress analysis page.

   2.3. Participant can choose exit to return main menu.

3. Participant shall teleport to the location that s/he desires.

   3.1. If participant holds down the trigger button, a teleport location indicator shall be shown on the virtual environment.

   3.2. If participant releases the trigger button, participant shall be teleported to selected location.

## 3.3. Performance Requirements
There are minimum requirements<sup>[1]</sup> to run a HTC Vive VR application smoothly:
* GPU: NVIDIA GeForce GTX 1060, AMD RX 480 equivalent or better
* CPU: Intel i5-4590/AMD FX 8350 equivalent or better
* RAM: 4 GB or more
* Video output: HDMI 1.4, DisplayPort 1.2 or newer
* USB port: 1x USB 2.0 or better port
* OS: Windows 7 SP1, Windows 8.1 or later, Windows 10
## 3.4. Safety Requirements
When using HTC Vive there should be an open space in the room to prevent any injuries caused by the obstacles and using a VR Headset for a long time can cause dizziness and motion sickness so participants should take a break after 45 minutes of use. 

The product may trigger epileptic seizures or other symptoms linked to an epileptic condition so participants who has a previous history of epilepsy should consult a doctor.
## 3.5. Software System Attributes
### 3.5.1. Portability
* VRelax: Investigation of Relaxing is designed for HTC Vive using Unreal Engine. The application can mainly be used with HTC Vive but it can work on other VR glasses like Oculus Rift. To do this simple changes and export operations can be integrated to the project with the help of Unreal Engine packaging tool.
### 3.5.2. Usability
* When the scenario started an indicator will show the stress level in real time.
* In the "Creek in the Forest" scenario, amount of fruits will be limited to 100 and only 1 fruit can be held before eating.
* In the "Seaside" scenario, rocks will be unlimited so the participant can throw as many rocks as s/he wants. 
### 3.5.3. Adaptability
* Acquired stress analysis data and the application itself shall be used in other bound project KAYYEN<sup>[2]</sup> 
### 3.5.4. Scalability
* Since only one participant uses the system at a time, there is no scalability requirement.
### 3.5.5. Performance
* Stress analysis should be finished under 10 minutes in scenarios and voice stress analysis test parts of the system.
* Scale adjustments should be done in different locations in different scenarios.  
* Level of detail should be changed according to distance for the sake of optimization.
### 3.5.6. Interoperability
* Future implementations of VRelax: Investigation of Relaxing which its interfaces, functions and configurations are completely understood and finished, should be work with bound project KAYYEN.  
# 4. REFERENCES
<sup>[1]</sup> "VIVE™ | Vive Ready Computers", Vive.com, 2017. [Online]. Available: https://www.vive.com/us/ready/. [Accessed: 08- Dec- 2017].  
<sup>[2]</sup>"Ar-Ge | Mebitech Bilişim A.Ş.", KAYYEN, 2017. [Online]. Available: http://www.mebitech.com/arge?arge=17. [Accessed: 09- Dec- 2017].