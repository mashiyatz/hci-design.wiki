# Project Updates
Progress reports and meeting notes for the prototyping phase of the class project.

## Aditi: Level Tool  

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

### 10/29
- Focusing on XR integration while using the pen, recording the sketch so that it can be projected to other surfaces.
    - Two types of implementations: (1) the pen itself records what it draws and delivers that to another device, and (2) the headset uses a camera to record the drawing.
    - What are some existing apps that can do this (or something similar)? How do they work?
        - See: pens for notetaking that record what's being written (I think they use a special kind of paper?)

## Jackson: Wallet

### 10/29
-

## Kene: Smoke Alarm

### 10/29
- Two components -- (1) an app for controlling the smoke alarm remotely, and (2) an interface for the alarm that shows its status
    - Controlling the alarm remotely will require WiFi → consider using the [Arduino IOT 33](https://docs.arduino.cc/hardware/nano-33-iot/) and look at [these examples](https://itp.nyu.edu/physcomp/introduction-to-the-nano-33-iot/#wifi-and-bluetooth).
    - To show the status of the alarm, you will need to connect the chemical and analog information from the alarm with the interface -- how do smoke alarms activate? How can we potentially connect that "switch" digitally?
- The interface will show how many members of the household are connected to the alarm -- this can potentially be a feature for checking in on the household in the event of an alarm (e.g., show who has responded to the notification)

## [Meltem](https://zippy-marble-8bf.notion.site/MELTEM-ALAY-1046f8c35ea580adb9caef20944486bb): Moka Pot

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

### 10/29
- There are two approaches you have proposed taking with the design -- either (1) a system that is installed at home, or (2) a modular tool that you can attach to showerheads.
    - Home: How can you attach a digital touch display with the mechanical settings of a showerhead? See if there are examples in the market today and how they are installed. 
        - If you take this approach, consider a prototype that uses VR to simulate the experience of being in a shower.
    - Modular: Showerheads come in all different shapes and sizes -- but we are able to [replace showerheads pretty easily](https://www.homedepot.com/c/ah/how-to-change-a-shower-head/9ba683603be9fa5395fab9083a1bbe3), which means that they are somewhat standardized. Would it be possible to design a clamp or filter that could go over the showerhead, taking advantage of the more standard design of the shower connection? 
        - An example I found of a [slip-on hose](https://rinseroo.com/)

## [Stacy](https://certain-fight-212.notion.site/Fall-2024-Human-Computer-Interaction-Design-79f22cbe9b614532a0c03558631aee9e): Food Container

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