# **Milestone 1:**

This week I made progress across several core areas of the project, especially with the dialogue system, character art, and cutscene animations. I expanded and refined the JSON-based dialogue structure and walked my partner through how to modify it, ensuring that branching choices load correctly during gameplay. I also organized the dialogue nodes to make future writing and implementation cleaner and more efficient.

On the art side, I created modular character sprite parts by splitting the character into separate layers such as eyes, mouth, hair, and body. I imported these components into DaVinci Resolve and began building animated cutscenes, individually animating each layer to achieve more expressive character movement and dynamic scene transitions. I also 3D-modeled a classroom environment to efficiently capture specific angles and use them as accurate references for drawing.

I also spent time improving the dialogue system. The typewriter-style text effect now plays smoothly, accompanied by typing sound effects for added polish. In addition, I integrated button-click sound effects to make dialogue choices feel more responsive.

Finally, I implemented background music and several key sound effects to enhance the overall atmosphere of the game. With audio, animation, and dialogue systems coming together, the core foundation of the project is starting to feel more cohesive and interactive.

## **Concept Art:**

<img width="548" height="766" alt="image" src="https://github.com/user-attachments/assets/1ff90fd9-cf37-4240-bfbd-a27d2ee5d3e2" />
<img width="759" height="771" alt="image" src="https://github.com/user-attachments/assets/047306dc-a857-4e15-8d6e-eb7b6958a602" />

## **Concept Cutscenes:**

<img width="1197" height="598" alt="image" src="https://github.com/user-attachments/assets/ac4728cd-73ae-411f-9bce-0944b5615c30" />

# **Milestone 2:**

This week, I made progress on the visuals and the narrative system. On the narrative side, I updated the dialogue manager and expanded our JSON structure by adding new expression nodes, which allowed the character sprites to now swap between multiple expressions. I also had to illustrate each individual sprite (Sad, Happy, Neutral etc.) These expressions trigger automatically based on the node type, to make conversations feel more alive. The storyline itself is getting increasingly complex, so we had to re-scope. The full narrative is still being refined, and I finalized the script for the intro scene.

On the art side, the background illustration and the fully illustrated one framers are still under development, but the core UI elements are now in their final stages. Only minor polish passes remain, and overall the interface is clean.

We also addressed some key playtest feedback. It was mentioned that it wasn’t obvious enough when they made the wrong choice, so Jeremiah is currently implementing the “juice” to clarify that moment. He’s adding a screenshake effect whenever the player selects an incorrect option, and he also updated the ticking SFX to play continuously until the correct choice is made. These changes already make the feedback loop feel much clearer.
 
## **Sprite Art:**

<img width="1048" height="632" alt="image" src="https://github.com/user-attachments/assets/1d5f7c7c-04a8-4c0d-bbe1-5f39aa1ee569" />

# **Milestone 3:**

Hello I am currently writing this devlog at exactly 2:43 AM. This week, I’ve made significant changes to the game. I expanded and refined the JSON dialogue structure yet again. One of the more important updates is the addition of ending nodes to each branch, ensuring every path leads to the correct scene inside the game. I also added additional screen-shake nodes to make the game feel livelier (the MC can actually react to Aiko now!!) and included zoom nodes to trigger cinematic zooms.

I also decided to make the gameplay more annoying for players because I felt evil tonight. So I added custom delay nodes to certain choices to bait impatient players into picking the wrong dialogue option!! For example, if I set "delay": 30, the correct choice takes a full 30 seconds to appear. Yes I want everyone to suffer. And also the wrong choices can be delayed too so don't think you can just play it safe!!!!

I also illustrated and animated a steamy hot hallway scene where you get uncomfortably close to Aiko, and I finished writing the full dialogue sequence for the hallway scenes. Additional expression sprites were added as well. I’ve also modified the DialogueManager so that it can now hide specific objects in the game to make specific scenes more cinematic. You will see what I mean.

Also..... TRIGGER WARNING. Loud noises. The game might not be suitable for those who are easily triggered..... So prepare yourself..................... Jeremiah's devlog said there is gonna be jumpscares????? I have no idea what this guy is talking aboutttt

## **Cutscene:**
<img width="1009" height="568" alt="woa" src="https://github.com/user-attachments/assets/f8a4b6cd-670b-4487-b198-488880e0a967" />

# **Final Milestone:**
I rewrote the narrative, finalized the script, and created the final JSON file for the third scene. I placed expressions and all other nodes on their correct lines and made the game replayable. I definitely wish I had more time to further develop the horror elements and dive deeper into the game’s lore, as well as to bring in voice actors. I also wish I had more time to create additional animations, but given the time constraints, I’m really proud of what we’ve made. Definitely will work on this game in the future. Also CLIFF HANGERRRRRRRRRRRRRRRRRRR

PS: I cut the intro scene because I was not satisfied with it. HEheheheHAW



