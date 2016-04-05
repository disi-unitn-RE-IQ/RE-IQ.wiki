
The STS-IQ framework adopts and refines our previous works [1,2,3] with concepts and constructs for modeling and analyzing IQ requirements. A partial goal model of the flash crash scenario represented in STS0-IQ modeling language  is shown in Figure 1.


![Figure 1](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/extendedTropos.png)

Figure 1 




**An actor** covers two concepts a **role** and an **agent**, where a role (Stock Market) is an abstract characterization of the behavior of an actor, and an agent (CME) is an actor within a concrete manifestations. Moreover, an agent can _plays_ a role or more (_CME play a Stock Market_). An actor can have a set of **goals**, it intends to achieve (_G1: Make profit by facilitate security trading_). When goals are too coarse to be achieved, they can be refined through _AND/ OR-decompositions_ of a root goal into finer sub-goals (_G1: is AND-decomposed into G1.1: and G1.2:_), where an _AND-decomposition_ means that in order to achieve the root goal, all of its sub-goals must be achieved, while for an OR, achieving only one of its sub-goals is enough. Moreover, **softgoals** (_SG1.1_) are used to represent non-functional requirements, and they do not have clear-cut criteria for achievement. 



**Information** is used to represent any informational entities that a goal may (P)roduce, (R)eads, and (S)end entities (_G3.1.1: (P)roduce and (S)end I1_).  An actor may own information, which gives it a full control concerning the usage of information it owns (_stock investor_) (O)wn (_I1_). Actors may depend on one another for information to be provided, where information provision has a time attributes to describe the provision time, and they may trust/ distrust one another for the provided information (_investor_) depend on (_trader_) for (_I2.1_), and trust it for its provision. Finally, actors may delegate goals to one another, and trust/ distrust one another for the achievement of the delegated goals.


![Figure 2](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/exexTropos.png)

Figure 2 

We refine the modeling language of our previous framework (shown in Figure 2) by proposing 4 types of permissions concerning the 4 types of information usage that our framework supports (e.g., (P)roduce, (R)ead, (M)odify and (S)end). Moreover, we extend the language to model permission delegation among actors, and to model trust/ distrust concerning the delegated permissions. While we rely on _Integrity Preserving (IP) provision_ that preserve the integrity of the provided information against corruption or lost to guarantee the completeness of provided/ transferred information.  Moreover, we extend (_read_) and (_produce_) concepts to accommodate a _believability check _ for read/produced information respectively, i.e., produced/read information is believable from the perspective of its producer/ reader, if the produce/ read operation apply a believability check.



Here, we show how such information QC can be presented as Datalog logical formals that can be used for clearly deciding whether their related softgoals can be achieved or not.

For example, 

##_IQC: any market trades CME securities should coordinate its CB activities with CME_ can be represented as following:
## `used_for(NYSE_CB_info, CB):-  read(T, CB, A, NYSE_CB_info)`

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