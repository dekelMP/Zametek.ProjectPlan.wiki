### Auto assign resources
ProjectPlan can assign resources automatically based on the minimum float criticality algorithm. 
In this way the resources are first assigned on the critical path and then by the lowest float and so on.

The aim is just to let you experiment with different numbers of resources in a (mathematically) maximally efficient way, without having to calculate 10 or 12 individual projects by hand.
Once you settle on a reasonable number of Developers, you can then refine the plan manually by picking specific Developers for specific tasks.

The steps to accomplish this are:
1. Set each resource in Resource Settings to be an "Explicit Target" (that means that ProjectPlan will only allocate work to it if you explicitly request that specific resource, or combination of resources). 
However, leave all the Developers as non-explicit targets (this means that ProjectPlan will allocate work to them if an activity does not have an explicit target resource/resources, and if the resource is also available).
This should look like this:
 
![Initial setting](https://files.gitter.im/Zametek-ProjectPlan/Lobby/vDcP/initial_settings.png)

2. Then for each activity that requires a Developer, do not specify a target resource, but leave the field empty. All other resources (e.g. UX, testers, etc.) should be explicitly allocated though 
This should look like this:
![Initial setup](https://files.gitter.im/Zametek-ProjectPlan/Lobby/G1Ah/initial_setup.png)

So whenever ProjectPlan sees an activity without an explicit resource, it will look for any non-explicit resources (in this case Developers) and choose the next available one from that list.
This should give you staffing like:
![Initial staffing chart](https://files.gitter.im/Zametek-ProjectPlan/Lobby/YMDS/initial_staffing_chart.png)

And an arrow graph something like this:
![Initial arrow graph](https://files.gitter.im/Zametek-ProjectPlan/Lobby/PlSi/initial_arrow_graph.png)
Notice how the staffing chart max-es out at 5 Developers, even though 7 were available - it just didn't need them.

3. Now open the Resource Settings again and begin to mark Developers as Explicit Targets.
Like this:
![Restricted_resources_settings](https://files.gitter.im/Zametek-ProjectPlan/Lobby/oV25/restricted_resources_settings.png)

What this does is tell ProjectPlan to only use those marked Developers (Devs 3-7 in this case) when they are explicitly requested! But, of course, they are never explicitly requested, so they will never be used. So it will only ever use Devs 1 and 2.
As such, ProjectPlan will limit the compilation and rearrange the project plan to accomodate for the lack of available Developers by adding new Reseource Dependencies to the project plan. 
This should look like this:
![restricted_resources_setup](https://files.gitter.im/Zametek-ProjectPlan/Lobby/MARg/restricted_resources_setup.png)
Notice how the resource dependencies have changed, and the risks/cost/duration have gone up.

4. This will give you a new arrow graph (be sure to manually regenerate it of course), with more critical paths and narrower paths.  
This should look like this:
![Restricted_resources_arrow_graph](https://files.gitter.im/Zametek-ProjectPlan/Lobby/9QJM/restricted_resources_arrow_graph.png)

And, of course, the staffing chart changes to reflect the resources and duration
This should look like this:
![Restricted_resources_staffing_chart](https://files.gitter.im/Zametek-ProjectPlan/Lobby/4B2U/restricted_resources_staffing_chart.png)

5. Finally, have a play around with the number of Developers - for example, if the maximum you can use it 5, then try 4, 3, 2 or even 1 for a good laugh :smile:

- Naturally, the way resources are allocated to the plan is not perfect.
It doesn't replace the quality of a project produced by someone who has mastered project design from the PDMC.
But I find it is "Good Enough" to give quick and reasonably good representations of what restricted resource project plans can look like.
