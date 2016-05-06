### This is a course repository for the Parsons School for Design MFADT class "Recursive Reality", Spring 2016

JOIN THE CLASS SLACK: https://spring2016-recursive.slack.com

### VR INSTALLATION PROCESS / TROUBLESHOOTING
https://github.com/radiatoryang/spring2016_recursivereality/wiki/VR-installation-process-and-troubleshooting

### NEW TO UNITY? DO THE ROLL-A-BALL TUTORIAL
Do this tutorial; it'll take maybe an hour or two, but it will give you a good basis in Unity http://unity3d.com/learn/tutorials/projects/roll-ball-tutorial

***

# FINAL HOMEWORK, DUE MAY 13
- prepare for last demo / presentation
- you will be asked to talk briefly about your project: the initial concept, how it changed, what gave you trouble, what was fun to do
- work on your final project deliverable
- (optional) bring a food / school-appropriate beverage / treat to share with the class

## FINAL PROJECT DELIVERABLE DUE ON MAY 20 (one week after last class; submit via Slack message)
- 1 screenshot or image, from inside VR
- a video of your project (put on YouTube or Vimeo etc)
- 1 paragraph description (what is it? what do we do in it?)

***
***
***

# WEEK 12, april 15

- NO CLASS NEXT FRIDAY (APRIL 22) -- Robert has to give a talk in Berlin! -- please ask Bryan (or trusted classmates) if you need any help with anything
- read ch. 4B (second half of chapter 4) of Hamlet on the Holodeck, pg 110-125 (check Slack for PDF)
- **SHOW FINAL PROJECT PROGRESS!!!**

# WEEK 11, april 8

- read ch. 4A (first half of chapter 4) of Hamlet on the Holodeck (check Slack for PDF)
- bring a plan for your final project

### WHAT IS YOUR FINAL PROJECT?
- you can do a group project
- OK to share this project with another class, just tell the other teacher too
- you can continue off your midterm (but if you do, expand the concept)
- you also don't have to make anything (you can also perform or write something)

***

# week 10, april 1

## make a small short narrative experience using photospheres
- have at least 3+ rooms / ohotospheres
- include audio for at least one room (you can record your own, use music, or go to freesound.org )
- let it be interactive somehow (click on invisible buttons? raycast?)
- you can use other peoples' photospheres (e.g. SphereShare.net, HDR Labs)... to download photosphere textures at SphereShare.net, just use a URL like http://sphereshare.net/SphereShareServer/www/spheres/[IMAGE_ID].jpg -- where [IMAGE_ID] is the hexadecimal hash at the end of a sphere's URL, like "ba9687a32a980c104c6a32266ee48fb8"

#### step 1: get "Goggle Street View" photosphere app for your phone

IOS: https://itunes.apple.com/us/app/photo-sphere-camera/id904418768
ANDROID: https://play.google.com/store/apps/details?id=com.google.android.street&hl=en

#### step 2: configure Street View's app settings 
enable "Save To Album" (or "Save to Camera Roll")

#### step 3: make photospheres
http://geojournalism.org/2015/02/create-immersive-photo-experiences-with-google-photo-sphere/
https://support.google.com/maps/answer/6273385?hl=en

#### step 4: e-mail yourself the JPG, or save it Dropbox or Google Photo or whatever

#### step 5: bring the JPG into Unity

#### step 6: drag and drop it onto a 3D Sphere

#### step 7: configure Sphere material: set material shader to "Unlit/Photosphere" 
<pre>
// Unlit shader. Simplest possible textured shader.
// - no lighting
// - no lightmap support
// - no per-material color

Shader "Unlit/Photosphere" {
Properties {
    _MainTex ("Base (RGB)", 2D) = "white" {}
}

SubShader {
    Tags { "RenderType"="Opaque" }
    LOD 100

    // hide the front of a polygon, only show the back of a polygon
    Cull Front
    
    Pass {  
        CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #pragma multi_compile_fog
            
            #include "UnityCG.cginc"

            struct appdata_t {
                float4 vertex : POSITION;
                float2 texcoord : TEXCOORD0;
            };

            struct v2f {
                float4 vertex : SV_POSITION;
                half2 texcoord : TEXCOORD0;
                UNITY_FOG_COORDS(1)
            };

            sampler2D _MainTex;
            float4 _MainTex_ST;
            
            v2f vert (appdata_t v)
            {
                v2f o;
                o.vertex = mul(UNITY_MATRIX_MVP, v.vertex);
                o.texcoord = TRANSFORM_TEX(v.texcoord, _MainTex);
                UNITY_TRANSFER_FOG(o,o.vertex);
                return o;
            }
            
            fixed4 frag (v2f i) : SV_Target
            {
                fixed4 col = tex2D(_MainTex, i.texcoord);
                UNITY_APPLY_FOG(i.fogCoord, col);
                UNITY_OPAQUE_ALPHA(col.a);
                return col;
            }
        ENDCG
    }
}

}
</pre>

#### step 8: put a camera inside the sphere, test in VR, make sure it works

#### step 9: setup Button UIs, add interactivity 
* for more info: https://unity3d.com/learn/tutorials/modules/beginner/ui/ui-button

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