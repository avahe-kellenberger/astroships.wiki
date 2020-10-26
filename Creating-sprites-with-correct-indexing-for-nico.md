## Creating sprites with correct indexing
We discovered that if we wanted to use multiple spritesheets within nico, we needed to generate a 'master palette' that contained every color from every spritesheet. To do this I created an image that contained every sprite within GIMP.
![Screen Shot 2020-10-25 at 11 21 27 PM](https://user-images.githubusercontent.com/1944433/97130756-a9c75900-1718-11eb-964f-88032c8999f8.png)

Once the image was setup, i could see that it had created a new palette on the right-hand palette toolbar that indeed contained every color. GIMP is weird, so to export a GPL file of the desired spritesheet, you have to first duplicate the palette and choose a new name for the palette. By doing this, it should trigger GIMP to create the gpl file, on OSX the path was **Application Support/GIMP/palettes**, note that I set this path manually in the GIMP settings, and if I did not set the path, it _wouldn't_ create a directory by default with the saved sprite.

Now that we had our master palette (about 65 colors including BLACK&WHITE), it was necessary to open up the two images we were testing in Aseprite. First I opened the 'explosion spritesheet' image. I could see this set the palette in Aseprite to just those of the explosion image. To fix this, I selected `Load Palette` from the button next to 'Presets' on the top toolbar (above the palette window). 
![Screen Shot 2020-10-25 at 11 26 14 PM](https://user-images.githubusercontent.com/1944433/97131178-da5bc280-1719-11eb-9313-d8038a15b318.png)


I then selected the GPL file that was generated in GIMP - this made a new button appear called **Remap**. By loading the new palette, we could see the colors were now wrong because the sprites indexing was offset, Remap fixes this and updates the sprite image to reference our master palette. We can now export the corrected image that we can use in nico.

## Sprites that we have fixed the indexing of:
 - explosion
 - ship