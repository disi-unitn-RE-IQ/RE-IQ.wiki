
Our framework is based on in [i*](ftp://learning.cs.toronto.edu/public_html/dist/eric/DKBS-TR-94-6.pdf)/ [secure Tropos](http://download.springer.com/static/pdf/866/art%253A10.1023%252FB%253AAGNT.0000018806.20944.ef.pdf?auth66=1418634200_6bc256d74ce3538e5217c161c2fce8b1&ext=.pdf) and extends it with the required concepts for modeling and reasoning about IQ requirements.A partial goal model of the flash crash scenario represented in _i*_/ secure Tropos to clarify their main modeling concepts is shown in Figure 1 shown.


![Figure 1](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/extendedTropos.png)

Figure 1 


![Figure 2](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/exexTropos.png)

Figure 2 


**An actor** covers two concepts a **role** and an **agent**, where a role (Stock Market) is an abstract characterization of the behavior of an actor, and an agent (CME) is an actor within a concrete manifestations. Moreover, an agent can _plays_ a role or more (_CME plays a Stock Market_).


An actor can have a set of **goals**, it intends to achieve (_G1: Make profit by facilitate security trading_). When goals are too coarse to be achieved, they can be refined through _AND/ OR-decompositions_ of a root goal into finer sub-goals (_G1: is AND-decomposed into G1.1: and G1.2:_), where an _AND-decomposition_ means that in order to achieve the root goal, all of its sub-goals must be achieved, while for an OR, achieving only one of its sub-goals is enough. Moreover, **softgoals** (_SG1.1_) are used to represent non-functional requirements, and they do not have clear-cut criteria for achievement. 

A **task** is an executable process that represents a detailed way of doing something (_T2.1: Collect trading information_), and it can be _AND/ OR-decomposed_ into finer sub-tasks. Moreover, tasks can be used as a _means-end_ to achieve goals (_T2.1: is a means-end to achieve G2.1:_). **Resources** are used to represent both physical and informational entities that are _needed/ produced for/by_ the satisfaction of a task (_T2.1: produces I2.1: and T2.2: needs I3.1:_). Actors may _depend_ on one another for resource to be provided (_Stock trader depend on Stock investor for I3.1:_), and they may delegate goals to one another. Finally, _trust_ is used to capture the expectation of one actor about the behavior of another concerning the subject of trust.


We proposed several extensions for capturing IQ requirements, here we focus on top-level IQ requirements that is represented as top-level IQ softgoals, which  are softgoal concerning IQ requirements, and they are used as a starting point for capturing  the stakeholders' needs concerning information they use/ own. For example, in Figure 1 we have two softgoals of stock market _SG1.1: high quality [Trading order]_ and _SG1.2: high quality [CB information]_. 

Furthermore, an IQ softgoal can be refined into more specific sub softgoals, if the joint satisfaction of these softgoals is considered equivalent to satisfying the refined softgoal. Usually, softgoals refinement into more specific sub softgoals can be done based on some related taxonomy.  Thus, we introduce _And-decomposition_ relation between an IQ softgoal and its sub IQ softgoals instead of _contribution links_ that is usually used for softgoals. Moreover, we rely on the _approximation relation_ through which a softgoal can be satisfied by a Quality Constraint (QC), i.e., a QC can provide clear-cut criteria for the satisfaction of a softgoal. 

Figure 2 shows how top-level softgoal can be refined into sub IQ softgoals (the refinement is based on IQ model). However, not all of the IQ subgoals  are used to analyze the top-level IQ softgoal, but they are specialized based on the actual purpose of information use (in Figure 2 only softgoals marked with OK are used to analyze the top-level IQ softgoal.

different leaf IQ softgoals can be approximated into the appropriate Information QC.


![Figure 2](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/softgoals.png)

Figure 2

Finally, we show how such information QC can be presented as Datalog logical formals that can be used for clearly deciding whether their related softgoals can be achieved or not.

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