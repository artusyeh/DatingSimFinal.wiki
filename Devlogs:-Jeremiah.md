# **Milestone 1:**

This week, the project advanced significantly functionally and visually. The timer system was integrated into the scene, which stops and resets depending on the dialogue choices. I also began experimenting with the Minit timer mechanic; for this milestone, the focus was on simply getting it functional and integrated, with plans to refine and smooth out its behavior in upcoming milestones. I plan on making it 60 seconds but for testing purposes, I made it 15 seconds to complete the scene just to test the countdown and to see if the reset mechanic worked. I also worked on improving player feedback by adding particle effects and sounds were added to button choices, providing clear responses for correct and wrong decisions. Dialogue branching now supports proper right and wrong paths, with different particle effects for the good/bad endings. A custom dialogue box sprite was designed and implemented to frame text more cleanly, improving the overall UI. I mainly wanted to accomplish getting the timer mechanic to work and making the choice selection work well (Correct and incorrect choices made). I also worked on the UI and wanted to capture the same vibe as the art; I like how the dialogue box and colors turned out. I have yet to implement my button sprites, but I plan on doing so in my next milestone and trying to finish most, if not all, of the UI for the game. For the pair programming I was the driver of the group and was lead to script the nodes in the JSON to get the dialogue and specific branches working. Overall, I’m happy with the progress I made this week. My main goals were to get the timer working and finalize the choice system, and I feel like I accomplished both while also improving the UI visual polish of the scene.
<img width="1629" height="901" alt="image" src="https://github.com/user-attachments/assets/5c39173f-23c2-4940-a9ea-ec8db0f4fe7c" />
<img width="477" height="640" alt="image" src="https://github.com/user-attachments/assets/202e2748-2759-457a-b9d8-c0fb9ef70ad1" />

[DESIGN DOC/FOLDER](https://drive.google.com/drive/folders/1UrXU95zWvUtXHomlyvOYDGCuuP-0HALA)

# **Milestone 2:**

For the devlog this week, I focused mainly on the player feedback and smoothing out the game feel, mainly for clarity on the Minit timer mechanic. One of the main things I was working on this week was implementing screen shake tied to the different choices being made. Wrong decisions trigger a more intense shake, while correct choices have a more subtle shake. I added these in hopes to emphasize the weight of each choice being made.

I also messed around with the audio for the timer countdown as I wanted to emphasize how stressful it could be in that situation, so I added a ticking sound and played around with the pitches of it for the last ten seconds to indicate the player is running low on time. I also introduced a basic fade transition between scenes. In the future, I want to play around with different transitions as I want to see if I can be more creative than it just being a basic fade, but for now, I just wanted to add something visually smooth for the player to go from one scene to the next.

With improving the game feel and player feedback in mind, combining screen shake, sound adjustments, and visual prompts made the choices feel more impactful than they did last week. During pair programming, I helped narrate the basic screen shake mechanic and get everything to feel smooth. I then later implemented it into the choice dialogues, tying everything all together.

I also added some chill BGM for the game, which I felt went with the overall theme of our game. When making a wrong decision, I made it to where it completely cut off the music to give the theme of suspense, and all you hear is the timer ticking, which gets rid of that playful, flirty vibe.

Overall, I’m really happy with the things I made this week. My main goals were to enhance player feedback and make the core interactions feel more dynamic. We're still working on the second scene's narrative/story, so we have yet to implement that in, but by next week, we hope to get that scene up and running, along with some more visual and game polish. For rescoping, we thought we could get ahead on our narrative by this week, but overestimated how hard it is doing the narrative lol, so we pushed some of our deadlines for later milestones for the narrative to be written and implemented.

<img width="262" height="349" alt="image" src="https://github.com/user-attachments/assets/024ae22c-3b01-4b65-8c5a-b536824d7a6e" />


# **Milestone 3:**
One of the biggest updates this week was implementing a subtle zoom-in effect that triggers when choosing a specific wrong dialogue branch. This zoom adds a strong sense of tension and will also serve as the base for a jumpscare feature we plan to develop next week. The goal is to make wrong decisions feel more intense and suspenseful to reinforce the game's horror tone.

I also worked on fixing the scene transitions between the video/cutscenes and the regular scenes because I had scripted it so it transitioned only on videos, so I had to fix it and write a script that transitions with non-video scenes as well.

For polishing, I added new heart and heartbreak sprites and took off the pngs that were previous placeholders for the sprites. I also designed a different dialogue box for Aiko to clearly differentiate her speaking from the player's speaking. This is to give more clarity on who is speaking, and it doesn't get confusing.

Another last-second addition this week was working on the title screen/main menu of the game. It’s currently in a beta phase, but the basic layout is functioning, and I have visions on some other small additions I want to add to make the menu feel crisp/interactive, if thats the right word. I want to maybe make it to where the character's eyes follow your mouse cursor, which I think will be pretty cool to implement if it looks good enough when testing it. 

I'm still also playing around with the timer mechanic and ending scenes because I find sometimes that the dialogue for the bad branches will finish before the timer is done, and you're kinda just sitting there waiting for it to end, so I was playing around with it instantly ending after the bad dialogue branch finishes playing.

<img width="261" height="346" alt="image" src="https://github.com/user-attachments/assets/5df9e13f-f729-453f-920e-0ac6df15a6f8" />


# **Milestone Final:**
For the final version of the project, I focused on writing the narrative and refining small details throughout the game, including sound design and adding a warning screen. By working on the narrative, I wanted the confession scene to feel like the characters had closure, and it felt like the vibe of all the other scenes throughout the game.

I also added final touches, such as changing the background music for different scenes and adjusting the pitch in one scene to create a more eerie, horror-type of vibe. Additionally, I experimented with post-processing effects for the warning screen, using noise to create a static effect. To further enhance the horror-like feeling, I gave the text a glitch jump-like effect, along with a glitch sound effect, to match that unsettling tone.

Overall,  I’m happy with how the game came together and how these small details helped reinforce the atmosphere of the experience for the game.


<img width="1060" height="514" alt="image" src="https://github.com/user-attachments/assets/588fc770-ab35-41ad-96b3-55db661903dd" />

