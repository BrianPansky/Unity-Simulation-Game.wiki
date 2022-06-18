

_____________________________________________________________
to fix:
currently doesn't find ALL plans, because it stops searching for possible actions to fill a goal after it finds ONE that works
_____________________________________________________________




_____________________________________________________________
-----------------------------
Black-boxed behavior:
-----------------------------
returns "all" actions that would accomplish a goal if they were performed [doesn't check or fill prereqs of this action]


-----------------------------
full input requirements:
-----------------------------
public action actionFindingPhase(actionItem goal, List<action> knownActions, Dictionary<string, List<stateItem>> state)
_____________________________________________________________








_____________________________________________________________
-----------------------------
internal workings:
-----------------------------
	either generates action on-the-fly (if the goal is of the right type) [using "generateActionOnTheFly"]
	or finds action in list of "knownActions"


------------------------------------
:
------------------------------------


------------------------------------
:finding action in list of "knownActions"
------------------------------------
cycles through all known actions, and sees if any of their effects are correct to accomplish the goal [not considering quantities]



_____________________________________________________________






