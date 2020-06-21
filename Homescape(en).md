# Intro:
![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/01LogoHomeScape.jpg)

I (Al1) work for ["le lieu multiple"](https://lieumultiple.org/) (the multiple place), at ["l'espace mendes france"](https://emf.fr/) in Poitiers, and Ant1 (devellopeur artist at [MetaluNet](http://metalu.net/)) in Lille, have developed this special confinement app, to make music with sounds found in his house, the idea is to record the sounds of the house to make electro-acoustic proximity music (or house-music, it depends on your culture)  ...

It must be said that our activities stopped abruptly with this filth of covid, and we refocused our activities on audio creation and the creation of a webradio based on podcasts, and it is also for this purpose that this App is in creation, because ultimately it will allow you to record your own creations and upload them to our server, so that everyone can listen to them again. You can also record your own 10 recorded sounds sets, and load other-one.

you can play several at the same time, because you synchronize together on wifi with abl_link ~ it also synchronizes well with [ninjajamm](https://play.google.com/store/apps/details?id=net.ninjatune.ninjaJamm&hl=fr) ,[Beatonal](https://play.google.com/store/apps/details?id=nl.drievier.beatonal&hl=fr) , [G-Stomper Rhythm](https://play.google.com/store/apps/details?id=com.planeth.rhythm&hl=fr), [SNAP](https://play.google.com/store/apps/details?id=com.reactable.densitydrums&hl=fr) (all android or ios), with live ableton, or a with a doing well pd patch...



# Installation:
For an android device, you have to install the [apk](https://github.com/MetaluNetProjects/Homescape/releases/download/1.0-test1/Homescape-release.apk) which is on the github, and the best thing is that after having cloned the whole project on your hard drive, you can launch the syncPatchesToDevice.sh script which will update the apk of the github (which is rather old) to have the last version, to do this you will have to install ADB to chat your Android, then configure your android as a developer, and activate the debugging usb, after you plug it into your computer, launch the script in console, accept permissions etc, and presto ... you will have a brand new Homescape!

For the hacker, or to watch how it works inside, or use it with the mouse with your good sound card and your good microphone to make crazy sounds, or even if you want to help us improve the model, the best is to launch it with pure data (a recent PD is better).

From pd (pure data) you have to open: 0EditMaster.pd but for it to work, you have to go to Help / installer_des_objets_supplémentaires, type the name of the missing libraries, and install them one by one (you obviously have to have a network ...)

you must therefore install the following libraries: zexy, creb, moonlib, iemlib, cyclone, maxlib, abl_link ~, and pof. (you see those in the "declare" in 0EditMaster.pd)

And normally, when you relaunch all the contraption, you should hear my sweet voice say to you: "Welcome to Homescape" (in french!)! If there are lots of errors on the console like couldn't create "something", it means that a library is missing ...

It would be really cool if one of you managed to install it, we would love to have feedback! and then it's a pretty funny app, which you can even play with children, or old people!


# Start:
At start, you arrive on the musical game page, it's a mixing console (with bean faders)
to mute (cut), and unmute (open) the slices (sounds), just press the beans briefly and without moving, when you move and leave it pressed at the same time, it goes up and it lowers the volume fader of the sound.

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/Page-Jeu.png)

## Play:

To play an instrument, you have to press the small logos on the bottom bar, there are 10.

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/BarreInstruments.png)

## Rec:

On each instrument, there is an interface to record the sound which provides the sound material to the instrument:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/EnregistrementInstruments.png)

With the meter you can see the microphone level, you can adjust the automatic triggering threshold for recording with the little green needle.
The record button lets you listen to the sound loaded into the instrument.
The rec button starts recording in 2 stages:
In 1st you hear the voice of the character that you have chosen (for now, it is only me) and who asks you to make sound with a specific object, and in a particular way.
In second you see the rec button flashing, which means that the recording will start as soon as the threshold (set with the small green needle) is crossed.
After 1 second is silent, the recording stops by itself and you can listen to it by pressing play.

