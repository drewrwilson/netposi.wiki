# Recording Guide

The purpose of this guide is to outline the best practices for podcast recording, for both field and studio recording. 

## Field Recording

Field recording is recording anywhere outside of a studio. Following the best practices will ensure you record usable audio. 

### General Best Practices

* Always capture 5 seconds before anyone starts talking (to obtain the background noise fingerprint)
* Record everything in the same location in the room, preferably all at once, to keep the background noise consistent.
* The mic needs to be close to the audio source, and they should be talking into the mic. 

### In Person Field Recording (iPhone / Android) 

When you've just ran into someone you want to interview, there is always an opportunity to record. Using your iPhone/Android as a microphone works wonders in tight situations. Just follow the steps: Find a quiet place, use the built in Voice Memos app, and hold the phone with the microphone close to the audio source (the microphone is on the bottom of the phone). The last step is the most critical, the phone needs to be very close to their mouth (about the distance of your longest finger). If you want to record yourself as well, you're going to have to do the reporter mic strategy and move the mic back and forth. Try to match the volume of your voice to the person you are interviewing, and make sure the mic distance is constant as well. 

When using this recording method, there will be background noise. It's especially important to follow the general rule of capturing a few seconds before talking beings and after it stops in order for editing to get the fingerprint of the background noise and mask it with transitions. If the background noise is louder than average, record a full minute of it for masking use. 

### Skype/Hangouts/Computer recording
Skype and Hangouts are the go-to options for field recording, since it's easier to setup a video call rather than a in person meeting. There are a few parts to the recording process

#### Environment

The key to a good recording is the environment, especially in a Skype interview. Both you and the interviewee need to be the quietest room available (a room with the AC on is not quiet), and preferably using a dedicated microphone (Apple Earbuds for the interviewee are better than a Macbook mic), if you want to be using your audio in the final cut, you should also be using the best dedicated microphone available (Yeti / Earbuds). 

#### Recording the audio (Mac)

##### Setting up the audio flow

To record the audio from your computer, you need to [install Soundflower](https://github.com/mattingalls/Soundflower/releases/tag/2.0b2). _"Soundflower is a Mac OS X kernel extension that enables audio to be passed between applications. It acts as a virtual audio device, with both inputs and outputs. With it, any audio application can send and receive audio."_ Basically, it lets you change the output device of your computer to something you can listen in on. 

The next step is muxing your speakers (so you can still listen to the audio) and the Soundflower channel (so you can record the audio). To do this, open Audio MIDI Setup (Applications > Utilities > Audio MIDI Setup), hit the plus and select "Create Multi-Output Device." Then select both the Built-in Output (your speakers/headphones) and Soundflower 2ch (the virtual audio device). Next, we mux your mic (so your voice is recorded) and the previous muxed device (so the computer audio is recorded but still played out). Hit the plus and create a "Aggregate Device" and select Built-in Microphone (or the Microphone you're using for the interview), and Soundflower 2ch. Finally, go into Skype > Prefs > Audio/Video > Speakers and change the output device to the "Multi-Output Device". Now, sound will be routed both to your headphones as normal, and the virtual audio device that you can record. (If you are not using Skype, go to System Preferences > Sound > Output and change the output device there). 

[Here is a handy visualization of what is happening.](http://i0.wp.com/justinh.org/wp-content/uploads/2013/08/E4B9F9ENXb0e7JB847LQfhdL.jpg) The Built-In Output (your computer speakers) is working like normal (receiving the Skype audio). And QuickTime/Audacity is receiving both the Skype Audio and your mic audio.  

#### How to actually record? 

##### QuickTime Player (easy mode)

Open QuickTime Player (Applications > QuickTime Player) and do File > New Audio Recording. Hit the dropdown next to the record button and select the Aggregate Device. You should see the levels meter visualizing the computer audio, and your mic audio. You're all set, just hit record and have a skype conversation like normal.

##### Audacity (harder mode)

Open Audacity and change the dropdown next to the microphone icon to the Aggregate Device. To see if it's working, hit the record button and watch the levels. If it's working correctly, all you need to do is hit record and have the skype conversation as normal, then hit record again to stop the recording. 


## Studio Recording

The best situation is finding a studio that is willing to lend you their time and resources. All you need to do is follow the instructions of the engineer, and everything should be taken care of. Try to make the interview process as fast as possible, as the audio engineer is known to grow restless fast. Bring a USB with you to get the audio files at the end of the session. 
