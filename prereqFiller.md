
_____________________________________________________________
-----------------------------
Black-boxed behavior:
-----------------------------
//this function takes an action with at least some unfilled prereqs
//and returns the set of all plans that fill the unfilled prereqs
//each ending with that action we wanted to do in the first place 


-----------------------------
full input requirements:
-----------------------------
List<List<action>> prereqFiller(action thisAction, List<action> knownActions, Dictionary<string, List<stateItem>> state)
_____________________________________________________________





uses "[problemSolver](https://github.com/BrianPansky/Unity-Simulation-Game/wiki/problemSolver)" to generate plans to fill each prereq

uses "combinitorialMergingOfPrereqFillers" to combine plans for each prereq into full plans that will fill ALL prereqs

returns the resulting full plans
