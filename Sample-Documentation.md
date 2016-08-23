###Introduction  

The tests listed below were built on the old Cave Writing system, which can be accessed as a .zip download from Writing3D/docs/source/getting_started.rst and are located within the CaveWriting/samples directory. Testing them on the new Writing3D system allows us to find bugs and differences in functionality between the old and new system, and gives us some starting points for new features that need to be added to Writing3D. Tests can be created using Cave Writing’s CWEditor.jar and then run with Writing3D’s cwapp.py using the following script in the terminal, within the Writing3D directory: 

python3 samples/cwapp.py desktop <full path name to test file>

####testPointLight.xml

A block of text appears in the middle of the screen with a red lamp object shining on it. A timeline that begins immediately when the project is opened changes the color of the lamp from red to dark blue. Not functional in the old CaveWriting system, but currently functional in the new system.

####testObjectColChange.xml

A block of text appears in the middle of the screen. A timeline that begins immediately when the project is opened changes the color of the text from red to dark blue. Currently functional in the new system.

####sample_light.xml

A block of text appears in the middle of the screen. Three “Spot” Light objects, colored blue, red, and grey, flash back and forth across the text to create a light beam effect. Currently non-functional in the new system. (Spot light)

####sample_fountain.xml

This tests the functionality of a particle system with a simple erupting fountain of rainbow letters from the middle of the screen. Currently non-functional in the new system. (Particle System)

####testRandom.xml

There are two text objects, one in the center and one on the left wall. One out of these objects is chosen randomly and then moved. Currently functional in the new system.

####sample.xml

This tests movement attached to links. Command links in the center of the screen like “Fly Front” and “Fly Right” send a text object from wall to wall in turn when clicked. Currently functional in the new system.

####testTimelineRestart.xml

A block of text starts on the left wall. A timeline continuously moves the text up and down the wall until the project is closed, restarting every two seconds to continue the loop. Currently functional on the new system. 

####sample_random.xml

This tests the “random” and “groups” features. Three text objects, “left,” “right,” and “center” start in parallel. One of the three is chosen at random and moved either forwards or backwards. Currently non-functional in the new system.

####sample_model.xml

A cube-shaped model appears on the screen. Command links in the center of the screen like “Fly Front” and “Fly Right” send the model from wall to wall when clicked. Currently functional in the new system. (except rotation)

####sample_image.xml

An image appears on the left wall. Command links in the center of the screen like “Fly Front” and “Fly Right” send the picture from wall to wall when clicked. Currently functional in the new system. (except rotation)

####testVisibility.xml

Simply tests to see if a link is still functional if it’s visibility is set to False. In this set up, the link should not be functional and should be de-activated until it becomes visible again. Currently functional in the new system.

####sample_move.xml

Has several linked prompts, to rotate text objects, move text objects linearly, rotate the virtual reality space, and reset the options to their original positions. Currently not functional in the new system. (Rotation)

####sound_positional_betterTest.xml

A complicated test that includes randomness and sound. Five numbers appear distributed across the space, some starting closer to the user than others. Selecting each yields a different note. An option to “Send Farther” moves the numbers further from each other in the space. An option to “Fly” moves the numbers around the virtual reality space. In both cases, loudness of a note is then affected by the distance of the corresponding number from the user. An option to “Play Melody” causes the numbers to be selected in a preset order. An option to “Play Random” chooses numbers randomly in turn and plays their notes. Currently not functional in the new system. (Sound system)

####sound_positional.xml

A complicated test that includes randomness and sound. Five numbers appear in the middle of the screen. Selecting each yields a different note. An option to “Play Melody” causes the numbers to be selected in a preset order. An option to “Play Random” chooses numbers randomly in turn and plays their notes. An option to “Fly” moves the numbers around the virtual reality space. Loudness of a note is then affected by the distance of the corresponding number from the user. Currently not functional in the new system. (Sound system)

####sound.xml

This is a simple test for sound functionality. When a link in the middle of the screen is clicked, a basic ring sound is played. Currently not functional in the new system. (Sound system)

####testLight.xml

A block of text appears in the middle of the screen. A red “Spot” Light object shines on the middle of the text. Currently not functional in the new system. (Spot Light)
