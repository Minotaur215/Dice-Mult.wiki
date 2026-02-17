## Quick Setup Guide
Step 1: Download the file on the main 'Code' screen.

Step 2: Find the plugins file location by opening the project folder and going to >js\plugins

Step 3: Place the file in there, and then open up the plugin manager menu

Step 4: In the dropdown menu, "Dice_Mult" should be listed.

<img width="823" height="485" alt="Screenshot 2026-02-16 184259" src="https://github.com/user-attachments/assets/891ef8d1-d937-49b0-9222-582a35400c61" />

Step 5: Exit the plugin manager and save the project.

## Modifications:
Originally, this plugin was meant for random attack multipliers on Rogue skills: [4 * attackStat * (0.5 + (roll - 1) * 0.3)].
***

Because the variables I wanted to use weren't whole numbers, I made a plugin for it. This formula gives a multiplier for each number rolled: i.e. (1, 50%); (2, 80%); (5, 170%)
and generates the new attack stat for the damage.

<img width="766" height="178" alt="image" src="https://github.com/user-attachments/assets/a9dadfbb-d528-4ec2-894d-c7dc4f1e3eb2" />


The results can be changed by editing the "**const damage**" line. 


[(A + (roll - 1) * B)] with A being the lowest multiplier, and B being the additive increase of multiplier for each tier.


***

If you wanted to make a dice roll for an item, like a strange potion healing a random amount, you could do something like this:

const healing = multiplier * 150 * (0.5 + (roll - 1) * 0.3);
            $gameVariables.setValue(5, healing);
* healing replaces damage. This ranges from +75 to +300.