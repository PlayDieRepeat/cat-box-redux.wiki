## Catalyst Idea
> What if we took the existing CatBox framework and spun it out into a top down stealth action game heavily inspired by immersive sim games like Prey, MGSV, and the _Shock series?

### Why's this a cool idea?
The immersive sim genre has mostly been constrained to FPS games or a variant of 2D roguelike platformers.  This could be a cool way to shake up that style of game, maintaining the things that are cool about it, but in a new format that meet the constraints of our team.



## Player Tool Chest
The cat already has two primary abilities: 
- Hiding in a box
- Disrupting AI pathing

What if we could add more cool things *without* directly adding guns?  Are there cool abilities that make sense for a cat with a high tech backpack? What about split tech tree ala prey: Tech, Psychic, Physical.  Could they interact with enemies in a systematic way to make an interactive sandbox using high level status effects? 

Here's a quick brain storm of ability ideas in this:
- Physical - Dash: a quick movement ability that when coliding with an enemy **stuns** them
- Tech - Dispruptor Swarm: A swarm of micro drones that when in the proximity of the enemy does damage and **distracts** them
- Psych - Inhabit: control an **organic** enemy, and leave and **disorient** them at the end of the ability
- Tech - Repath: Modify the the ai path spline of a **cybernetic** enemy

## Sandbox 
Could we create an interesting sandbox using a collection of statis effects and qualifiers that allow us to create simple deterministic outcomes that when stacked cause interesting game states? Right now we already have a few states:
- Patrolling
- Searching

What if we could add more states?
- Blinded
- Disoriented
- Stunned
- Sleeping
- Raging

 Maybe these states could be sub categories of other super states:
- Neutral: patrolling, searching
- Agressive: Raging
- Impaired: Blinded, Disoriented, Stunned, Sleeping

Different states could have different implications for how other AI react to them. For example if a disoriented AI and a and a neutral state AI interact the neutral AI clears the disoriented state.  If a Raging a AI and a neutral or impaired interact, they spread the rage to them. 

Enemy type also has potential for sandbox values.  Right now we have a cyber enemy type in the guardD0g AI, but what if we had organic enemies (people? other animals? aliens?) and also some sort of spector enemies (ghosts, monsters, etc)? This leaves room for different states and ability interactions based on the enemy types.  Maybe spectors cant be blinded or sleeping, but can still be stunned, or disoriented.

## Presentation
CatBox is alreay using a top down viewpoint, and being the ease of animation and the benefits of look ahead for stealth deesign, I think this makes sense to keep using.  Tunic has proved a really great example of using the limitations of this camera angle to create secrets that I think could cribbed a bit for stealth as well.

## World Design & Mission Structure
Seems like theres 3 interesting approaches here: 
- An open but segemented world that's highly interconnected and has a hub like that of Prey, Dark Soulds, Tunic.
- True open world ala Breath of the Wild and MGSV
- A hub area where you launch into missions / levels like in Dishonored.

How would missions be structured and presented?  
- MGSV has a big open world, but you have two primary modes of experiencing it: open exploration or drop in - do mission - extract.  
- Dishonored makes this one contiguous experience: drop into the world, explore if interested or mainline the mission, typically mission is impacted by the things you find while exploring.
- Dark Souls, Prey, and Breath of the Wild provide a slightly obscured linear progression. There are shortcuts based on skill, or areas that are worth revisiting in the linear progression.

Mission structure likes fall into a couple of categories:
- Eliminate a target
- Get a thing and extract
- Escort a thing in or out
- Beat the clock: do a specific task (such as above) before the timer runs out
- Horde wave / survival, ie survive in a space till time runs out

Heat Signature and MGSV both do a good job of giving you details on a mission in advance, like difficulty, objective, reward and letting you choose what to do.

## Progression
`TODO`