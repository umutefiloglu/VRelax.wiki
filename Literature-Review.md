                     VRelax: Investigation of Relaxing Literature Review
                              Görkem Narinoğlu & Umut Efiloğlu
                 c1411041@student.cankaya.edu.tr, c1311016@student.cankaya.edu.tr
                                       
# Abstract

In this project, a VR Application will be developed that involves multiple relaxation scenarios to help consultants comfort themselves easily with experiencing their favorite sights. In the application with recognizing the voice; analyzing the stress amount of users and making inferences from it will be made. This paper investigates different stress analysis techniques and researches in this area. We also identified similar works done in virtual reality. Paper concludes with explaining game engine to create virtual environment. 

# 1. Introduction
VRelax is the virtual reality (VR) project which is developed for patients who suffer exam anxiety. VRelax aims to detect stress level of participant via voice analysis and start the relaxing scenario for stressed participants.

Recent studies -pointed through this review- proved that emotions felt by people, basically, depend on the level of stimuli which indicate the changing of person's emotion. Changing of emotions can be detected by various methods specialized for special purposes. Because, VRelax needs to detect user's voice activity real time; Empirical Mode Decomposition (EMD) is the most appropriate method to detect voice signals. This method -including many different methods- is explained in detailed through this paper.

# 2. What is stress?
In short, stress is the **disruption of homeostasis<sup>[1]</sup>**. This disruption can occur for two reasons such as _psychological stimuli_ and _physical stimuli_. These stimuli can be very different factors around us. High level noise, extremely hot and/or cold degrees can be given as examples to physical stimuli; various emotions and insomnia are examples to psychological stimuli. According to Hans Seyle (2011), stress is divided into three stages:
1. Alarm stage:
   1. Body identifies stressor.
   2. Adrenaline and cortisol(also known as stress hormone) are produced.
2. Resistance stage:
   1. Body tries to handle stress by using its resources.
3. Exhaustion stage:
   1. Body's resources are run out<sup>[2]</sup>.

Stress increases muscle tension of all muscles of the body, including vocal chords. Therefore, production of speech is affected directly or indirectly because of tension -which leads effects on physiological mictoremor that is present in speech-. **Microtremor** is, in short, low amplitude oscillation of reflex mechanism, and it controls the tension and the length of stressed muscle. Microtremor occurs because of _finite transmission delay_ between neurons to/from muscle. With the frequencies of microtremors, stress levels can be classified (such as 8-12 Hz. freq. for stressed person)<sup>[2]</sup>.

## 2.1. Theory of Voice Stress Analysis
There is a basic term for all voice stress analysis processes, which is micro-muscle tremors (MMT). These microtremors also occur in muscles used to generate sound while producing speech. Vibration in 8 to 12 Hz range is valid for every muscles in the body, including vocal chords; and this range points the relaxed (neutral) voice <sup>[4]</sup>. Analysis process is accomplished by using different databases. The most known database is SUSAS (Speech Under Stress Database). This database includes five domains, consisting of various of stress and emotions. 44 speakers generated 16,000 isolated-word utterances. These five stress domains are:
1. Psychiatric Analysis Data (speech under fear, anxiety, and depression)
2. Talking Styles (fast, slow, soft, angry, loud, question, clear)
3. Single tracking computer response task or speech produced in noise (Lompard effect)
4. Dual tracking computer response task
5. Subject motion-fear tasks (G-force, Lompard effect, noise, fear)<sup>[5]</sup>

## 2.2. Similar Works

### 2.2.1. Speech Analysis Using Teager Energy Operator

Teager pointed that analysing speech signals according to energy required to generate signals. He also derived a nonlinear energy-tracking operator which is Teager Energy Operator (TEO). According to He, Lech, Memon, and Allen (2008), "The production of a speech signal could be regarded as an effect of amplitude and frequency modulation of separate oscillatory waves in the vocal tract. Therefore, speech signals could be modelled as a combination of several amplitude and frequency modulated (AM-FM) oscillatory components." <sup>[6]</sup>.

