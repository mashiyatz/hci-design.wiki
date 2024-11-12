## Week 1: Introducing the Unity Canvas
- **Activity:** I'll bring a few different devices for us to play with. Pay attention to their textures, figure out how they work. What do they make you think and feel? 
- **Lecture:** I'll introduce myself and this class, and then we'll briefly review using the Unity Canvas to implement UI elements.
- **Workshop:** Let's do a design jam! In groups, plan out how you would design an app for a card game of your choosing, but there's a catch! Design the app using one of the devices we tried earlier as an input or interface.

**Assignments:**
- Create a GitHub account and install `git` or GitHub Desktop on your device. 
- Install Unity on your device, and clone the class repository using GitHub. Install the editor of your choice -- Visual Studio Code or Visual Studio feature the best integrations with Unity.
- Get reacquainted with the Unity interface. Create a 3D scene, and add a button or slider to change the brightness or color of the light (or some other parameter of your choosing). 
- Come with questions! Add them to your blog so that I could take a look at them ahead of class next week.

**Resources:**

_Unity_
- [Introduction to the Unity Canvas](https://youtu.be/OD-p1eMsyrU?feature=shared)
- [UI Button](https://youtu.be/J5ZNuM6K27E?feature=shared)
- [Turn a light on and off](https://www.youtube.com/watch?v=UG3KpCq23bs&ab_channel=JeffKomarow)
- The above will help you get started with creating interactions. I recommend making your way through the entire Unity UI [playlist](https://youtube.com/playlist?list=PLX2vGYjWbI0Qp0sD8_RKgbWul7z_eyNAv&feature=shared) if you want to learn about the other components. Other than the fact that the narration is incredibly dry, there may be a few differences with the version of Unity that you're using -- the `Button` and `Text` options in later versions of Unity prompt you to use `TextMeshPro`, which was only a plugin in earlier versions. If you want to follow the examples exactly, look for the `Legacy` option in the UI menu.

_GitHub_
- [Cloning a GitHub repository with GitHub Desktop](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop)
- [Installing `git`](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and [`git` cheatsheet](https://education.github.com/git-cheat-sheet-education.pdf)
	
## Week 2: Debugging Unity
- **Activity:** How much information is too much or too little information when designing UI? What does it mean when we say that something is intuitive (and why are we often wrong)? 
    - [The Yellow Paint Debate](https://kotaku.com/yellow-paint-debate-ff7-rebirth-demo-resident-evil-4-1851249608)
    - Masahiro Sakurai on UI:
        - [Clarity vs. Style](https://youtu.be/UjW_TTNtXEM?feature=shared)
        - [I Want to Choose Fast!](https://youtu.be/-_3ZnSiwlnc?feature=shared)
        - [Making Things Clear, Even Without Words](https://youtu.be/psGx8fOlus0?feature=shared)
    - [Game UI Database](https://www.gameuidatabase.com/)
    - Testing the [Bread Winner](https://breadwinner.app/) plugin prototype by [Isabel Lee](https://isabellee.me/)
- **Lecture:** We'll troubleshoot any issues you may have had setting up GitHub and/or Unity, and any technical challenges implementing UI for last week's assignment. I'll also share how I do debugging. From now on, we'll start the lecture portion of each class addressing your questions. For the second part of the lecture, we'll discuss where to source assets, and strategies for referencing them. 
- **Workshop:** Revisit your notes from last week's design jam -- in your groups, think about how you would implement UI for your card game using Unity -- take this time to research the documentation and ask more specific questions about implementing elements. How could you communicate rules without words? 

**Assignments:**
* Choose an analog device that you have at home (I suggest something you can easily carry) and begin a deep dive through the [implosion method](https://doingsts.com/cms/wp-content/uploads/2018/10/dumit-implosion.pdf). Come to class with the device ready to discuss your progress with your peers, in preparation of a presentation for Week 4.
    - I recommend reading the above article on the implosion method, or at least reading through the section **How Is the World in “It” and How Is “It” in the World?** I think it will give you some inspiration!
* Have a look at the Unity Asset Store and import assets through the Package Manager. Try to set them in a new scene.
* Import an audio, video, and 3D model each that are *not* from the Unity Asset Store into a project. If you get stuck, review their documentation -- note what works, and what doesn't, and how that may influence your workflow. 

## Week 3: Sound in Unity
* **Activity:** We will look at art made out of everyday objects. What is so fascinating about depictions of the quotidian? What does it mean when we misuse or distort them?
    - Marcel Duchamp's [readymade](https://www.moma.org/collection/terms/readymade)
    - On Kawara's [100 Years Calendar](https://www.diaart.org/exhibition/exhibitions-projects/on-kawara-exhibition)
    - [Found object](https://www.moma.org/collection/terms/found-object)
    - [Chindōgu (珍道具)](https://www.tofugu.com/japan/chindogu-japanese-inventions/)
    - [Still life](https://www.tate.org.uk/art/art-terms/s/still-life)
    - [Search other examples!](https://public.work/)
* **Lecture:** We will learn about implementing sounds in Unity (and the limitations therein). We will also spend some time scripting in Unity to understand how design decisions are propagated as code, using the card game wireframes from last week.
    - Resources for downloading assets:
        - [itch.io](https://itch.io/game-assets): You can find a lot of good resources here for a variety of assets, paid and free, mostly by indie developers. 
        - [Kenney's Assets](https://kenney.nl/)
        - [freesound](https://freesound.org/)
        - [Open Game Art](https://opengameart.org/)
        - [BBC Sound Effects](https://sound-effects.bbcrewind.co.uk/)
        - [Sketchfab](https://sketchfab.com/)
        - [TurboSquid](https://www.turbosquid.com/)
        - [Google Material Assets](https://fonts.google.com/icons)
    - [Wwise](https://www.audiokinetic.com/en/wwise/overview/): Audio engine for Unity - it's outside the scope of this class, but great for working with immersive sounds. 
    - [Introduction to Audio in Unity by Brackeys](https://youtu.be/6OT43pvUyfY?si=92FsUJ-v3qoNEnkq)
* **Workshop**: Share what you've been looking into with another member of the class. Spend some time with one another's devices, and observe how they use yours -- what are the "wrong" ways of using these items? And what does it mean to be right? 

**Assignments:**
* Project 1: A Deep Dive Into Quotidian Things. Plan your presentation for 7 minutes at most, leaving another 3 minutes for questions from the class.

## Week 4: [A Deep Dive Into Quotidian Things](./Projects.md#project-1-due-week-4-a-deep-dive-into-quotidian-things)
* **Activity:** Presentations and discussions led by your classmates.
* **Lecture:** [Lita Vinueza](https://github.com/mashiyatz/hci-design.git), Designing Interfaces for Transformation

**Assignments:**
* Update your documentation with what you've been researching, and make sure it's easy for others to access. Try to make it screen-reader friendly, and share a link or folder to the class page.  
* Build one of your Unity projects to at least two different devices, and note its responsiveness, errors that arise, or changes that you need to make for them to run.  

## Week 5: Introduction to Arduino
* **Activity:** Let's discuss the next step of our project - designing a fresh concept for our device that changes the way it is used through digital augmentation. How can we distinguish an enhancement that is effective versus one that is superfluous?
* **Lecture:** I'll introduce some simple circuits using the Arduino Uno, some buttons and sensor inputs, and an LED output, and review with you the basics of electronics, including terms that will help you navigate spec sheets. I'll also show [Ardity](https://ardity.dwilches.com/), a Unity package for communicating with the Arduino, and demonstrate how it can be used to easily interface with your projects in new ways.
    - Resources for Arduino:
        - [Arduino IDE](https://www.arduino.cc/en/software): You will need this to write C++ scripts for your Arduino.
        - [ITP Physical Computing Labs](https://itp.nyu.edu/physcomp/lessons/): A handy resource for getting introduced to electronics, including exercises and tutorial videos (many created by one of the Arduino [co-founders](https://tigoe.com/), who has taught me as well).
        - [Fritzing](https://fritzing.org/): Software for drawing circuit diagrams, useful for documentation and communicating resources.
        - [MicroCenter](https://www.microcenter.com/): An electronics retailer in the city, if you'd like to buy some of your own equipment.
* **Workshop:** You will receive an Arduino Uno kit. With a partner, try out one or more of the circuits I demonstrated. Look through the other circuit components included in the kit -- see if you can look up their spec sheets.

**Assignments:**
* Install the Arduino IDE.
* Install [Ardity](https://ardity.dwilches.com/). Revisit our very first assignment, and try to change the intensity of a light source in Unity using the Arduino. Note that you will have to change some settings in your editor to allow communication with the Arduino -- refer to the note at the bottom of the link.
* Consider whether any of the circuit components in the Arduino kit could be of use as you plan out how you will augment your device, and search the Arduino website or visit MicroCenter to research other parts. 

## Week 6: Using Sensors with Ardiuno and Unity
* **Discussion:** Where do we see sensors in our everyday lives? Consider the bifurcated roles of the camera in art and surveillance. 
    - Sensing as a Service (SaaS?):
        - [Numina](https://numina.co/): Measurement and aggregation of city curb data.
        - [Butlr](https://www.butlr.com/): An ambient sensing platform for buildings, including for enterprise or elderly care.
        - [NYC Speed Camera Program](https://www.nyc.gov/html/dot/html/motorist/vision-zero-safe-driving.shtml#speed-cameras)
            - [Pig Observer](https://pig.observer/)
            - [Realtime Traffic Observer](https://webcams.nyctmc.org/map)
    - Sensing as an Artform:
        - [Kinetic Mirrors](https://www.wired.com/story/daniel-rozin-mechanical-mirrors/) by Danny Rozin
        - [Invisible Sculptures](https://yeseul.com/Invisible-and-Existent-at-Clayarch-Museum-8-Invisible-Sculptures) by Yeseul Song
* **Lecture:** I'll demonstrate body segmentation using [Unity Barracuda](https://docs.unity3d.com/Packages/com.unity.barracuda@3.0/manual/index.html) and [keijiro's bodypix package](https://github.com/keijiro/BodyPixSentis), and hand tracking with the [Leap Motion 2](https://leap2.ultraleap.com/products/leap-motion-controller-2/) and [Ultraleap SDK](https://docs.ultraleap.com/xr-and-tabletop/xr/unity/index.html). I'll also show how you can use sensors with your Arduino to program similar interactions.
    - [Bodypix Examples in Unity](https://github.com/keijiro/BodyPixSample) by keijiro
* **Workshop:** Let's build circuits together using various types of sensors -- including an ultrasonic sensor, force sensing resistor, phototransistor, and the time-of-flight sensor. How do we debug circuits, and how do we check that we've wired things correctly?
    - Consider using one or more of the sensors below for your projects:
        - [Ultrasonic Distance Sensor](https://itp.nyu.edu/physcomp/labs/lab-ultrasonic-distance-sensor/)
        - [Time-of-Flight Distance Sensor](https://itp.nyu.edu/physcomp/i2c-communication-with-a-time-of-flight-distance-sensor/)
        - [Force Sensitive Resistor](https://learn.adafruit.com/force-sensitive-resistor-fsr/using-an-fsr)
        - [Photoresistor](https://vimeo.com/372103855#t=3m24s)
        - [Thermistor](https://learn.adafruit.com/thermistor/using-a-thermistor)
        - [Grove Temperature & Humidity Sensor](https://wiki.seeedstudio.com/Grove-TemperatureAndHumidity_Sensor/)

**Assignments:**
* Project 2: Innovating Misuse
* (Optional) Watch: *Coded Bias*

## Week 7: [Innovating Misuse Through Digital Augmentation](https://github.com/mashiyatz/hci-design/wiki/Projects#project-2-due-week-7-innovating-misuse-through-digital-augmentation)
* **Activity:** Presentations and discussions led by your classmates.
* **Lecture:** [Lily Crandall](https://crandull.com/), on prototyping, and soft and intangible interfaces.

**Assignments:**
* Update your documentation with your most recent project and make sure it is accessible to your classmates and others -- add a link to the class page.
* Have another look at the alterations you've come up with for Project 2, and consider what you would need to actually build them. Choose one or more features and research their implementation -- see if you can distill them to as few discrete additions possible. What do you compromise about each idea through this exercise of simplification? 
* Create a paper prototype of one of these features -- use scrap and tape, sketches and flow charts -- that can help you and a potential playtester (i.e., your classmates) test an assumption you may have through a quick roleplay. Be prepared to share in class! 

## Week 8a: Prototyping for XR
*Note: The original agenda for this week's class is below -- if you feel that you would benefit from taking a deeper dive into these topics, let me know and we'll make time to include them.*

* **Activity:** Let's share our paper prototypes with each other, and record any insights into our ideas. What exactly is the role of a prototype? Let's discuss as a class our expectations, and what you want to communicate through your creations by the end of the semester. 
* **Lecture:** I'll demonstrate how to create XR projects in Unity -- and why that process is endlessly frustrating -- and present brief overviews of alternatives for prototyping: Gravity Sketch, ShapesXR, Bezi, and StereoKit. How is AR/VR being used in industry? How did it begin? Let's look into clients and case studies of companies using XR -- who do we see?
* **Workshop:** In pairs, choose one or more of the alternatives discussed and follow a tutorial to create a project. Note the advantages and disadvantages of the tool you choose, especially as they compare with Unity.

**Assignments:**
* Find a 3D model of your device, and use any of the tools we discussed to render them in XR -- what details are lost through virtualization? And on the flip side, what do you gain?
* (Optional) Try 3D scanning your device for the activity above.
* Iterate upon your paper prototype, and begin a list of materials you will need to create a prototype. Consider what we've learned as part of your toolkit, while also aiming for simplicity -- how would these tools serve you towards better capturing the discretized changes you've already identified?  
 
## Week 8b: Roleplaying & Paper Prototyping 

* **Activity**: Choose one of your ideas for your prototype. Break down how it is used into steps, and be as specific as possible, identifying the action that the user must make for each step, and the senses or abilities needed to complete it. 
* **Lecture**: Our creative process is naturally filled with assumptions about how our users will interact with our work. Prototypes let us test these assumptions, and craft more informed hypotheses that we can test in kind through iteration. 
    * Example: We're redesigning the entrance to 16W 61st Street. What are the changes we want to include? What are all the steps for getting through the entrance, given those new features? What assumptions are we making about this whole process, and how can we test them *in our classroom*?
* **Workshop**: Let's build our own prototypes -- identify an assumption you have about your device, and design a prototype that will let you test it with your classmates. These can be hand drawn, acted out, or even spoken aloud!
    * We'll alternate between 7 minutes of prototyping, followed by another 7 minutes of testing, and repeat this for a few rounds. With each round, refine your prototype, or choose another assumption that you wish to test. 
    * Make sure to *document* what you observe, or questions that arise in the process. Take pictures, videos, or write notes. 

**Assignments**
* Begin a bill of materials you will need to create a prototype. Consider what we've learned as part of your toolkit, and identify what you need to research, especially in terms of technologies. You will soon determine whether a physical prototype or virtual prototype will be more appropriate for your project.

## Week 9a: Multisensory Immersive Experiences
*Note: The original agenda for this week's class is below -- if you feel that you would benefit from taking a deeper dive into these topics, let me know and we'll make time to include them.*

* **Activity:** Let's look at some of the projects requested on **Makers Making Change** -- what are other spaces where you have see channels open for various abilities? What does it mean for something to be open source? We'll look at the licensing details at Unity, and I'll share some alternatives I would consider and why.
* **Lecture:** Let's take some time to review what we've been learning up until now -- I'd like to catch up on Unity questions and debug any circuits you may have struggled with on the Arduino. I'll demonstrate how to use some of the more complex components in our electronics kit in combination with Unity to create a multisensory experience. 
* **Workshop:** Break down the use case of your prototype into discrete steps, and be as specific as you can be. For each step, identify the action that the user must make, noting the senses or abilities needed and the assumptions therein. Choose one of these steps, and consider how you could engage the user in a different way while achieving the same goal, perhaps by engaging another one of their senses. 

**Assignments:**
* Catch up on any missed assignments, and update your documentation to include your explorations thus far.
* Start gathering the materials you will need for your prototype, the earlier you get them, the better. Remember, we are not reinventing the wheel -- working with code and electronics allows us to have finer control over customization. Be judicious about what you need to make, and what's already available. 

## Week 9b: Digital Prototyping with XR
* **Activity:** Let's share updates on our R&D process. What have you tested so far and what were your findings? What do you plan on doing next? I'll record our notes on our class repository.  
* **Lecture:** I'll share a quick demonstration of Bezi for building a interactive 3D environment for prototyping in VR -- and show how it compares with building a simple scene to a headset using Unity.
    - [For Amusement Only](https://www.virtualvector.xyz/fao-write-up-unity-class/): A mixed reality experience using both a VR headset and a custom controller. [Video documentation](https://drive.google.com/file/d/1eiGT3-Z011CxFcvh8_Z1ioBsKV24S1OB/view) included. An .apk for the Meta Quest is available for download!
* **Workshop:** Continue working on your project -- some tasks you may find helpful are written below:
    - Begin writing a bill of materials for your prototype, identifying the item you need, a link to where it can be purchased, its cost, a description, and purpose -- I'll compile these materials for the department, so that we get our tools as soon as possible and adjust our process according to our constraints. 
    - **Share and update your blog** so that we can keep up with each other's progress. Have a look at each other's blogs and share insights.
    - Design the next iteration of your prototype -- try to either: (1) test a feature or assumption with as simple a setup as possible, or (2) simulate the setting and experience of using your device with the 3D tool (e.g., Unity, Bezi, ShapesXR, etc.) of your choice. Make sure to document any user testing! 

## Week 10: Prototyping with the Raspberry Pi 
* **Activity:** Let's discuss sustainability in the design process, and how we can prototype responsibly. How do we practice taking only what we need? How is that reflected in our bill of materials?
* **Lecture:** I'll set up a Raspberry Pi using [Balena Etcher](https://etcher.balena.io/) or the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to mount an OS, then use [Filezilla](https://filezilla-project.org/) to transfer files between the Pi and my PC.
    - If you're interested in following along, try building one of your old Unity projects into Raspberry Pi, and note any errors that arise in the process. The Raspberry Pi runs on Linux, so your usual builds will not work. How would we get around this limitation?
* **Workshop**: We'll continue research and development of our projects -- I will meet with each of you individually to help you get started on your next steps.  

**Assignments:**
* Record of video of you using your project. In the video, or in writing, address your next steps and obstacles, and share an outline mapping your production process between now and the end of the semester.

## Week 11: Accessibility First
* **Activity:** How do we make the creative process more inclusive? How do we keep ourselves accountable? Discuss some of the assumptions that you are making in your projects. 
* **Lecture:** [Apoorva Avadhana](https://itp.nyu.edu/itp/apoorva-avadhana/), on maintaining an accessible design practice
* **Workshop**: Take some time to play with the Xbox Adaptive Controller and the Logitech Adaptive Gaming Kit for inspiration. Consider how you can simplify the interaction with your device and still achieve the same goal or functionality. 

**Assignments:**
* You might still be a ways away from having your project ready, but it's important to have ample time to share your work. Come with something you can playtest with your classmates, as well as guests who have not had any exposure to your progress thus far!

## Week 12: Playtesting
* **Activity:** We'll spend the first half of class playtesting each other's projects -- take notes, and try not to give your playtesters more context than what they need. Observe how they might behave differently from your assumptions. 
* **Workshop:** Let's debrief in the second half of class -- to what extent were you able to communicate what you wanted through your project? What are some areas that you hope to improve. Note that not all feedback is actionable, especially when you have a deadline -- let's prioritize what we should fix over the next couple weeks. 

**Assignments:**
* Document the feedback you received, and how you may or may not respond to them. Iterate on your prototype accordingly.

## Week 13: Reflections & Finishing Touches
* **Activity:** Why do we do this? How do we express our beliefs in the things that we create? How are these beliefs communicated throughout our design process?
* **Lecture:** I'll share details about your final presentation, and how you may want to showcase your work.
* **Workshop:** Ask questions, and share resources. While you and your classmates may have taken your projects in different directions, you may encounter a lot of the same obstacles.  

**Assignments:**
* Complete your prototype, making sure to document your process. Sharing what doesn't work and why is as important as a product that does work.

## Week 14: Makeup Class

## Week 15: Final Presentation