Official Yarn documentation can be found [here](https://yarnspinner.dev/docs/).

For our purposes, simply drop the DialogueUI prefab into the Canvas of the scene you're working in.

When you'd like to start a dialogue, simply run
```
dialogueRunner.Add(yarnDialogue);
dialogueRunner.StartDialogue(startNode);
```
Where 
* `dialogueRunner` is the instance of `DialogueRunner` in the DialogueUI
* `yarnDialogue` is the `YarnProgram` you wish to run
* `startNode` is a `string` that is the title of the starting node within the Yarn file.


There are three varaibles currently: `$money`, `$communityReached`, and `$communityApproval`, that can be used by Yarn. These can be referenced and set by Yarn. Refer to the Yarn docs [here](https://yarnspinner.dev/docs/writing/expressions-and-variables/) for how to use expressions and variables in Yarn.