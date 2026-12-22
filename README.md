SETUP INSTRUCTIONS :
- On Windows:
  - Download the ImageEditor-Windows.zip folder
  - Unzip the folder and double click the .exe file inside
  - Follow the installation process
- On a Debian-based OS
   - Download the ImageEditor.deb file from the latest release.
   -  Download the app from the .deb file.
   -  The app should've been installed on your computer with the name "image-editor-exe".
- To contribute, you should setup [Tauri](https://v2.tauri.app/) and clone the repo, then running "npm run tauri dev" while in the folder you cloned it in should work?

What is this?
This is a [Tauri](https://v2.tauri.app/) app, meaning it uses html, css and javascript for the frontend of a desktop app, with possibilities to make a backend in Rust (my beloved)
**The goal of this project was to port the app from a website to a desktop app using tauri**
The website was already made, I copy-pasted the html, css and javascript and modified it to fit the desktop app vibe, as well as get rid of the A.I.-generated visuals (I was young and dumb back then)
I did not make all of that in 7 and a half hour, all I did was touch the html and css, as well as fix some things that did not work the way it should.

Made using Tauri with plain HTML, CSS and JavaScript
Used LibreSprite for the default image and the site's icon, and this very app to transform the background image.
No A.I. was used to port the project to the executable version, though good old me did use it for debugging and some parts of the code, especially the UI colors and layout (which I remade entirely).

Original project motivation:
In one of my team projects, we had a problem with images not having enough transparent padding on the sides, making them stretch out over a mesh and look weird, and the solutions with the game engine were too complicated for our puny brains to understand.
So I decided to use PIL to add transparent padding to an image, and it worked pretty well.
However, when I quit the development team,  they still needed a way to add padding to images...
That's when I had the idea to make this Image Editor, since it didn't need any backend and thus could be posted on pages, and I didn't know what else to make...

It was a very useful project, that I would actually use from time to time, but having to go to github pages and have an internet connection every time I wanted to use it was annoying, so I made this executable version.
The executable launches much faster than a browser page even loads, and fits in 6MB, so it's really a nice addition to my toolset :fire:

This works like many other image editors, you upload the image you want to modify, either by browsing through your files or dragging one into the designated area (that took me some time to make lol).

Upload button : 

<img width="150" height="230" alt="image" src="https://github.com/user-attachments/assets/c0932858-d66a-4bf4-92fd-9aa5e5e625c3" />

You can then recolor it, change specific colors, change its opacity, add padding to it, merge multiple images into one, add text and more.
At first I only wanted to add a few features but I got carried away...

You can do things like that :

<img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/a8d33bb8-95ea-4c4b-a3ee-817052826d46" />

(that's my pfp but modified) and I think it's pretty useful.

Since the V2, you can now edit an image multiple times in a row by clicking the button "Edit created image", this wasn't possible in the V1 as it used one web page per mode.

When you're satisfied with the result, the only thing left for you to do is download your image.
You also have access to a layer system that allows you to modify multiple images separately, then merge them, without using the merge images tool (which is kinda useless now...)

I also added Keybinds because why not?

Enter : Apply the modifications

Shift + X : Clear the canvas

Escape : Download the image

Tab : re-edit the image

<img width="640" height="340" alt="image" src="https://github.com/user-attachments/assets/fb281af9-d38f-4322-8462-e950267c1f17" />

Every time you modify a parameter or update an image, the main script calls a function to process the image, this function will then modify the image according to the mode you chose and the parameters you put in.
Most modes use HTML's canvas element to read the image data which allows you, similarly to PIL in Python, to iterate over every pixel in the image, and change it to your heart's desire.

For example, if you choose to put a white color filter, the script will iterate over every pixel and change its RGB code to a grey one.
Other modes just draw the image in a different place, or rotate it or distort it using already existent canvas features.
