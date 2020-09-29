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