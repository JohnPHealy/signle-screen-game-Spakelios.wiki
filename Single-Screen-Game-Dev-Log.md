## Kellie Meagher (c20454772) - Game Tools 1 - 2D Level

Movement: 
I had a bit of trouble with getting the movement working, starting with adding the player and ground sprite, before adding the code and 2d colliders and the ground check. Following the video was also quite a challenge due to the screen being cut off at the inspector. Once it did work there were still many occasions (mostly after adding something new) that the player would stop working, or the colliders would be slightly off. Each time I would check the layers, tags, ground check and the inspector. I then added the flip player when going left and right code, as well as a new sprite, which I would eventually discard in favor of my own custom made one. 

![movement](https://media.discordapp.net/attachments/822154729189670972/822154813193846804/Screenshot_2021-03-18_161143.png)
![background initial draft](https://media.discordapp.net/attachments/822154729189670972/822154822831570974/Untitled-3.png)
![Cacti sprite](https://media.discordapp.net/attachments/822154729189670972/822154978436317204/Cacti.png)

Theme and Aesthetics: 
I started to then think about how I wanted it to look and what the setting would be. I am not exactly a proficient artist, but I did make and attempt at a simple background. It was a desert fill of cacti and sand, I darkened it and some tiles to appear more aged and stained by the sand, with orange/brown tinted directional light. To make the background with a series of quads and layered behind the scenes using 3d mode so I could parallax and have better control over the lighting on it. Tiles were mapped using the tile palette/tile map and composite colliders. I also made and added some custom music!

Cinemachine:
I had relatively little trouble with cinemachine, overall, my level revolves around a follow camera, a group target camera and five stationary cameras that zoom in/ out on a single section, alongside a boundary around it to prevent the player wandering out of bounds. 

examples:
![Wide angle](https://media.discordapp.net/attachments/822154729189670972/822154822038847528/Screenshot_2021-03-18_163827.png)
![close up](https://media.discordapp.net/attachments/822154729189670972/822154820449206342/Screenshot_2021-03-18_163908.png)
  

Lifts and Level design:
The general level design was something I did not really begin planning for till I have the visual style I want to use figured out. A focus on making the game playable was a priority, I struggled with this quite a lot and had many bizarre bugs arise, such as things randomly disappearing.  I ultimately decided on using a cliff side with an overhead cave, as if part of the cliff had collapsed below so the sky and sand could remain visible and work from there. Incorporating elevators marked with orange/white/red particle effects to simulate a patch of sand rising upwards on the wind. I also added simple water effects to give the larger jumps a bit more stakes, or at least inconvenience the player if they are careless when platforming rather than be very punishing and have them respawn to the start when they land there.

![initial draft particle](https://media.discordapp.net/attachments/822154729189670972/822154816578781194/Screenshot_2021-03-18_160217.png)
![water](https://media.discordapp.net/attachments/822154729189670972/822154818159509524/Screenshot_2021-03-18_164838.png)

Playtesting: 
Admittedly when play testing came around, my level was not fit for purpose and my level design was bare bones. It was also incredibly buggy. However, I found it to be incredibly useful, as my play testers pointed out severe issues with the speed and movement of the character, as well as flaws with its overall design being unclear and hard to navigate. Which I believe I have since rectified. Though I learned that floaty and somewhat difficult to control characters can also be fun to use.

Overall, I'm rather happy with the final product. Despite the sheer amount of bugs and issues I encountered. 


References:

https://www.deviantart.com/exonto/art/DungeonDoor-751701032
https://www.kenney.nl/assets/map-pack
https://www.kenney.nl/assets/platformer-pack-redux
https://www.kenney.nl/assets/fish-pack
