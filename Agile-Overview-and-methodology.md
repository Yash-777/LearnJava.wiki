#### Agility and Kanban, Agile & DevOps track

1.Agility need, values, fundamentals
2. Kanban practices & Fitment
3. Kanban Case Study

<img class="b-lazy b-loaded" src="https://kanbanize.com/wp-content/uploads/website-images/kanban-resources/Kanban_board_elements.png" alt="Kanban board elements" width="600px">

>> Consider these scenarios..
Quick time to market: The customer is keen on releasing features that bring high business value frequently rather than waiting for the whole project to get completed? Waterfall does not help me achieve this.
Respond to changes quickly: I am a project manager, the customer brings in changes in requirements and priorities very frequently. How do I handle this?
Requirement volatility: The customer brings in changes in requirements and expect the team to cater to them quickly. How do we do this?Sounds familiar?Solution : Be agile by adopting an Agile approach to software development 

> Agility need, values, fundamentals

•The drivers for Agile adoption as inferred from the case studies is as follows
–Quick time to market
–Respond to changes quickly with quality
–Develop software amidst requirement volatility
•Agile vs. waterfall
–Waterfall model cannot be used to address the market needs for the reasons given below

| Market Needs | Why waterfall model cannot be used |
| :-- | :-- |
| Quick time to market | end-product is visible only late in the SDLC cycle |
| Respond to changes quickly with quality | Cost of rework/changes in the SDLC is very high |
| Develop s/w amidst requirement volatility | Requirements need to be fixed in the begning of the project |

