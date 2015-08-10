#Getting Started

All projects require tools including those of a digital nature.  This will be our collection of different tools and resources for getting started in Virtual Reality App development.  This list is not considered to be all inclusive, and also it should be noted that VR Apps can be done without using all listed tools.

##Current Known Tooling
1. Three.js
2. [Boiler Plate Repo](https://github.com/borismus/webvr-boilerplate) || [Our wiki tutorial](https://github.com/poetic/VR-Docs/wiki/Web-VR-Boiler-Plate) (framework independant)
3. https://github.com/poetic/poetic-vr-boilerplate/ (meteor smart package)
4. Google Cardboard of some kind: https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=google+cardboard&tbm=shop
5. Occulus Rift: https://www.oculus.com/en-us/
6. Occulus compatible Chromium: https://drive.google.com/folderview?id=0BzudLt22BqGRbW9WTHMtOWMzNjQ

###Next
With these tools you will be able to accomplish the basic level of an up and running virtual reality app, with minimum boilerplate requirements.

###Continuing Education
In addition to the trickiness of getting Virtual Reality up and running across multiple devices and still having fallbacks to non VR based visitors/users, there is a bit of extra knowledge required to get comfortable thinking 3d. This is what I'm going to label as continued resources. These will lead to a better understanding and easier workflow, though it is not required to continue into this section to just get going and playing around in VR.

1. https://aerotwist.com/tutorials/getting-started-with-three-js/ I found this website extremely useful for covering the basic levels of three.js and how to program around them. These series of tutorials can be followed directly or just used as reference when you get stuck. Either way it is a great bookmark to have around.

2. http://3dhelloword.meteor.com/  This is a short tutorial (that can be toggled by clicking the 'for nerds' button) that I wrote for just getting the basics of 3d programming in a web based environment.  It covers skinning a 3d model with diffuse, spectral, and bump maps.  As the name suggests it is oriented around making a 3d earth to display in the browser. It is also a collection of smaller tutorials to get the overall project done.  This is about a 3-4 hour project from scratch or you can clone down the repo from https://github.com/JohnRodney/meteor-threejs-hello-world.

3. Quaternions. This was probably the hardest concept for me to fully understand when it came to 3d rotations. It is important to know from the start that without quaternions it is nearly impossible to have a solid working 3d rotation framework without gimbal lock (https://en.wikipedia.org/wiki/Gimbal_lock) if you don't use quaternions.  The basic definition is covered here: https://en.wikipedia.org/wiki/Quaternion. For continued understanding of using them in three.js: https://github.com/mrdoob/three.js/wiki/Using-Matrices-&-Object3Ds-in-THREE.