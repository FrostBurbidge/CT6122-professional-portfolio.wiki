The first change I made this week was to fix the issue with changing editor assets instead of instances. The fix was simple - just create a new instance of each on initialisation, allowing for the editor versions of the stat objects to have their data preserved into runtime without altering them.

At the same time, I also began work on functionality for durations, but did not finish it at that time. This was due to needing to work out the best way to handle them - scriptable objects cannot run coroutines, the usual option for these situations. Later, I determined the best option would be for the player script to handle these durations instead. The system was finished later this week using that method.

As well as this, to further demonstrate functionality, I added in a system to shoot bullets, and made the attacking allow for holding down the attack button rather than needing separate clicks. Currently, these bullets do not interact with level objects, but they do store data such as damage, speed and owner. I have also noted that multiple stats in bullets could be added to the player stats system, but at this time they have not been added with the goal of managing scope.

I have also added prefabs for stat pickups, objects that can be walked into to give the player a bonus to the chosen stat. They can be repeatable or one time uses, and can be used with any modifier and stat.

My goals for next week are firstly to add in a health system, to give functionality to damage and armour, and then to improve the UI to allow for easier comprehension. These UI changes will likely include: A stat overlay displaying data, Text added to level objects to make their functions clearer, and damage numbers that appear in the scene.

I plan to complete this first stage of the prototype within the week so I can send my work off to Tempo as soon as possible, and then can begin acting on their feedback.