>> Agility values and principles
•Agile is governed by the four values and twelve principles as provided in the [Manifesto for Agile software development](http://agilemanifesto.org/)
•The four values are listed below

| Four values of agility |
| :-- |
| Individual and Interactions over processes and tools |
| Working software over comprehensive documentation |
| Coustomer collaboration over contract negotiation |
| Responding to change over following a plan |

>> Agility adoption

| Scrum | Kanban  | Extreme Programming(XP) | Lean |
| :-- | :-- | :-- | :-- |
| TIme-boxing method with process and ceremonies for agile software development | Method to reduce work in progress and ensure smooth flow of products in a pipeline | Defines a collectio of technical practices for qick development of quality software which can lend itself to change | Defines process for removal of waste in the workflow |
| Used in the development projects | used in the maintenance projects | used along wiht other flavours of Agile | Used in manufacturing environments |

>> Consider these scenarios..
No fixed frequency in flow of work: The work in my maintenance project is continuous, we will not be able to predict the work that would come for a fixed duration. Scrum is not helping me.
Respond to changes immediately: I cannot wait for the sprint duration to release the bug fixing that I did.
No track of some time consuming activities: We do a lot of activities which take time, but are not tracked. We seem to be starting a lot, but not finishingSounds familiar?
Solution : Use Kanban

> Kanban practices

>> When Kanban?
Tasks are dynamic every day –every hour
Difficult to plan in advance as tasks come in an ad-hoc manner 
Issues need to be addressed on the fly
Priorities of the work keep changing
Tasks queue up and need to be cleared as quick as possible
Release frequently(Periodically)
Work needs to be done continuously in periodic intervals (not time boxed)
Avoid complexity in planning and estimations 

>> Kanban
•Kanban in manufacturing inspires Kanban for Software Engineering
•SDLC involves workflows that need to be managed effectively
•Potential work can be organized as queues and feedback expressed as control loops (systematically)
•Guidelines for Kanban implementation
	–Start with what you have now –that is your current process
	–Agree to pursue an evolutionary approach to change and improvement
	–Respect the current roles and responsibilities of the team/ organization
•According to state of scrum 2016 report from scrum alliance
	–Kanban is the second most common approach adopted by organizations
	–organizations which manage infrastructure and operations use Kanban
•Scaled Agile Framework (SAFe) uses Kanban in its layers
•In DevOps implementation, the process may involve Kanban

>> Core practices
Visualize the workflow
Limit work-in-progress (WIP)
Manage flow of work
Make the process and policies explicit
Implement feedback loops
Improve collaboratively

>> Visualize the workflow
•A Kanban board is used for visualizing the workflow. A sample Kanban board and its components are shown below
•Work stage represents the set of activities to be done in a sequence for the work completion
•The work is split into tasks referred to as work items
•Work items move across work stages for its completion

**Diagram**

>> Visualize the workflow
•To visualize the workflow
	–Identify work stages and the work items
	–Work items–max effort of 2 days to keep it short and moving
	–Write work items on cards and stick it in columns, under corresponding work stages, based on system workflow –>From left to right
•Workflow can be depicted physically or with a tool like Jira
•Sample Work stages: Design, Development, Test, Production, Deployment, Done
•Each Stage can be split into: ‘Ready’ and ‘In Progress’
	–Initially these two sub-stages may not be present
	–Later they are introduced to check the waiting time in each stage

>> Limit Work in progress
•Set an upper limit for the work, in each stage –WIP Limit
•Limit denotes the number of work items that can be accommodated in that stage

** Diagram **

•As per the snapshot of a Kanban board given above
	–A WIP limit on backlog, though not usual, can be brought in if there is a plan in place to restrict the number of work items to be taken up for implementation
	–Development stage can have a maximum of 5 tasks under it any given time
	–Testing stage’s limit is also 3 including both ‘In Progress’ and ‘Ready’ under ‘Testing.
	
>> Limit Work in progress
•Deployment stage may not have a WIP limit
	–If deployment is manual and involves multiple environments then a WIP limit may be introduced
•Product Backlog may not have a WIP limit
	–If there is a need for continuous flow of work to the Dev team, backlog may be given a WIP limit
	
>> Manage flow of work
•Queues -Identify the queues in your workflow so you can see where work could get stuck in your process
•Track the amount of work you have in queues and try to minimize it, relative to the total WIP in the system
•Shorter queues lead to shorter wait times and lower overall cycle time
•Lead Time –Difference between point of time at which request arrived and the time at which it was delivered
•Cycle Time –Difference between point of time at which servicing request started and the time at which it was delivered
•Measure, Manage and Optimize Lead Time
•Shorter the lead time, greater the workflow efficiency and predictability

>> Manage flow of work
•Lead Time
	–Time for a task to move from “Backlog” to “Done”
	–This includes the waiting time for the item to be picked up for execution
•Cycle Time
	––Time for a task to move from “Development” to “Done”
	–This considers only the time spent by the task since work on the task commenced

** Diagram **	BacklogDevelopment(5)Testing(3)DeploymentDone [In-Progress(Doing) Ready(Done)]

>> Make the process and policies explicit
•Process and policies are made explicit and are agreed to and adhered by all stakeholders
•Policy
	–Any work item can not remain in the ‘blocked’ state for more than two days
•Process
	–Breach of WIP limit is allowed once in a week initially
	–Process: Record every instance of WIP limit breach, retrospect and revisit WIP limit once in every two weeks
	
>> Implement feedback loops
•Team has to learn from the flow, constraints, at each stage
•Include feedback for the stages of workflow
•Fast feedback loop is integral in Agile adoption

>> Improve collaboratively
•Support Continuous Improvement
•Encourage team to collaborate increasingly and reduce multi tasking
	–Ensures smooth flow and reduces lead time
•Promote experimentation with stiff WIP and evolve execution framework
	–Helps in understanding bottlenecks
	
>> Let’s check our understanding
Consider a project team considering Kanban as their approach. Their project lead suggests the following reasons. Choose the option(s) that suggest the applicability of Kanban for the project.
•The team is unable to get a fixed product backlog even for a short duration, tasks come ad-hoc
•Tasks need to be completed and released at the earliest and not wait for the end of an iteration
•Teams want to track every single task that arrives and ensure the completion
•Teams need a smooth workflow of tasks
•Teams need to complete a given set of tasks and released after a fixed iteration period

> Applicability

>> Applicability
Applicable
•Incoming work is continuous
•Can respond to changes faster than scrum
•Dynamic prioritization
Not applicable
•Tasks are prone to research or task effort cannot be estimated
•Tasks evolve and scope is not defined
•Too much dependency between tasks
•If all the items across work stages need to be collated then only deployed

>> Fitment in projects
•Production support projects
•Ticket based systems
•IT operations
•DevOps
•SAFeframework

> Benefits
>> Benefits of using Kanban
•Enhanced quality of work
•Faster turnaround of work requests
•Identification and elimination of bottlenecks
•Reduced queue time
•Improved teamwork
•Reduction of wasted effort

>> Agility and Kanban
Agility is ensured because Kanban –
•Ensures continuous movement of work between stages
•Reduces idle inventory
•Shortens Lead Time (time from WIP to done)
•Delivers business value faster
•Imbibes culture of Kaizen to achieve greater success rate

>> Conclusion
As Edward Demmingssays “ A bad system will beat a good person every time”. Kanban can be used to improve the system so that the team delivery with a balanced workflow

------

> Kanban metrics
Fundamentally, CFD is a visually stacked area chart that plo Contrary to mistaken belief,
Kanban does have metrics that teams can measure to understand the progress of workflow
and wastages along with team productivity. Knowing the expected WIP and throughput,
one can even calculate the ideal team composition for the successful delivery

Metrics
 * Lead time (LT) = DD – RQD [Elapsed Time]
 * Throughput (TP) = WIP / average LT   [Delivery Rate]
 * Wastage** or idle time = DSD – RQD
 
Terms Definations
```
RQD = Ready Queue Entry Date [Ready for Development]
DSD = Development Start Date [Task/story picked for Development]
DD = Done Date [Task/Story moved to last stage i.e. Done or released]
WIP = Work in progress at a particular time
Days in Ready Queue ( Wastage)
Days taken for ‘Done’ [CT]
Completion Rate [ACT]
```
The term Throughput is used instead of Delivery Rate if the end of
the process under consideration is not the delivery point.

Lead Time = Cycle Time + Days in Ready Queue ( Wastage) 	
Average Lead Time = Average WIP / Average Throughput
Average Throughput = Average WIP / Average Lead Time

Flow efficiency metric
What percentage of lead time does a work item actually take end-to-end on an average? That is, a work item may have spanned five days to get from the backlog to done stage, but the actual effort spent might be a lot less, the difference being waste. By comparing lead time against the touch time (aka assigned time), we get ‘waste indicator’ which is another useful metric.

Flow Efficiency = Touch Time / Lead Time [touch time (aka assigned time)]

The goal of Kanban team is to keep this efficiency ratio high. This implies that the team should focus on finishing old work before starting new and reducing the time a work item stays in backlog. To keep the ratio near to one, eliminate non-valueadded tasks, processes, and wait time between stages that are increasing lead time. Optimizing the backlog management and balancing team size based on demand (seasonal spike, off-peak hours, regular periods) can also be useful here.

>> Swim lanes

Swim lanes help to organize work items in horizontal lanes on the board e.g. expedite lane to segregate blocker (P0) tickets, based on service
level agreement (SLA) or severity or grouping based on work that is business as usual (BAU), on hold, removed, etc. A work item placed in an
expedited lane will demand higher attention over work items placed on other lanes in the same stage. So, the team can agree on the WIP
limit in this lane and suspend other work to fast-track priority work as an explicit policy

>>> It can be difficult to set the optimum WIP at the start. So, when the flow is stuck or Kanban is not producing the intended throughput, the first thing that comes under pressure is the WIP limit. Often, teams increase the WIP and pull a new work item.

>> Work value is realized when ‘live’ in the production, not a ‘done’ state on Kanban board. To ensure that done items move to live (business value)

>> Ad hoc tasks pull over ‘in progress’ work
Kanban is often adopted in situations where the inflow is dynamic; hence, ad hoc changes should not come as a surprise. The approach we recommend is to plan the capacity for such ad hoc work by provisioning separate lanes.

>> Processing bugs that come up during testing stage
Bugs should be managed similar to any other work item i.e. should be added in backlog and then prioritized based on the severity, impact on workflow, and completion of the work item. They can then be processed according to Kanban WIP limits. High severity bugs can be put across on fast track lane for priority processing.


•PS&M Teams have dynamic workflow and constantly changing priorities
•Kanban is lean agile  approach to visualize workflow and remove any lags between workflow stages.
•Started execution of Kanban usingphysical(Kanban) wall and later on moved to Leankit Kanbantool.
•Measuring leadtime and plotting CumulativeFlowdiagram(CFD)to Analyze the Workflow bottlenecks for smooth flow of work items is inprogress
NSM PS&M Kanban Board
NSM PS&M Cumulative Flow Diagram (CFD)



```
Kanban (referred in software engineering space) originated from ‘kanban’, a workflow mechanism adapted in Lean manufacturing and
the Toyota Production System. It is a signal (visual card) from a downstream entity (person/team/system) to an upstream entity.
It tells the upstream entity two things:

The downstream entity has completed something by consuming an input provided by upstream entity
Therefore, the upstream entity should produce a replacement input for the downstream entity for the production to continue

To make this possible, the following principles are followed.
 * The work is split into multiple stages
 * Minimize idle inventory for lack of warehouse space
 * On demand production (as mentioned above)

These principles were found to be useful in software engineering where the tasks can be akin to the assembly line in a manufacturing domain,
smoothly flowing from one workstage to another towards completion.  These principles were therefore adopted by the software engineering industry.

The focus of kanban daily standup is on the flow and checking on the WIP limits set for queues and swim lanes. it is more than the standard 3 questions 
daily scrum format. Since the work is not bound by iterations, the estimation of work items and the tasks happen just in time which reduces the 
estimation and planning overhead. Focused synergy on flow, stock movement, and the WIP limits leads to problem-solving and fosters collaborations.

```

---

```
ScrumBan model to gain the best of both Scrum and Kanban integrated with DevOps principles of continuous delivery, seamless coordination b/w business, development and operations shall make tangible outcomes surface.

Scrumban highlights the weaknesses and opportunities of the process. This way the team can eliminate anything which is not a value add for the customer
Kanban drastically benefits waste elimination by reducing waiting time – idle tasks and ... How to Read the Cumulative Flow Diagram

Scrumban uses planning on demand principle to fill the backlog and tasks
https://agileaxiomframework.com/scrumban.html


Eliminate waste; Build quality in the process; Fast delivery ... focus on velocity, KPIs etc. it helps reduce waste and hence it is an important factor in Lean. ... How does CFD [Cumulative flow diagram] help in identifying bottlenecks?


The Agile Release Train (ART) is a continuous delivery of features that add value to the Customer.

Agile Release Train - Scaled Agile Framework

https://www.scaledagileframework.com/

Agile Teams: Business | Dev | Opps | Support





https://www.planview.com/resources/guide/kanban-project-management-virtual-teams/kanban-board-examples/

http://agilemanifesto.org/

```