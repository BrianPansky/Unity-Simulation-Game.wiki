previously called "planMapper"

the main idea:
* Planning starts with end [goal] and works backwards.
* Finds actions that accomplish that goal directly.
* Then check the prereqs of those actions.  Treat any unmet prereqs as new goals, fill them in the same way, recursively.  (similar for quantities)
* End up with all possible plans to accomplish the goal.

inputs:
* actionItem goal
* List<action> knownActions
* Dictionary<string, List<stateItem>> state

output:
* List<List<action>> planList

what this function does:
* initializes variables
* calls the following functions to do the bulk of the work:
* * [actionFindingPhase](https://github.com/BrianPansky/Unity-Simulation-Game/wiki/actionFindingPhase)
* * [thePrereqPhase](https://github.com/BrianPansky/Unity-Simulation-Game/wiki/thePrereqPhase)
* * quantitiesPhase
* * mergingPhase
* checks after each phase if it was successful or not before moving on (except the merging phase, which cannot fail)

possibly unexpected behavior:
* the plans generated may contain actions that have not be inputted via "knownActions".  this is because certain actions are generated on-the-fly in the actionFindingPhase, using "generateActionOnTheFly"
* currently not all possible plans are generated, because the actionFindingPhase only returns one action, rather than all possible actions to achieve a goal
