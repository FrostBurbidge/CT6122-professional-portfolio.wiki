This post marks the start of my work on this project.

The purpose of this project is to make a player stats system that can handle a minimum of four stats: Health, Damage, Attack Speed and Armor.

As a summary of the work for this first session, I have created the basic framework for the system. Primarily, this means making the core classes for the project, all using ScriptableObjects for ease of use in editor:

- PlayerStats : The container for all the current stats the player has. Currently has the functionality to find and get a stat's value given its name, but nothing more.

- StatData : The current data for a player's stat. Can calculate it's current value using its BaseValue and its StatModifiers.

- StatModifier : A modifier for a stat, at the moment a value and type (Add, Subtract, Multiply, Divide) are the only functional fields.

Throughout the project, I will be attempting to have as much as possible be changed through the editor, with appropriate tooltips, which I have been trying to do throughout with this initial framework. However, due to this, I have currently encountered an issue where the editor assets are getting altered during runtime instead of affecting instances of them. I will attempt to fix this within the week, but I can't say how easy it will be at this time.