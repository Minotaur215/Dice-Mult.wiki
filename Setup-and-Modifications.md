## Quick Setup Guide
Step 1: Download the file on the main 'Code' screen.

Step 2: Find the plugins file location by opening the project folder and going to >js\plugins

Step 3: Place the file in there, and then open up the plugin manager menu

Step 4: In the dropdown menu, "Dice_Mult" should be listed.

<img width="823" height="485" alt="Screenshot 2026-02-16 184259" src="https://github.com/user-attachments/assets/891ef8d1-d937-49b0-9222-582a35400c61" />

Step 5: Exit the plugin manager and save the project.

## Modifications:
Originally, this plugin was meant for random attack multipliers on Rogue skills: [attackStat * (0.5 + (roll - 1) * 0.3)].
***

Since damage is calculated before I could run a common event, I made a plugin for it. This formula gives a multiplier for each number rolled: i.e. (1, 50%); (2, 80%); (5, 170%)
and generates the new attack stat for the damage.

<img width="753" height="199" alt="Screenshot 2026-02-18 225445" src="https://github.com/user-attachments/assets/6fe983c8-04d8-43c7-8fe1-2a3974feb86c" />


The multiplier can be changed using the "const mult" line in each respective section.


[(A + (roll - 1) * B)] with A being the lowest multiplier possible, and B being the incremental increase of multiplier for each tier.