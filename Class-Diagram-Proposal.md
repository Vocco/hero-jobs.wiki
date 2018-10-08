You can find the class diagram proposal here:

[Class Diagram Proposal](https://github.com/Vocco/hero-jobs/blob/master/hero-jobs-class-1.pdf)

## Additional notes

### Hero

The hero has three primary skills: **might**, **agility**, and **magic**. These are used against a monster based on if it itself is magical (forces use of magic), or not (uses might or agility based on monster size). Also has hitpoints.

Apart from the base skills, a hero has weaknesses and strengths. If a hero's strength is found in a monster's weaknesses list, the hero gets a bonus, and if a hero's weakness is found in a monster's strengths list, a penalty.

These relationships will be one of the factors in the computation to recommend a hero certain jobs.

If a hero has enough gold, they can use these to train and increase their abilities.

### MonsterType

A monster has strenghts and weaknesses used in conjunction with the hero's strength and weakness. The monster can be magical or not (a magical monster needs to be handled using the 'magic' skill of a hero), and has a size, and damage. Size is used as a modifier of damage, both for magical, and non-magical creatures. The modified damage, hitpoints, and the probability of a hero's survival are also used as a factor in the recommendation system.

### OpenJob

Is a job that has been open in the system. It contains a location, a name for the job, and a list of MonsterTypes that need to be disposed of. One MonsterType can appear multiple times in the list. A job requires an exact number of heroes, once this number has been reached, the job gets resolved. It also offers an award. This is split evenly among the heroes, and the size of the final award is again a factor in the recommendation system.

### CompletedJob

Once a job has been resolved, it is assigned a CompletedJob note. This contains the performance evaluation, a list of heroes who have died when completing the job (if any), and whether or not the job was even completed successfully.

### Notes

Note that this is a preliminary, **incomplete**, proposal, nothing is set in stone and comments/modifications are welcome.