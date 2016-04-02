### This is a course repository for the Parsons School for Design MFADT class "Recursive Reality", Spring 2016

JOIN THE CLASS SLACK: https://spring2016-recursive.slack.com

### VR INSTALLATION PROCESS / TROUBLESHOOTING
https://github.com/radiatoryang/spring2016_recursivereality/wiki/VR-installation-process-and-troubleshooting

### NEW TO UNITY? DO THE ROLL-A-BALL TUTORIAL
Do this tutorial; it'll take maybe an hour or two, but it will give you a good basis in Unity http://unity3d.com/learn/tutorials/projects/roll-ball-tutorial

***

# week 10, april 1

### make a small short narrative experience using photospheres
- have at least 3+ rooms / ohotospheres
- include audio for at least one room (you can record your own, use music, or go to freesound.org )
- let it be interactive somehow (click on invisible buttons? raycast?)
- you can use other peoples' photospheres (e.g. SphereShare.net, HDR Labs)... to download photosphere textures at SphereShare.net, just use a URL like http://sphereshare.net/SphereShareServer/www/spheres/[IMAGE_ID].jpg -- where [IMAGE_ID] is the hexadecimal hash at the end of a sphere's URL, like "ba9687a32a980c104c6a32266ee48fb8"

***

***

# week 7, march 11
### MIDTERM DELIVERABLE DUE ON MARCH 21 (Monday) (to turn it in: message it to me in the Slack! turning it in early is OK)
- 1 screenshot or image, from inside VR
- a video of your project (put on YouTube or Vimeo etc)
- 1 paragraph description (what is it? what do we do in it?)

### how to record and document your VR project

1) Get OBS Studio, download and install it

2) Configuring OBS Studio to output to file -- click "Settings" button > click "Video" sidebar > switch top center dropdown to "Advanced" > change mode to "FFMpeg file output" and select where on your computer the video files will go

3) Created a new "scene", added video sources for that scene

4) add a "Video Capture Device" source = webcam

5) add a "Window" source = VR thing in Unity, or ideally a standalone build

6) press "Start Recording"... when you're done, click "Stop Recording"

additional notes for MAC OSX: 
- you might have to click the "inject" button to record your screen
- you will need "Soundflower" https://github.com/mattingalls/Soundflower to pipe your desktop audio through OBS

***

***

# week 6, march 4
- ok new raycast code that will hopefully work on Windows and OSX: https://gist.github.com/radiatoryang/6a838424b3dbfaacd22f (replace your "Ray ray" line with lines 38-52)
- how's your midterm project going? let's test!
- animation in Unity, animation logic ("Mecanim")

### homework: have your prototype mostly working! be ready to discuss and demo your project!

### next week:
- last class before spring break (I'm away in SF for GDC Mar16-18)
- short demo / presentations about our projects
- how to record video documentation of your VR project
	(requirement for your deliverable)
- let's talk about lighting
- midterm project deliverable is due the Monday of spring break

***

***

# WEEK 4 HOMEWORK, due Feb 26:

### make a first prototype for your midterm

### MIDTERM: make a *physically-comfortable* stationary VR experience
- input methods are up to you (gaze-trigger, keyboard input, mouse input)
- must be interactive in some form
- 2-5 minutes, ideally just in 1 room


***
***

# WEEK 3 HOMEWORK, due Feb 19:
### build a small space in Unity with thing(s) that do stuff when we look at them
- when we look at a dinosaur, does it roar? when we look at a tree, does it grow? keep it simple, but still be interesting
- code from class: [VRUtility.cs](https://github.com/radiatoryang/spring2016_recursivereality/blob/master/week03/Assets/scripts/VRUtility.cs) and [RaycastGaze.cs](https://github.com/radiatoryang/spring2016_recursivereality/blob/master/week03/Assets/scripts/RaycastGaze.cs) -- *PUT THE RAYCASTGAZE.CS SCRIPT ON AN OBJECT WITH A COLLIDER (THE THING YOU WANT TO LOOK AT)*
- to learn more about raycasting: https://unity3d.com/learn/tutorials/modules/beginner/physics/raycasting

### read ch. 1 of "Hamlet on the Holodeck" by Janet Murray (check Slack for PDF excerpt), be ready to discuss in class next week

***
***

# WEEK 2 HOMEWORK:
### build a large landscape to explore in VR
- use the Terrain tool, have some trees and grass... try to fill the entire Terrain http://docs.unity3d.com/Manual/script-Terrain.html
- have fog, have custom skybox
- import some background sound (birds chirping, wind, or it can be music) (1. put the file in the Assets folder, 2. drag it from Project tab into your Scene tab)
- use the First Person Controller, let us walk around and explore your world; don't forget to modify line 100 to use the Main Camera forward instead of the body's forward (https://github.com/radiatoryang/spring2016_recursivereality/commit/80a54eb01f5b1e163afe150183e62933487d555a)

### read a short story "The Veldt" by Ray Bradbury http://www.veddma.com/veddma/Veldt.htm

### Bryan's office hours: Wednesdays 1:30-4 and/or Fridays before class

***

***

# WEEK 1 homework:
- try to get the Demo Scene running on Oculus DK2 with your laptop
- install, download, and activate Unity v5.3.1p4 http://unity3d.com/unity/qa/patch-releases
- watch Star Trek The Next Generation episode 1x15 “11001001” (free on Hulu: http://www.hulu.com/watch/441981)