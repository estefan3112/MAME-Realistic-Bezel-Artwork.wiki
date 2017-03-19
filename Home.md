# Instructions for creating your first DIY MAME Artwork:

1. **Create an artwork directory** of the rom you want to create Artwork for (same name as rom). 

2. With the text editor of your choice, **create a file called default.lay** and place it into this directory.

3. This is the **default structure of the default.lay** file:



> (....)

First step is to create the Bezel element (starting from <element name="...."> until </element>, call it bezel and assign the right file name. Put a bezel with that file name (here juno_first_bezel.png) into that directory.

3. Second step is to create a View. The view name is your own choice will appear within MAME. Here the view is called Clear Screen. Within this View, two things have to be defined correctly:
The bezel element -> has to follow the name definition of above, in this case just bezel. In this case, I am heading for a 16:9 widescreen bezel from John Merrit, which I upscaled with GIMP from 1080p to 4000 x 2250. Since they shall fill the full screen, the bezel starts at coordinates 0/0 (i.e. the x/y bezel bounds).
The screen -> this is where the game plays and is surrounded by the bezel. First screen is always indexed with 0. The x/y coordinates of the screen bounds define the upper left side where the screen starts. The width and the height are the size of the screen surrounded by the bezel. Use GIMP or a similar tool in order to easily find out these coordinates. Take the calculator to always head for a 4:3 (horizontal game) or 3:4 (vertical game) aspect ratio.
4. Believe it or not -> that's it. Put this folder into the artwork directory of MAME and start the game. You don't have to zip it, so you can head on further with finetuning your default.lay file. 

This is basically all you need to know, with some practice, these Artworks arrive easily and effectively. In another more complex example, I will show the real power of this artwork system by combining multiple artwork parts to one file, with several display options. Stay tuned!