![Figure 1: Flowchart of the TEO-CB analysis[6].](http://imageshack.com/a/img923/1442/LQtk0l.jpg)

_Figure 1: Flowchart of the TEO-CB analysis <sup>[6]</sup>._


### 2.2.2. Speech Stress Analysis based on Lie Detector for Loyalty Test

Lie detectors are used in especially military-based organizations. Blood pressure, ECG (pulse), EEG, number of eyes blinking per minute, lip movements, leg and hand movements are critical resources to find the result. Software application used for this system is focused on computer network system and neural network of human being <sup>[7]</sup>. Sample process is shown below:

"Police Enquiry Question: When you plan to rob the cash from the bank?
Normal Person: No sir, I came to deposit the cash, in the meanwhile they tried to snatch the cash from the casher.
Liar: I was not in the picture."<sup>[7]</sup>

![Figure 2: Police Enquiry (Police Voice)[7]](http://imageshack.com/a/img923/8622/OAaVVK.jpg)

_Figure 2: Police Enquiry (Police Voice)_


![Figure 3: Voice Speech of a Normal Person (Normal Pitch)[7]](http://imageshack.com/a/img923/1833/jUGSl3.jpg)

_Figure 3: Voice Speech of a Normal Person (Normal Pitch)_


![Figure 4: Voice Speech of an Abnormal Person (High Pitch)[7]](http://imageshack.com/a/img923/6929/plkVnn.jpg)

_Figure 4: Voice Speech of an Abnormal Person (High Pitch)_


### 2.2.3. Empirical Mode Decomposition

We know that analyzing voice stress is a critical process for various areas like law enforcement and military. While analyzing voice of an individual, we should also consider detection of deception. Therefore, using physiological microtremor with other voice characteristics such as tone and pitch (knowledge of tremors with the signal processing) for VSA (voice stress analysis) products is much more suitable process<sup>[2]</sup>.

EMD (Empirical Mode Decomposition) is based on analyzing physical characteristics of the signal within divided time pieces. These decomposed numerous signals are known as IMFs (Intrinsic Mode Functions). These sets of signals must meet with following two conditions, according to Mbitiru, Tay, Zhang, and Adams<sup>[3]</sup>:

"1. The number of extrema and number of zero crossings throughout the dataset must
either be equal or differ by one at most."

"2. At any point, the mean value of the envelope defined by local maxima and the
envelope defined by the local minima is zero."

# 3. Stress in VR Environment
Stress and stress related problems such as fears and anxiety, are most common troubles that people must deal with in their lives. Nowadays, because of the stress that its levels rise for different reasons, the quality of people lives decreases and their personal and professional lives are negatively affected <sup>[8]</sup>. Virtual reality is used in many therapies in recent years <sup>[9]</sup> thus it is possible to reduce stress with the use of this technology too <sup>[10]</sup>.  This method is called virtual reality therapy -which is also known as VRET (Virtual Reality Exposure Therapy)- is a kind of occupational or psychological therapy which is used with the technology of virtual reality. In this kind of therapy, patients present in a digitally created environments and complete their special tasks. It is a proved effective way <sup>[11]</sup> at treating PTSD (Posttraumatic Stress Disorder) as well as widely used as an alternative way of exposure therapy.

Virtual reality therapy has been found useful in many stress related phobias <sup>[12]</sup><sup>[13]</sup> but not all researches met the methodological criteria and it should be noted that none of these studies eliminated stress for all consultant people <sup>[14]</sup><sup>[15]</sup>. Generally, most of them helped to reduce stress and other related anxiety and phobias. According to cyberpsychology science paper <sup>[16]</sup>, people who suffers from PTSD, experience many different simulation stories throughout the VR therapy session and when participants’ traumatic memories triggered, therapists tries to match the virtual environment with the real events. After the examination of which event or stimuli triggered the trauma on the participant, therapists try to calm down the participant and focus the event. With these therapies<sup>[16]</sup> patients experienced average of %40 decrease on the PTSD that they encounter. 

There is a software called “Bravemind” which is a VR exposure therapy software created at the USC Institute for Creative Technologies<sup>[17]</sup>, consists of several scenarios specifically for post-traumatic stress and distributed to many hospitals, military bases and university centers to produce meaningful reduction in stress related syndromes.
  
![Figure 5: Bravemind Screenshot](http://imageshack.com/a/img923/3766/1kCDaD.png)
_Figure 5: Bravemind Screenshot_

There are some ethical and legal problems however according to Yellowlees, Holloway and Parish<sup>[18]</sup>. Article states that these kinds of applications used in mental health could cause ethical and legal problems due to its different clinical techniques. Treatment standards and ethical guidelines must be applied like that occurring in the real-world. “In any clinical setting, clinicians must follow the laws of their field and other existing guidelines.” Security, privacy and confidentiality must be maintained and even if it’s a non-real environment and scenario, the patient must be informed of any exception to confidentiality.

## 3.1. Using Game Engine to Create Realistic Environment
Researchers who want to create an environment in VR for the purpose of clinical simulations must deal with some problems<sup>[19]</sup>. These kinds of simulations require good real-life looking graphics and realistic effects and physics. Creating an entire software platform is hard to do so most of the developers use game engines for creating the world they want. One current engine for VR development that meets all the problems above is Unreal Engine from Epic Games. Unreal Engine is an open source game engine, so developers can edit existing functionalities and create new ones. They can simulate new scenarios or can take a base scenario created by thousands of people on the web.

# References
<sup>[1]</sup>According to [Dictionary.com](http://www.dictionary.com/browse/homeostasis): 
> The tendency of a system, especially the physiological system of higher animals, to maintain internal stability, owing to the coordinated response of its parts to any situation or stimulus that would tend to disturb its normal condition or function.

<sup>[2]</sup>J. Zhang, N. Mbitiru, P. Tay and R. Adams, "Analysis of Stress in speech using adaptive Empirical Mode Decomposition", 2009 Conference Record of the Forty-Third Asilomar Conference on Signals, Systems and Computers, 2009.

<sup>[3]</sup>J. Zhang, N. Mbitiru, P. Tay and R. Adams, "Analysis of Stress in Speech Using Empirical Mode Decomposition", Proceedings of The 2008 IAJC-IJME International Conference, 2008.

<sup>[4]</sup>C. Hopkins, R. Ratley, D. Benincasa and J. Grieco, "Evaluation of Voice Stress Analysis Technology", Proceedings of the 38th Annual Hawaii International Conference on System Sciences, 2005.

<sup>[5]</sup>J. Hansen, "Analysis and compensation of speech under stress and noise for environmental robustness in speech recognition", Speech Communication, vol. 20, no. 1-2, pp. 151-173, 1996.

<sup>[6]</sup>L. He, M. Lech, S. Memon and N. Allen, "Recognition of Stress in Speech using Wavelet Analysis and Teager Energy Operator", Interspeech, 2008.

<sup>[7]</sup>A. Suresh and H. Shaheen, "Speech Stress Analysis based on Lie Detector for Loyalty Test", International Journal of Printing, Packaging & Allied Sciences, vol. 4, no. 1, pp. 631-638, 2016.

<sup>[8]</sup>C. Repetto, A. Gaggioli, F. Pallavicini, P. Cipresso, S. Raspelli & G. Riva, "Virtual reality and mobile phones in the treatment of generalized anxiety disorders: A phase-2 clinical trial". Personal and Ubiquitous Computing, 17(2), pp. 253–260, 2015.

<sup>[9]</sup>A. Rizzo, J. Difede, B. Rothbaum, J. M. Daughtry and G. Reger, "Virtual Reality As A Tool For Delivering PTSD Exposure Therapy," 2013.

<sup>[10]</sup>P. Oskam, "Virtual Reality Exposure Therapy (VRET) effectiveness and improvement.", in 2nd Twente Student Conference on IT, Twente, pp. 1-3, 2005.

<sup>[11]</sup>J. Difede and H. Hoffman, "Virtual Reality Exposure Therapy for World Trade Center Post-traumatic Stress Disorder: A Case Report", CyberPsychology & Behavior, vol. 5, no. 6, pp. 529-535, 2002.

<sup>[12]</sup>M. Krijn, P. Emmelkamp, R. Olafsson and R. Biemond, "Virtual reality exposure therapy of anxiety disorders: A review", Clinical Psychology Review, vol. 24, no. 3, pp. 259-281, 2004. 

<sup>[13]</sup>T. Parsons and A. Rizzo, "Affective outcomes of virtual reality exposure therapy for anxiety and specific phobias: A meta-analysis", Journal of Behavior Therapy and Experimental Psychiatry, vol. 39, no. 3, pp. 250-261, 2008. 

<sup>[14]</sup>S. Côté and S. Bouchard, "Virtual reality exposure for phobias: A critical review", Journal of CyberTherapy and Rehabilitation, vol. 1, pp. 75-91, 2008.

<sup>[15]</sup>K. Meyerbröker and P. Emmelkamp, "Virtual reality exposure therapy in anxiety disorders: a systematic review of process-and-outcome studies", Depression and Anxiety, vol. 27, no. 10, pp. 933-944, 2010. 

<sup>[16]</sup>L. Hodges, B. Rothbaum, R. Alarcon, D. Ready, F. Shahar, K. Graap, J. Pair, P. Hebert, D. Gotz, B. Wills and D. Baltzell, "A Virtual Environment for the Treatment of Chronic Combat-Related Post-Traumatic Stress Disorder", CyberPsychology & Behavior, vol. 2, no. 1, 1999.

<sup>[17]</sup>S. Ruzzo, "Bravemind: Virtual Reality Exposure Therapy", University of Southern California Institute, Los Angeles, 2005. 

<sup>[18]</sup>P. Yellowlees, K. Holloway and M. Parish, "Therapy in Virtual Environments—Clinical and Ethical Issues", Telemedicine and e-Health, vol. 18, no. 7, pp. 558-564, 2012.

<sup>[19]</sup>A. M, C. Jorge and P. Couto, "Using a Game Engine for VR Simulations in Evacuation Planning", IEEE Computer Graphics and Applications, vol. 28, no. 3, pp. 6-12, 2008.