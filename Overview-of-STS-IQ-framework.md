
The STS-IQ framework adopts and refines our previous works [1,2,3] with concepts and constructs for modeling and analyzing IQ requirements. A partial goal model of the flash crash scenario represented in STS0-IQ modeling language  is shown in Figure 1, to clarify their main modeling concepts.


![Figure 1](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/extendedTropos.png)

Figure 1 




**An actor** covers two concepts a **role** and an **agent**, where a role (Stock Market) is an abstract characterization of the behavior of an actor, and an agent (CME) is an actor within a concrete manifestations. Moreover, an agent can _plays_ a role or more (_CME play a Stock Market_). An actor can have a set of **goals**, it intends to achieve (_G1: Make profit by facilitate security trading_). When goals are too coarse to be achieved, they can be refined through _AND/ OR-decompositions_ of a root goal into finer sub-goals (_G1: is AND-decomposed into G1.1: and G1.2:_), where an _AND-decomposition_ means that in order to achieve the root goal, all of its sub-goals must be achieved, while for an OR, achieving only one of its sub-goals is enough. Moreover, **softgoals** (_SG1.1_) are used to represent non-functional requirements, and they do not have clear-cut criteria for achievement. 



**Information** is used to represent any informational entities that a goal may (P)roduce, (R)eads, and (S)end entities (_G3.1.1: (P)roduce and (S)end I1_).  An actor may own information, which gives it a full control concerning the usage of information it owns (_stock investor_) (O)wn (_I1_). Actors may depend on one another for information to be provided, where information provision has a time attributes to describe the provision time, and they may trust/ distrust one another for the provided information (_investor_) depend on (_trader_) for (_I2.1_), and trust it for its provision. Finally, actors may delegate goals to one another, and trust/ distrust one another for the achievement of the delegated goals.


![Figure 2](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/exexTropos.png)

Figure 2 

We refine the modeling language of our previous framework (shown in Figure 2) by proposing 4 types of permissions concerning the 4 types of information usage that our framework supports (e.g., (P)roduce, (R)ead, (M)odify and (S)end). Moreover, we extend the language to model permission delegation among actors, and to model trust/ distrust concerning the delegated permissions. While we rely on _Integrity Preserving (IP) provision_ that preserve the integrity of the provided information against corruption or lost to guarantee the completeness of provided/ transferred information.  Moreover, we extend (_read_) and (_produce_) concepts to accommodate a _believability check _ for read/produced information respectively, i.e., produced/read information is believable from the perspective of its producer/ reader, if the produce/ read operation apply a believability check.



At the other hand, we propose several extensions for capturing IQ requirements, here we focus on top-level IQ requirements that is represented as top-level IQ softgoals, which  are softgoal concerning IQ requirements, and they are used as a starting point for capturing  the stakeholders' needs concerning information they use/ own. For example, in Figure 1 we have two softgoals of stock market _SG1.1: high quality [Trading order]_ and _SG1.2: coordinate CB activities among markets_. 


IQ softgoal can be refined into more specific sub softgoals, if the joint satisfaction of these softgoals is considered equivalent to satisfying the refined softgoal. Usually, softgoals refinement into more specific sub softgoals can be done based on some related taxonomy.  Thus, we introduce _And-decomposition_ relation between an IQ softgoal and its sub IQ softgoals instead of _contribution links_ that is usually used for softgoals. Moreover, we rely on the _approximation relation_ through which a softgoal can be satisfied by a Quality Constraint (QC), i.e., a QC can provide clear-cut criteria for the satisfaction of a softgoal. 

Figure 3 shows how top-level softgoal can be refined into sub IQ softgoals (the refinement is based on IQ model). However, not all of the IQ subgoals are used to analyze the top-level IQ softgoal, but they are specialized based on the actual purpose of information use (in Figure 3 only softgoals marked with OK are used to analyze the top-level IQ softgoal). Finally, different leaf IQ softgoals can be approximated into their appropriate Information QC.



![Figure 3](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/softgoals.png)

Figure 3

Here, we show how such information QC can be presented as Datalog logical formals that can be used for clearly deciding whether their related softgoals can be achieved or not.

For example, 

_IQC: any market trades CME securities should coordinate its CB activities with CME_ can be represented as following:

`used_for(NYSE_CB_info, CB):-  read(T, CB, A, NYSE_CB_info)`

`partOf(CME_CB_info, NYSE_CB_info) :- used_for(NYSE_CB_info, CB), relatedToPurpose(CB, CME_CB_info)`

_IQC: information value should be within a min/max value_

`believable(A, I)  :- reader(_, _, A, I), reader(believabilityCheck, P, A, I)`

_IQC: the integrity of the provided information should be preserved against corruption or lost_

`value_complete(A, I)  :-  reader(T,P,A,I), producer(B, I), provideChain(integrity_preserving, T, B, A, I)`

_IQC: information should be accepted only if it was produced by trusted entities_

`trustworthinessOfProduce (A, I):-  reader(_, _, A, I), producer(B, I), provideChain(_, _,B, A, I), trust(trust, A, B, produce, I)`

_IQC: information should be accepted only if it was transfered through trusted entities_

`trustworthinessOfProvidence(A, I) :- reader(_, _, A, I), producer(B, I), provideChain(_,T,B,A,I), trustChain(trust, B, A, provide, I)`


## Implementation prototype 

The Framework prototype consist of 3 main parts: 

1. a graphical user interface (GUI) developed using [Sirius](https://projects.eclipse.org/projects/modeling.sirius), which enable designers for drawing the model diagram by drag-and-drop modeling elements from palettes, and enables for specifying the properties of these elements along with their interrelations. 
2. model-to-text transformation that supports the translating of the graphical models into Datalog formal specifications depending on [Acceleo](https://projects.eclipse.org/projects/modeling.m2t.acceleo)
3. automated reasoning support ([DLV system](http://www.dlvsystem.com/dlv/)) takes the Datalog specification that resulted from translating the graphical model along with the reasoning axioms, and then verifies the correctness and completeness of the requirements model against the properties of the design.

[1] Gharib, M., Giorgini, P.: Modeling and reasoning about information quality requirements. In: Requirements
Engineering: Foundation for Software Quality, pp. 49–64. Springer (2015)
[2] Gharib, M., Giorgini, P.: A goal-based approach for automated specification of information quality policies.
In: Research Challenges in Information Science (RCIS), IEEE Ninth International Conference, to appear. IEEE (2015)
[3] Gharib, M., Giorgini, P.: Dealing with information quality requirements. In: Enterprise, Business-Process and Information Systems Modeling, pp. 379–394. Springer (2015) 