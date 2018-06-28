              VRelax: Investigation of Relaxing Software Design Document
                              Görkem Narinoğlu & Umut Efiloğlu
                 c1411041@student.cankaya.edu.tr, c1311016@student.cankaya.edu.tr

Table of Contents
=================

1. [INTRODUCTION](#1-introduction)    

   1.1. [Purpose](#11-purpose)    
   
   1.2. [Scope](#12-scope)  
 
   1.3. [Glossary](#13-glossary)  
 
   1.4. [Overview of the Document](#14-overview-of-the-document)  
 
   1.5. [Motivation](#15-motivation)
  
   1.6. [References](#15-references)

2. [ARCHITECTURE DESIGN](#2-architecture-design)
  
   2.1. [Class Diagram](#21-class-diagram)  
 
   2.2. [Architecture Design of VRelax](#22-architecture-design-of-vrelax)  
  
      1. [Main Menu](#221-main-menu)

      1. [Seaside Scenario](#221-seaside-scenario)

      1. [Creek in a Forest Scenario](#221-creek-in-a-forest-scenario)      
 
   2.3. [Activity Diagram](#23-activity-diagram)  

   2.4. [Work Load Table](#24-work-load-table)   

3. [USE CASE REALIZATIONS](#3-use-case-realizations)

   3.1. [Brief Description of Block Diagram](#31-brief-description-of-block-diagram)  

      1. [GUI (Graphical User Interface)](#311-user-interfaces)  
      
      1. [Environment](#312-environment)

      1. [Sound](#313-sound)  

      1. [Stress Analysis Structure](#314-stress-analysis-structure)  

      1. [Mechanics](#315-mechanics)  

4. [HUMAN INTERFACE DESIGN](#4-human-interface-design)

   4.1. [Scenario Environment](#41-scenario-environment)  

   4.2. [Overview of Other User Interfaces](#42-overview-of-other-user-interfaces)  

5. [REFERENCES](#5-references)   

## **List of Figures** 
Figure 1: Class Diagram of VRelax  
Figure 2: Activity Diagram of VRelax  
Figure 3: Gantt Chart of Work Plan   
Figure 4: Project Components of VRelax  
Figure 5: User Interface of Seaside Scenario  
Figure 6: Options Menu of Seaside Scenario   
Figure 7: User Interface of Creek in a Forest Scenario  
Figure 8: Options Menu of Creek in a Forest Scenario   
Figure 9: User Interface of Start Voice Test  
Figure 10: User Interface of Change Volume  
Figure 11: User Interface of Start Voice Test  
Figure 12: User Interface of Choose a Scenario  

# 1. INTRODUCTION
## 1.1. Purpose  
The purpose of this Software Design Document is providing the details of project titled as “VRelax: Investigation of Relaxing”. This application aims to reduce stress with relaxation scenarios to help consultants comfort themselves easily with experiencing their favorite sights and by recognizing their voice.  

The target audience is people who suffer intense anxiety problem. This issue makes almost impossible to do psychological treatment under stressful conditions, at the same time, it makes so difficult for patient to maintain these intense stressful situations on his own. This project allows psychologists to understand their stressful moments, and patients to relax themselves on their own.  

The purpose of VRelax project is to detect participant’s stress level, and automatically start relaxing scenario. Because of the advanced sense of reality that VR headsets can provide, VRelax can comfort participants more effectively than trying to comfort the participant via talking with him/her. VRelax has two main functions which are “Start Voice Test” and “Start Selected Scenario”. When “Start Voice Test” function is selected, participant shall be redirected to voice test screen to analyze his/her voice via making him/her read the specific words. If participant’s voice is considered as in the critical anxiety level, then -selected or default- relaxing scenario shall start. This auto-transition feature supplies participant/psychologist freedom that s/he does not have to manually start relaxing scenario. Moreover; this feature of determining participant’s stress helps psychologists to understand patient’s reactions to multiple stimuli. When “Start Selected Scenario” function is selected, participant shall be redirected to selected -or default- scenario. According to selected scenario, participant will be able to interact with the environment with different functional capabilities. In the Seaside Scenario; participant can throw a rock to the sea, show or hide words, teleport to the desired location, and exit from the scenario. In the Creek in a Forest Scenario; participant can collect fruit, show or hide words, teleport to the desired location, and exit from the scenario. These interactions of participant and scenarios make the created world is more real to the participant which makes participant easy to forget the stimulant(stimuli). With this sense of reality, relaxing participant becomes much easier.  

This application will operate on Microsoft Windows and will be exported to HTC Vive as VR application. HTC Vive fully supports Unreal Engine. Moreover; its wide angle and technical specifications give advantage to HTC Vive according to other VR brands.  

For better understanding of this application, this SDD paper include activity diagram, UML diagram, and block diagram.  

## 1.2. Scope
This document is a written description of the design of VRelax: Investigation of Relaxing. It contains all relevant information about designing this application.  

Creating an entire software platform from scratch is a hard work to do. Especially if it is a system that is a 3D environment including different functions. To create a such thing, developers must create models, animations, physics of objects, AI of characters and also, they have to manage memory and threading processes manually. Game engines satisfies these needs to save the developers a huge workload, and project management becomes easier with fewer code writings. It facilitates the production of the game with the easy user interfaces. In our project we chose Unreal Engine<sup>[1]</sup> because it’s an open source program and it can create immersivity beautiful environments with its built-in shadow rendering. It supports C++ programming language, so we will be using those two to create functions, environmental elements and interfaces.  

For 3D models, we will use Blender 3D because it is an open source modeling tool and it has an easy to use interface, it supports rigging, simulation and animation creation<sup>[2]</sup>. We will also use free assets and models from internet as long as models harmonize with the intended environment.  

For creating materials and painting objects to create realistic look we may use substance painter. It is not essential to the project because of a limited time but with substance painter objects could look gorgeous to eyes.   
Coding is a part of our project which we will use C/C++ languages to implement voice stress analysis tool into our scenarios and to do that we will use MATLAB and Visual Studio development tools. We will follow algorithms and techniques and use SUSAS database both mentioned on literature review. Participant will read the shown words in the app (can both be in scenario or voice test sections) to determine stress level. 

Lastly, the VR system which we will be using is HTC Vive. Participants will use dedicated buttons in HTC Vive controller to do some actions. Before implementing the project to VR, we will create a Windows application then export and test it on VR to adjust scale of objects and optimize it to avoid unintended actions.  

## 1.3. Glossary  
|Term |Definition |
| :------- | :------- |
|BLOCK DIAGRAM| Schema that components of the system categorized and shown in blocks|
|HTC VIVE|Head-mounted virtual reality glasses with motion sensors|  
|PARTICIPANT|The user who interacts with the simulation environment. Mostly students in this case|
|SDD|Software Design Document|
|MATLAB|Program to calculate mathematical operations and functions| 
|VIRTUAL ENVIRONMENT (VR)|A realistic and immersive simulation of a three-dimensional environment which the user interacts|  
|STIMULI|An event or a thing that evokes a reaction in a person|
|GUI|Graphical User Interface | 
|AI|Artificial Intelligence|
## 1.4. Overview of the Document 
The remainder of this document includes five parts. Section 2 is the Architectural Design which describes use cases in terms of conditions and basic sequences and priorities. Also, it contains class diagram of the system to understand variables reside in the system. Additionally, this section includes activity diagram of the entire VRelax application.  

In the Section 3, a block diagram of the system displayed and explained briefly according to systems and sub-systems.  

Section 4 is related to human interface design. In this section, we have shown user interfaces of menus and scenarios. Also, we briefly explained which functions can be accessed in these user interfaces. Section 5 is references.

## 1.5. Motivation 
We are two senior students in computer engineering who are interested in serious games. Our aim is to create combination of VR environment and voice analysis process. We both worked on a project called KAYYEN <sup>[3]</sup> which is like a preliminary project to our project and we both have taken the innovative game design course to understand gaming field better. In our internship we have worked on Unity Engine which is another game engine, used Blender and Substance Painter which we will make good use of them. Due to our ability to work on these texturing and modeling tools, we aware of the virtual environment objects which gives us to prepare our work more realistic. From time to time, we will also get support and consultancy from Mebitech which is the proposer company.
## 1.6. References
<sup>[1]</sup> "Game Engine Technology by Unreal", Unrealengine.com, 2017. [Online]. Available: https://www.unrealengine.com/en-US/what-is-unreal-engine-4. [Accessed: 16- Dec- 2017].  
 
<sup>[2]</sup> B.Foundation, “About – blender.org”, blender.org, 2016. [Online]. Available: https://www.blender.org/about/. [Accessed: 16-Dec-2017].  

<sup>[3]</sup> "Ar-Ge | Mebitech Bilişim A.Ş.", KAYYEN, 2017. [Online]. Available: http://www.mebitech.com/arge?arge=17. [Accessed: 16- Dec- 2017].  

# 2. ARCHITECTURE DESIGN  
## 2.1. Class Diagram
![Class Diagram](https://image.ibb.co/cMOiAd/class_diagram_cropped.jpg)   
_Figure 1: Class Diagram of VRelax_ 
 
Figure 1 displays information about connections between the systems within the VRelax project. VoiceTest class decides the system’s flow by determining participant’s stress level. Participant class stands to represent the user of this system, who shall have the HTC Vive required for using the system. Participant shall have different functions in different scenarios which is shown via two separated classes -they are inherited from Participant Class- SeasideParticipant and CreekInAForestParticipant. UI Class represents the simple functions -affecting user interface- that user shall do in anyone of three scenes which are either scenarios or Voice Test screen. Scenario-dependent functions are specified in each Participant type -SeasideParticipant and CreekInAForestParticipant-.
## 2.2. Architecture Design of VRelax  
### 2.2.1. Main Menu   
**Summary:** This system is used by participant. Participant can start voice test, apply automated scenario, choose scenario, start selected scenario, change volume, and exit from the system. 
 
**Actor:** Participant  

**Precondition:** Participant must run the application with appropriate devices.  

**Basic Sequence:**
1.  Participant can start voice test by pressing “Start Voice Test” button from main menu. Participant shall "Apply Automated Scenario" before starting analysis. Applied scenario will automatically start if participants stress level crosses the pre-defined level. Participant shall press play button to start analysis.
2.  Participant can choose the scenario that s/he want, by pressing “Choose Scenario” button from main menu. Participant, after choosing the scenario, can start selected scenario by pressing “Start Selected Scenario” button which will be functional after choosing the scenario.
3.  Participant can change the default volume level by pressing “Change Volume” button from main menu.
4.  Participant can exit from the system by pressing “Exit” button from main menu.

**Exception:** None  

**Post Conditions:** None  

**Priority:** Low  

### 2.2.2. Seaside Scenario   
**Summary:** This system is used by participant. Participant can throw a Rock, Show Options Menu, Resume Scenario, Start Voice Stress Analysis, Exit from the scenario and Teleport to a Location.

**Actor:** Participant  

**Precondition:** Seaside Scenario must be started automatically or manually.  

**Basic Sequence:**
1.  Participant can get the rock and throw it by pressing trackpad button. Participant shall aim where to throw.
2.  Participant can teleport to a location by using the trigger button, if participant holds down the trigger button, teleport location indicator will be shown on the virtual environment; if participant releases the button, then s/he will be teleported to the selected location.
3.  Participant can open the options menu by pressing bound key/trigger.
4.  Participant can resume the scenario by pressing "Resume Scenario" button.
5.  Participant can start analysis by entering stress analysis page with “Start Voice Stress Analysis” button.
6.  Participant can go to main menu by pressing "Exit" button.  

**Exception:** None  

**Post Conditions:** None  

**Priority:** High

### 2.2.3. Creek in a Forest Scenario
**Summary:** This system is used by participant. Participant can collect fruit, eat fruit, show words, hide words, teleport to a location, and exit from the scenario.  

**Actor:** Participant  

**Precondition:** Creek in a Forest Scenario must be started automatically or manually.  

**Basic Sequence:**
1.  Participant can collect the fruit by pressing trackpad button, if s/he does not hold the fruit inside his/her hand.
2.  Participant can eat the fruit by pressing trackpad button, if s/he holds the fruit inside his/her hand.
3.  Participant can teleport to a location by using the trigger button: if participant holds down the trigger button, teleport location indicator will be shown on the virtual environment; if participant releases the button, then s/he will be teleported to the selected location.
4.  Participant can open the options menu by pressing bound key/trigger.
5.  Participant can resume the scenario by pressing "Resume Scenario" button.
6.  Participant can start analysis by entering stress analysis page with “Start Voice Stress Analysis” button.
7.  Participant can go to main menu by pressing "Exit" button. 

**Exception:** None  

**Post Conditions:** None  

**Priority:** High  
  
## 2.3. Activity Diagram  
![Activity Diagram](https://preview.ibb.co/b7Pod8/activity_diagram_cropped.jpg)

_Figure 2: Activity Diagram of VRelax_   

Figure 2 shows how the entire VRelax application works as an activity diagram. When the application starts, participant shall have three options to choose, which are starting the voice test, selecting the scenario, and changing the volume level.   

If participant chooses to start the voice test, the s/he shall be directed to the voice test screen. In this screen, participant shall read the analysis words which shall be chosen according to specified analysis database. If participant’s stress level is in the critical stress interval, then s/he shall be informed about his/her stress level which is followed by that selected (or default) scenario shall be started. If participant’s stress level is not in the critical stress interval, then s/he shall be informed about his/her stress level.

If participant chooses to select the scenario, the s/he shall be directed to the selection screen which contains the two relaxing scenarios. S/He then can start the selected scenario manually.   

If participant chooses to change the volume level, then s/he shall be redirected to the volume option screen which includes the buttons to adjust the volume level. When s/he submits the volume level, then s/he shall be redirected to the main menu.   

Started scenario can be either “Seaside Scenario” or “Creek in a Forest Scenario”. When one of these scenarios is opened, voice analysis screen shall be hidden in default.   

If participant chooses to interact with the environment, s/he shall have two options. One option is (theoretically) to interact with the environment forever. Other option is pressing the menu button to choos the voice analysis screen from this menu. This option could be chosen after interacting with the environment.   

If menu is visible in the scenario, then participant shall have three options. One option is to hide the menu which shall take the participant to the step after negative answer of the nearest (previous) question. Other option is starting the voice analysis again by pressing the "Start Voice Stress Analysis" button, which shall end with re-evaluating the participant’s stress level. If participant’s stress level is in the critical stress interval, then s/he shall be informed about his/her stress level which is followed by that selected (or default) scenario shall be started. If participant’s stress level is not in the critical stress interval, then s/he shall be informed about his/her stress level. Last option is "Exit" button which shall re-direct participant to the "Main Menu". 
## 2.4. Work Load Table
![Gantt Chart](https://image.ibb.co/fgxwOy/Gantt_Chart.png)   
_Figure 3: Gantt Chart of Work Plan_  

Planning a large-scale project is important because that way we can complete different tasks in time. Gantt Chart in Figure 3 represents whole development plan of the project. It includes two parts. Introduction/Conclusion and Sprint parts. Every sprint has 27 days and at the end of the all sprints there is a testing task. We have also created a table that explains the main tasks briefly and shows the assignee of the tasks. Most of the time we have worked together on the same task but there are some cases we finished different tasks at the same time.

|Work Package |Brief Description | Assignee(s)|
| :------- | :------- | :-------: |
| Code Lookup and Research |Reviewing similar project codes, researching SUSAS database .wav files and trying to use the files.|Umut Efiloğlu & Görkem Narinoğlu|
|Review of Codes| Compiling and running similar Github projects that have been found.|Umut Efiloğlu|
|Preparing Work Load Plan|Writing down work packages and work loads for the project group. Editing SDD according to the work plan.|Görkem Narinoğlu|
|SRS and SDD Finalization |Revision of SDD and SRS according to the requirement and design changes.|Görkem Narinoğlu|
|Preparing Test Plan|Planning test cases and documenting them as Test Design Specifications.|Görkem Narinoğlu|
|VSA Coding (Sprint 1)|	Creating stress analyzer application: implementing SUSAS database .wav files, usage of libraries and creating IMFs via EMD then proceed with Hilbert Transform.|Umut Efiloğlu|
|Testing and Maintenance (Sprint 1)|Testing fundamental modules and functions of first version VSA code piece, and bug fixes. Documenting of test results.|Umut Efiloğlu & Görkem Narinoğlu|
|VSA Coding (Sprint 2)|Creating stress analyzer application: GUI design, UE implementation attempts, finalizing VSA structure.|Umut Efiloğlu|
|Creating VR Environment (Sprint 2)|Creating scene, 3d objects, combining textures, materials and objects. Searching free to use materials and assets for the project.|Görkem Narinoğlu|
|Interaction Implementations (Sprint 2)	|Creating and implementing actions and interactions like teleporting, eating fruit or throwing rock etc. |Görkem Narinoğlu|
|Testing and Maintenance (Sprint 2)|Testing VSA structure with all its modules, testing reliability of the structure, testing first version of VR Environment in desktop mode. Documenting of test results.|Umut Efiloğlu & Görkem Narinoğlu|
|Preparing Mid-Semester Presentation|Preparing short presentation to show what have been done so far and plans of future work.|Görkem Narinoğlu|
|Project Website Update|Adding updated stuff and editing existing ones on project website created in Wordpress.|Umut Efiloğlu|
|Creating VR Environment (Sprint 3)|Adding lightning, shadows and post processing effects to create depth and increase visual quality. Scaling objects and textures.|Umut Efiloğlu|
|Interaction Implementations (Sprint 3)	|Implementing object physics and editing pre-configured action. |Görkem Narinoğlu|
|Testing and Release| Testing final product, bug fixes, documentation of final test results.|Umut Efiloğlu & Görkem Narinoğlu|
|Final Project Report and Demo Video| Preparing final project report and creating short demo video. Uploading it to YouTube.|Umut Efiloğlu & Görkem Narinoğlu|
|Project Presentation Preparation|Preparation and rehearsal of final presentation.|Görkem Narinoğlu|
|Project Website Update|Finalizing the website with adding final versions of the documents, screenshots and demo video.|Umut Efiloğlu|
|Demo Day Preparation|Final preparations of presenting the demo|Umut Efiloğlu & Görkem Narinoğlu|
# 3. USE CASE REALIZATIONS
![Project Components](https://image.ibb.co/d6b9RJ/g_rkem_block_diag_1.jpg)
_Figure 4: Project Components of VRelax_   
## 3.1. Brief Description of Block Diagram   
Components of the VRelax Project are shown in the Figure 4. There are five core components of the system. These main components have sub-systems of their own and these components are shown as block diagram in the figure.   
### 3.1.1. GUI (Graphical User Interface)   
GUI design necessary for actors to interact with the system functions. There are four sub-system for GUI component which are Main Menu, Voice Test, Scenarios and Words Panel. Main Menu is the start page of the system. In Main menu participant can start a voice test, choose a scenario, adjust volume level or exit from the system. In the voice test screen, participant can start a voice test and analyze his/her stress level. There will be also scenarios list to select a scenario in the voice test menu and open it when the participants voice is stressful. In the scenarios menu thumbnail of the scenarios will be shown and participant can start a scenario that s/he desires. Words panel will be shown both in scenarios when s/he wants to show the words and in voice test page to analyze stress with those pre-defined words. Finally, information texts in the voice test page will give feedback to the participant about stress analysis process. Participant will use HTC Vive headset and a controller to access these menus. In the earlier demos that before VR implementations, keyboard and mouse is required to access these menus.
### 3.2.2. Environment   
Environment component is responsible for user interactions with the objects and events in the scenarios. There are two different scenarios and they have different Objects like fruits or rocks and beach or forest and both scenarios have events like throwing a rock to the sea or eating collected fruits. The participant can do these actions and participate these events with controller of the HTC Vive.   
### 3.2.3. Sound
Sound is an essential component for this application because of relaxing purpose. The sound component is responsible for all sounds in the system which includes Scenario Specific Ambiance like music and Sound Effects like sea waves sound or tree leaves sound.
### 3.2.4. Stress Analysis Structure
This sub-system of the VRelax application responsible for the analysis of the voice. The sub-system of this component Functions which will operate in the background of the application, will calculate stress amount of the participant.
### 3.2.5. Mechanics
Every game system has mechanics, this module of the system is responsible for the mechanics of the VRelax. There are three sub-system which are Movement System, Interactions and Controls. Participant can move around the environment with teleport function, interact with the scenario specific objects or events using HTC Vive while background controls sub-system will handle actions. Controls is one of the core mechanics of the system due to frequent use of this module.   
# 4. HUMAN INTERFACE DESIGN
## 4.1. Scenario Environment   
In our VR application, we have two different scenarios which means two different environments. They include materials, 3D models and objects. Seaside Scenario which is shown in Figure 5 has materials like sand and sea and environment objects like rocks, grass, terrain. Participant can throw a rock to the sea or walk around in the environment with the teleport function which allows participant to move freely in the seaside.

![Seaside Scenario](https://vrelax.files.wordpress.com/2018/04/ekran5.jpg)
_Figure 5 User Interface of Seaside Scenario_     

   
![Seaside Scenario](https://image.ibb.co/kJFsfd/options_menu.png)   
_Figure 6 Options Menu of Seaside Scenario_     

Participant can exit anytime and return to main menu using options menu shown in Figure 6 bound to a key or trigger and with Start Voice Stress Analysis button to analyze stress with voice. This user interface of options applies both scenarios which they have the same functions.   

![Creek in a Forest Scenario](https://i.imgur.com/QX7AYAb.jpg)   
_Figure 7 User Interface of Creek in a Forest Scenario_     
   

![Creek in a Forest Scenario](https://image.ibb.co/icuJLd/forest_options.png)   
_Figure 8 Options Menu of Creek in a Forest Scenario_     

Creek in a Forest Scenario which is shown in Figure 7 has materials like wood and leaves and environment objects like rocks, grass, trees. Participant can collect fruit from specific locations by teleporting over them and eat it or walk around in the environment with the teleport function which allows participant to move freely in the forest. Figure 8 shows the user interface of options menu. The difference between other scenario is only cosmetic so there is no functional changes.    

## 4.2. Overview of Other User Interfaces
![Menu](https://vrelax.files.wordpress.com/2018/04/ekran1.jpg)   
_Figure 9 User Interface of Main Menu_   
   
![Volume](https://i.imgur.com/eGsXWF1.png)   
_Figure 10 User Interface of Change Volume_     

The representation of main menu shown in Figure 9. From this screen participant can access all main functions of the system. All options except “Change Volume” which is shown in Figure 9 will redirect participant to the new page to access sub-functions. Change Volume option shown in Figure 10 will open a volume bar with “+” and “-” buttons to adjust volume of the application.  
 
![Start Voice](https://image.ibb.co/eYLQ0d/voice_test.png)    
_Figure 11 User Interface of Start Voice Test_    

In the “Start Voice Test” page shown in Figure 11, participant will choose a scenario and apply it to automatically start it when his/her stress level crosses the indicated level. SUSAS Database Words <sup>[1]</sup> will appear and change when the participant starts the analysis with the play button, while the participant reads the words, application will analyze the voice and give a feedback about participant’s stress level when analysis of all words are finished.   

![Choose a Scenario](https://i.imgur.com/R4NT0yE.png)  
_Figure 12 User Interface of Choose a Scenario_    

Choose a Scenario which is shown in Figure 12 includes thumbnail images of the available scenarios and a start button to start the selected scenario. Selecting a scenario is indicated with a red border in this case. Participant can return previous menu with pressing back button. 

# 5. REFERENCES
<sup>[1]</sup> J. Hansen and S. Bou-Ghazale, "Getting Started with SUSAS: A Speech Under Simulated and Actual Stress Database", Fifth European Conference on Speech Communication and Technology, 1997.