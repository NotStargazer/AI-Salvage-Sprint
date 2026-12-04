# Week 1 evidence

Keep this short. Bullet points, a small table and one diagram or code trace are enough. This is your checkpoint record, not an extra report. Replace the prompts as you work.

Name: Sam Gustafsson

Exact Unity version: 6000.3.26f1

Checkpoint commit / a7d9f91 - chore: update base to latest / https://github.com/Elysian-Citizen/Salvage-Sprint
Current stage and anything unfinished: Stage 0, everything atm

## Initial prediction

Three observations the rival needs, including one it might not have:
> Where Pickup Are, Where the drop point is, If it can navigate to a position.

Seeing a pickup across a gap proves / does not prove reachability because:
> Light of sight does not mean any given pickup is reachable. The Navigator combined with the NavMesh needs to determine if something is reachable first.

One question about NPC behaviour:
> Does the NPC correctly remember which salvage it passed by while navigating back home?

## One complete trace

Use one actual situation. Include the observation data, derived facts, selected task and reason, movement request/result, and how feedback affects a later decision. Identify the responsible code locations. A tiny state diagram can accompany this trace.

Situation: Pickup Retrieval

- The `RivalBrain` default task is explore
- `PickupSensor` captures relevant pickup information as observation
- `Observation` is processed in `DecisionPolicy` to generate `AgentFacts`
- `AgentFacts` are then inferred to generate a `Decision`
- The `Decision` is passed onto the navigator and sets the target destination
- `Navigator` pathfinds towards the target destination
- Upon pickup, the agent makes a new `Decision` based on its `isCarrying` status
- The agent returns back to depo, and drops off cargo
- The agent continues exploring

## Scenario record

| Scenario | Predicted result | Observed result and short evidence / remaining issue |
|---|---|---|
| Normal loop and restart | traverses through all survey points | goes to pick up pickables |
| Carrying cargo | return to depot | return to depot |
| Hidden / remembered pickup | attempts to reach remembered pickup | picks up visible, sees hidded pickable on its way back but does not remember it, drops carried cargo at depot, goes back to explore until it sees hidden pickable and goes to pickup |
| Target taken | retargets nearest available pickup | retargets nearest pickup, and explores if no pickup is available nearby |
| Unreachable target | ignores target and tries to find something else | ignores the pickup for 6 seconds, explores instead |
| No usable pickup | explores the map | traverses through all survey points and concludes that no pickups exist |

Supplied test result, with any added tests identified: 22/22 tests passed
Live walkthrough checked by / recording link if used: https://drive.google.com/file/d/1yIulyXr7kUBprGewXrGap8RbN09H9rP3/view?usp=sharing

## One correction and one independent check

The original weakness and why it happened:
What I changed and why it addresses the cause:
My counterexample or experiment: prediction, observed result, and one limitation:

## Collaboration and help

People I discussed or playtested with: 
> Jintian "Midas" Meng, we wrote the evidence file collabratively.
Code, sources or substantive tools/AI assistance I used, and how I verified them: 
> No AI used
If unfinished: what works, exact reproduction steps, and the help I need: 
> Unsure?