# Instruments:

### La machine à laver > The washing machine, automatic rhythmic palindromic cutter:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/MAL.png)

With the programming button on this washing machine, you can change the type of sequence, play on effects, etc.
The spin button determines the speed in 5 positions.
The option button determines the attack of the fragments
The rinse plus button changes the fragments to create new rhythms
The Delayed start button multiplies the tempos by 3, 6, or 9 to make the ternary.
The Start / Pause button to mute or unmute, like the bean.

### Le plateau de couverts > The cutlery tray, delay alternate with infinite feedback:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/PLA.png)

you press and stay pressed on each type of cutlery to supply different rhythmic events with the delay alternate loop which repeats the events in place, then in reverse alternately.
The spoons, very slow and serious.
The forks, slow and medium.
The knives, fast and sharp.
The teaspoons very fast and very sharp.
The timer to set one_shot / alternate, effects, size of the loop etc ... (lots of stuff I still have to do in large part)
The on / off button as usual.
the white reset button to erase and start a new loop.

### Le micro-onde > The nasty palindromic rhythm automatic cutter microwave:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/MIC.png)

With the "watt" button of this microwave, you change the type of sequence, you play on the effects etc ...
The "min" button changes the frequency of a large distortion in band-pass.
The "ttaw" button changes the pitch of the fragments.
The "nim" button changes the attack of the fragments.
the "speed" button with 5 LEDs multiplies the speed.
And the "on/off" button.

### Le bidon >  The canister, self-tuned melodic track-pad:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/BID.png)

When you press, leave it pressed (or clicked with your mouse if you are on a computer) and slide from top to bottom and from right to left, you see a small container under your finger, and you go create by drawing a melody, up / down = pitch of the note, and right / left = speed of the notes.
The movements are recorded and can turn in a loop if you start, allowing you to easily create small melodies.
The white reset button to erase its movement (and its melody at the same time).
The on / off button as usual.
And the precision button which allows you to tune to the preprogrammed harmonic chord.

### La grille de four > The oven rack, a granular time-stretcher with random time dispersion:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/GRI.png)

When you press, leave it pressed (or clicked with your mouse if you are on a computer), slide from top to bottom and from right to left, you see a small wooden spoon under your finger, and you will play by drawing the course of the recorded sound, up / down = dispersion of the granules of sound, and right / left = temporal position of the recorded sound.
The movements are recorded and can rotate in a loop if you start, allowing you to easily create small sequences.
The white reset button to erase its movement (and its sequences at the same time).
The on / off button as usual.
And the programming button which allows you to change the type of stretch and effects

### La baignoire > The bathtub, self-tuned melodic bass track-pad:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/BAI.png)

When you press, leave it pressed (or clicked with your mouse if you are on a computer) and slide from top to bottom and from right to left, you can see a little puppy outlet under your finger, and you will create by drawing a melody, top / bottom = pitch of the note, and right / left = speed of the notes.
The movements are recorded and can turn in a loop if you start, allowing you to easily create small melodies.
The white reset button to erase its movement (and its melody at the same time).
The on / off button as usual.
And the precision button which allows you to tune in to the preprogrammed bass note.

### La règle > The rule, self-tuned melodic soloist track-pad:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/REG.png)

When you press, leave it pressed (or clicked with your mouse if you are on a computer) and slide from top to bottom and from right to left, you see a large metal ruler under your finger, and you will create by drawing a melody, up / down = pitch of the note, and right / left = speed of the notes.
The movements are recorded and can turn in a loop if you start, allowing you to easily create small melodies.
The white reset button to erase its movement (and its melody at the same time).
The on / off button as usual.
And the precision button which allows you to tune to the preprogrammed harmonic range.

### L'aspirateur > The vacuum cleaner, self-tuned melodic track-pad:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/ASP.png)

