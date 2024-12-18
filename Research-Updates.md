# Project Updates
Progress reports and meeting notes for the prototyping phase of the class project.

## Aditi: ~Level Tool~ Automated Backscratcher

### 11/12
- Switching topics! For the backscratcher, there are a few different pieces worth looking into:
    - Motor: Look into what kind of motor makes the most sense to use. A DC motor is the easiest to set up, but a [servo motor](https://itp.nyu.edu/physcomp/labs/labs-arduino-digital-and-analog/servo-motor-control-with-an-arduino/) could offer some more flexibility in the movement pattern. Using a [DC motor with an H-bridge](https://itp.nyu.edu/physcomp/labs/motors-and-transistors/dc-motor-control-using-an-h-bridge/) is also an option for more control. You may also consider using a [stepper motor](https://itp.nyu.edu/physcomp/labs/motors-and-transistors/lab-controlling-a-stepper-motor-with-a-step-and-direction-driver/). 
    - Sound: If you'd like to play some kind of music, you may want to have an SD card loaded with what you want to play. [Here](https://itp.nyu.edu/physcomp/lab-playing-wav-files-from-an-arduino/) is an option for how you could set that up.
- The physical setup may also be a bit complicated -- see if you can model it using some cardboard or other cheaper materials.


### 11/5
- Accessibility -- audio features + digital display
- What materials would be required?
    - Aluminum because it's light, tempered glass
    - OLED is preferred (better brightness/contrast, but also more expensive), LCD is more common -- we have small screens with the Arduino
    - ESP32 instead of Arduino UNO because it can use Bluetooth
    - MPU-6050 sensor (accelerometer, gyroscope)
- What kind of audio feedback?
    - See other digital tools -- buzzer vs. speaker?
- Solar-powered -- required light, will increase production cost
- Next steps: 
    - [Audio output (piezo)](https://www.ardumotive.com/how-to-use-a-buzzer-en.html)
    - [Digital display](https://docs.arduino.cc/learn/electronics/lcd-displays/)
    - [Angle measurement with IMU](https://itp.nyu.edu/physcomp/lessons/accelerometers-gyros-and-imus-the-basics/)

### 10/29
- Considering three add-ons while maintaining the shape and weight of the tool:
    - Laser
        - You can test this by attaching an ordinary laser pointer
    - Digital display
        - Can you use a solar-powered display like for a calculator?
    - Speaker
        - What kind of sound, and what will trigger it? 
- Sending level information to your phone requires (1) storing the level data digitally, and (2) WiFi or Bluetooth to deliver it wirelessly → consider using the [Arduino IOT 33](https://docs.arduino.cc/hardware/nano-33-iot/) and look at [these examples](https://itp.nyu.edu/physcomp/introduction-to-the-nano-33-iot/#wifi-and-bluetooth). 

## Florence: OASO Stylus

### 11/12
- How can you make some of the features of apps like Gravity Sketch easier for the user if you used your stylus?
- Try making some paper prototypes or drawings of the pen -- how would a user know how to distinguish the different features you have identified?

### 11/5
- AR/VR component: Need glasses that can connect via Bluetooth to a pen -- 
    - Any apps that already exist that let you connect headset to pen via Bluetooth. 
    - What are the different ways of tracking pen movement?
- Bluetooth: Pen needs to be able to connect to different devices
- Next steps:
    - Look into XR gloves -- haptic feedback
    - See: 
        - [Wacom VR Pen](https://www.creativebloq.com/3d/draft-what-is-a-vr-stylus-and-who-needs-one)
        - [Logitech VR Pen](https://www.logitech.com/en-us/products/vr/mx-ink.html)
        - What can Gravity Sketch already do, and what would you like to improve?


### 10/29
- Focusing on XR integration while using the pen, recording the sketch so that it can be projected to other surfaces.
    - Two types of implementations: (1) the pen itself records what it draws and delivers that to another device, and (2) the headset uses a camera to record the drawing.
    - What are some existing apps that can do this (or something similar)? How do they work?
        - See: pens for notetaking that record what's being written (I think they use a special kind of paper?)

## Jackson: Wallet

### 11/12
- Working on creating a simulation in Unity -- will users be able to interact with it in VR or in any other way virtually? 
- Experimenting with different designs with cardboard/plastic will help us understand how large a screen is comfortable for users.

### 11/5
- LED attachment:
- Screen attachment:
    - If there's enough space, we can include the LED as well
    - Screen inside vs. outside:
        - Privacy -- what kind of functions would be on either side?
- Next steps:
    - Cardboard + plastic prototype -- think about form, weight
    - Thinking Apple watch-size screen

## Kene: Smoke Alarm

### 11/12
- Considering simulating the smoke alarm model in Unity -- you can use the [Unity Recorder](https://learn.unity.com/tutorial/working-with-unity-recorder) package to create a demo through the editor.
- There are some gas sensors that are readymade, but it will probably be better to get a small one that connects with the Arduino. 
- Existing smoke alarms often do not distinguish between what it senses or how much -- perhaps color or sound could help?

### 11/5
- Interface for the app (on Figma)
    - Thinking about the screen size -- see [Google thermostat](https://store.google.com/us/product/nest_thermostat)
    - Add color to the physical (complete opposite of Google Nest; stand out, but in an aesthetic way) -- maybe more muted colors, so that it stands out but isn't distracting 
- Other smoke alarm apps for reference:
    - [KIDDE](https://apps.apple.com/us/app/kidde/id942334464): can actually share information (e.g., status of alarm, bright colors and icons)
    - [Google Nest](https://store.google.com/us/product/nest_protect_2nd_gen?hl=en-US&pli=1): expensive, alarm itself doesn't have much of a visual 
        - Does ionization still work without connecting it to electricity?
- Problem: 
    - If you're adding a screen, then will people be able to see it? 
- Next steps:
    - Lo-fi rendering of the interface (i.e., screen)
    - Review video on how remote connection between app and alarm works
    - Try to find a system that avoids using batteries (why do smoke alarms need batteries in the first place, if the reaction is chemical?)
    - See: [Arduino Smoke Detector](https://www.geeksforgeeks.org/how-to-make-smoke-detection-alarm-using-arduino/) using the [MQ2](https://www.amazon.com/Analog-Breakout-Arduino-Raspberry-ESP8266/dp/B09DVM5BB8/)
    - Make a 3D model rendering -- try Bezi to render


### 10/29
- Two components -- (1) an app for controlling the smoke alarm remotely, and (2) an interface for the alarm that shows its status
    - Controlling the alarm remotely will require WiFi → consider using the [Arduino IOT 33](https://docs.arduino.cc/hardware/nano-33-iot/) and look at [these examples](https://itp.nyu.edu/physcomp/introduction-to-the-nano-33-iot/#wifi-and-bluetooth).
    - To show the status of the alarm, you will need to connect the chemical and analog information from the alarm with the interface -- how do smoke alarms activate? How can we potentially connect that "switch" digitally?
- The interface will show how many members of the household are connected to the alarm -- this can potentially be a feature for checking in on the household in the event of an alarm (e.g., show who has responded to the notification)

## [Meltem](https://zippy-marble-8bf.notion.site/MELTEM-ALAY-1046f8c35ea580adb9caef20944486bb): Moka Pot

### 11/12
- A water level sensor may be the best tool for measuring when the coffee is ready -- but can all of the components (Arduino, buzzer, sensor) fit within the base of the pot?
- A heat resistant enclosure or something similar will be necessary to protect the electronics from the actual process of making coffee -- how do electric kettles and other tools handle heat? With that in mind, does it make sense to fix the electronics to the base?  

### 10/29
- Goal is to send a signal for when the coffee is ready -- but how do we define "ready"?
    - Time: If the moka pot is a certain size, the amount of time you need to wait is consistent → this setup is simpler and will not need too many components.
    - Level: When the coffee is ready, the water will have risen to the upper chamber of the moka pot, and reach a certain height → requires a sensor that can tell you when it reaches that height with some precision.
        - [Water level sensor](https://arduinogetstarted.com/tutorials/arduino-water-sensor)
        - [Measuring volume of a tank](https://www.instructables.com/Measuring-Volume-of-Water-in-a-Tank-Using-Arduino-/)
        - You can also wait to see if all of the water has escaped the bottom chamber.
- What kind of signal (sound, light)? How does it fit with the aesthetic of the moka pot?
- How can you connect the electronic components safely, and without disturbing the proper functioning of the pot? → consider different ways of placing the electronics.
    - You will likely use a smaller microcontroller than the Unos that we have -- consider something like the [Arduino IOT 33](https://docs.arduino.cc/hardware/nano-33-iot/).

## Nouman: Picture Frame

### 11/12
- Testing out playing and pausing a video with the sensor, but there seem to be some issues -- what if you simplified the example further, so that instead of playing a video, you show/hide an image? You can write a simple function to toggle the `display` styling of the html element.
- Looking into the Llama implementation, it seems that finetuning the model requires some preprocess. See some discussions that people are having about similar issues.
    - [Restrict responses to local data](https://stackoverflow.com/questions/76017774/how-to-restrict-llama-index-queries-to-respond-only-from-local-data)
    - [Limit LLaMa to specific topics](https://www.reddit.com/r/LocalLLaMA/comments/15kkukk/limit_the_inputoutput_of_llama_2_to_specific/?rdt=46927)

### 11/5
- Can fine-tune AI for specific use cases -- Llama is open source, makes it much more extensible. You can feed it data to focus on a specific subject.
    - Want conversation to only happen for the art piece -- feed it only that documentation.
- Challenges: 
    - Mostly chat-based -- so there's an intermediate step of speech-to-text
    - Need a strong GPU to train the model -- try the Hive, AWS EC2 instance
- Next steps:
    - Fine-tuning of LLM.
    - Focus on single speaker for now.


### 10/29
- There are two big pieces to this project: (1) setting up an AI language model that can respond to queries specific to the subject (e.g., a painting), and (2) placing this AI physically in context so that it can detect and interact with passersby.
    - Language model: You may want to start with training/researching how to build a text-based tool that responds to queries that you send it. Some places you could start: 
        - [ChatGPT Wrapper](https://github.com/senrabc/chatgpt-wrapper)
        - [Training a language model](https://huggingface.co/blog/how-to-train)
        - [AI Assistant app](https://getemma.ai/) -- seems to be free for education
        - [Build an AI assistant in Python](https://towardsdatascience.com/how-to-build-your-own-ai-personal-assistant-using-python-f57247b4494b)
        - You'll have to think about how to limit the AI to respond to relevant prompts and not go off the rails. 
    - Physical installation: How will you prompt the visitor? How will you handle multiple inputs? You can test this out using the ChatGPT/a similar app on your phone and sticking it on a wall.

## Srushti: Shower

### 11/12
- Let's dive deeper into the problem at hand -- how do we automate filtering out a pH? Here is an example of [measuring the pH level](https://circuitdigest.com/microcontroller-projects/arduino-ph-meter) with an Arduino -- but this isn't enough for a filter. You will need to add your own kind of mechanism for filtering pH. 
    - One idea: (1) Let the user choose their preferred pH level. (2) If the pH meter measures higher or lower than the preferred level, maybe within some range, then (3) activate a switch to block the water flow, using a servo motor.

### 11/5
- Display for shower -- how do you create different profiles? Requires a separate software.
- See an existing pH filter, can potentially mod/add to it, and connect with mobile through Bluetooth or WiFi. 
- Problem: 
    - How do we make the add-on durable in wet/damp/moist spaces? See inspiration from other.
    - How do you add a new profile? Voice commands? Mobile app?
- Next steps: 
    - Sink hose-attachment, add mod to the shower head to add filter
    - How to add display -- see example of Fontana showerhead; display lets you choose a profile associated with a pH level

### 10/29
- There are two approaches you have proposed taking with the design -- either (1) a system that is installed at home, or (2) a modular tool that you can attach to showerheads.
    - Home: How can you attach a digital touch display with the mechanical settings of a showerhead? See if there are examples in the market today and how they are installed. 
        - If you take this approach, consider a prototype that uses VR to simulate the experience of being in a shower.
    - Modular: Showerheads come in all different shapes and sizes -- but we are able to [replace showerheads pretty easily](https://www.homedepot.com/c/ah/how-to-change-a-shower-head/9ba683603be9fa5395fab9083a1bbe3), which means that they are somewhat standardized. Would it be possible to design a clamp or filter that could go over the showerhead, taking advantage of the more standard design of the shower connection? 
        - An example I found of a [slip-on hose](https://rinseroo.com/)

## [Stacy](https://certain-fight-212.notion.site/Fall-2024-Human-Computer-Interaction-Design-79f22cbe9b614532a0c03558631aee9e): Food Container

### 11/12
- After testing with a smaller container, it seems like the issue is the same -- the camera is too close, and not wide enough to see all of the food. Could multiple cameras be used instead, to record from multiple views? How would this look on the container?
- Look into the [Raspberry Pi camera modules](https://www.raspberrypi.com/documentation/accessories/camera.html) and see how they might serve you. 

### 11/5
- Tested with cardboard, tried with wrapped candy, as well as with cooked food -- ChatGPT was able to recognize in both cases, even though there wasn't that much light. 
- Problem: even though used the wide-angle, it can only detect a small area -- potentially set camera in two parts of the lid.
- Automate the process of taking the picture and asking it to identify
- Next steps:
    - Try with a larger surface screen (e.g., tablet, iPad), or a smaller container 
    - Automation of the queries you're sending to ChatGPT:
        - Shrink down the AI to focus on your specific needs
    - Also look into wider camera (confirm size of iPhone camera)
    - Consider standardizing the size of the lid


### 10/29
- You already found that ChatGPT is able to detect the contents of a picture -- how accurate is it when simulating real life examples?
    - Consider building a sample lid that uses your phone's camera to record and send a photo to ChatGPT. Is there enough light within a sealed container to take a good photo? Do you need a wide angle camera?
- What if the lid was just a display itself, that has the camera on one side and a screen showing the data on the other? You are basically already simulating this with the above.
- For a cheaper, more scalable solution, you will need a camera attached to a microcontroller that can either (1) send the photo to the computer vision tool that will analyze the contents, or (2) conduct image detection itself.
    - If you intend to deliver the data to your phone, you'll need to have a WiFi-enabled microcontroller -- consider using the [Arduino IOT 33](https://docs.arduino.cc/hardware/nano-33-iot/) and look at [these examples](https://itp.nyu.edu/physcomp/introduction-to-the-nano-33-iot/#wifi-and-bluetooth).
    - If you want to conduct all of the computation within the device itself, you'll need a stronger microcontroller than the Arduino -- consider the Raspberry Pi instead.
        - [Computer Vision with the Raspberry Pi, text and examples](https://github.com/PacktPublishing/raspberry-pi-computer-vision-programming)
        - [Example using Raspberry Pi to count coins](https://www.oreilly.com/content/raspberry-pi-cookbook-computer-vision/)
    - If you'd like to use larger, existing models, you should look for a computer vision API that works specifically with food. Some examples I found through a quick search that you might even be able to use with the Raspberry Pi:
        - [LogMeal](https://logmeal.com/api/)
        - [Foodvisor](https://www.foodvisor.io/en/vision/)
        - [bite.ai](https://bite.ai/food-recognition/)

## Vaishnavi: Weight Scale

### 11/12
- Claude is the preferred AI model for responding to relevant queries in a thoughtful way.
- The iHome machine doesn't seem possible to disassemble for any sort of modding -- what if we built our own weight machine from scratch? 
    - [See this example](https://www.instructables.com/How-to-Build-Arduino-Weighing-Scales/) -- for the purpose of a prototype, perhaps you can consider building a smaller-scale machine so that you don't need to source as many [load cells](https://randomnerdtutorials.com/arduino-load-cell-hx711/) and can instead focus on the entire interaction.

### 11/5
- Speaking with a UX researcher -- want to pitch to them.
    - Some resources:
        - [10-20-30 rule](https://guykawasaki.com/the-only-10-slides-you-need-in-your-pitch/): Keep your presentation short and to the point, and include the information the audience wants and needs to know.
        - [Akio Toyoda's Woven City presentation](https://www.youtube.com/watch?v=NME7pGh-7rk): A good example of presentation style -- you don't want to read off of slides or notes!
- Testing ChatGPT, Gemini, Claude:
    - Gemini: Said to consult a professional, gave some context
    - GPT + Claude: Gave complete information, but different details; Claude asked about specifics, while GPT was more general; information was mostly similar
- TTS and STT: exploring options
- Next steps:
    - Test Raspberry Pi: How to send information from laptop to Raspberry Pi and back.
    - How would you connect from weight machine to Raspberry Pi? Is there some way to get the numbers? 
    - Open up scale -- how to add Bluetooth to an existing device?
    - See other models of weight machines with Bluetooth.

### 10/29
- A big part of your design is an empathetic, motivational response to using the scale. To that end, it'll be important to have a text-to-speech model that is able to deliver that nuance through its intonation.
    - Experiment with different services, and check their documentation for how easily you can access their API. Some examples I found through search:
        - [Natural Readers](https://www.naturalreaders.com/online/)
        - [Google Cloud](https://cloud.google.com/text-to-speech)
        - [Speechify](https://speechify.com/text-to-speech-online/)
        - [ElevenLabs](https://elevenlabs.io/)
- Your device will also have to respond to voice input, so you will have to implement the reverse as well -- speech-to-text.
    - Some examples of APIs:
        - [OpenAI](https://platform.openai.com/docs/guides/speech-to-text)
        - [Google Cloud](https://cloud.google.com/speech-to-text/)
- If you'd like to use a more integrated solution, it's likely that ChatGPT and others have solutions for letting you implement live interaction.
    - [OpenAI Realtime API](https://openai.com/index/introducing-the-realtime-api/)
    - [Hume.ai](https://www.hume.ai/)
- To start, simply using your phone to see how AI assistants like ChatGPT, Claude and so on can respond to prompts related to weight data could be effective. A prototype could be sending the data from the scale to one of these AI tools and seeing how it responds.
- Sending the data from the scale to the AI tool will require a microcontroller to handle the data from the machine itself.
    - A Raspberry Pi is effectively a computer, and will be capable of both receiving information from the weight machine and accessing the text-to-speech APIs above, or [conducting text-to-speech itself](https://github.com/rhasspy/piper).
    - A WiFi or Bluetooth-enabled Arduino can be the intermediary between the cloud-based AI and the machine, delivering the data that is interpreted and then given a response via your phone or the Raspberry Pi.