When you press, leave it pressed (or clicked with your mouse if you are on a computer) and slide from top to bottom and from right to left, you see a vacuum cleaner under your finger, and you will create by drawing a melody, up / down = pitch of the note, and right / left = speed of the notes.
The movements are recorded and can turn in a loop if you start, allowing you to easily create small melodies.
The white reset button to erase its movement (and its melody at the same time).
The on / off button as usual.
And the precision button which allows you to tune to the preprogrammed harmonic chord

### Les verres > Glasses, Track-pad of self-tuned melodic soloist:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/VER.png)

When you press, leave it pressed (or clicked with your mouse if you are on a computer) and slide from top to bottom and from right to left, you see a large metal ruler under your finger, and you will create by drawing a melody, up / down = pitch of the note, and right / left = speed of the notes.
The movements are recorded and can turn in a loop if you start, allowing you to easily create small melodies.
The white reset button to erase its movement (and its melody at the same time).
The on / off button as usual.
And the precision button which allows you to tune to the preprogrammed harmonic range.

### Le mixeur > The mixer, granular time-stretcher with random time dispersion:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/MIX.png)

When you press, leave it pressed (or clicked with your mouse if you are on a computer) and slide from top to bottom and from right to left, you see a small wooden spoon under your finger, and you will play by drawing the course of the recorded sound, up / down = dispersion of the granules of sound, and right / left = temporal position of the recorded sound.
The movements are recorded and can rotate in a loop if you start, allowing you to easily create small sequences.
The white reset button to erase its movement (and its sequences at the same time).
The on / off button as usual.
And the programming button which allows you to change the type of stretch and effects.

# Parameters:

From the game page (logo note), you can access the configuration page (gear logo), on which you can:

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/Page-Parametre.png)

## Modes:

Choose your character, the voice that will guide you for the recordings etc ... And you can also create or edit one if you have unlocked it correctly.

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/EditMode.png)

## Sets:

Load or save a set of prerecorded sounds, you can also edit a set if you have successfully unlocked.

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/ChargerSet.png)

## Lock/Unlock:

To unlock, you have to press the small padlock at the top right and slide on the left over the entire length. When you have done that, you can see that the padlock is open.

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/Cadena.png)

## Sequences:

Load sequences of pre-written tablatures and tempos by choosing a song and being guided in rotten frenchy English.
when you have loaded a song, you choose its part, and you press play to start the song.

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/ChargerSong.png)
![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/PartsPlay.png)

## ?:

If you press on the question mark "?", you will see if other androids or computers are connected

## Edit scores and bpm:

By pressing EDIT you can adjust the tempo, to adjust the bass note, chord notes, and scale notes, you must press the BASS, CHORD buttons, simultaneously with the virtual keyboard.You can also adjust the latency of the synchronization to more precisely match the tempo in ms with "lat."

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/Edit.png)

The AUDIO ON button triggers the metronome.

## Record a mixtape:

By pressing the mixtape cassette, you can select a mixtape and press OK to listen to it

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/Mixtape.png)

And you can create a new one by pressing "+"
 
![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/EnregistrerMixtape.png)

When you are recording, the mixtape flashes red, it records for 3 minutes, or you can stop recording with a fade-out of 5 sec, if you press mixtape again, in this case you see mixtape flashing red faster

![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/EnregistrementMixtape.png)

At the recording end, you will hear a message confirming the saving, and it will appears in the mixtape list, if not, press ![](https://github.com/MetaluNetProjects/Homescape/blob/master/WikiCollec/Refresh.png) to refresh the list.

To recover the mixtapes audio files:
You will have to go with a file explorer to:
/Android/data/net.Metalu.Homescape/files/pd/data/mixtape/YourMixtape,
and recover the mixtape.wav file located in the folder, which you will then have to transform into mp3 (there is a plethora of app on the store to do this), to be able to send it by email to whoever you want, but particularly to me, to my address: al1@metalu.net, I would listen to them with relish, and I will send those on EMF radio, the Espace Mendes France podcast radio. It is on it is not simple, but it is not either insurmountable, thereafter, we should do something simpler ... But hey.
