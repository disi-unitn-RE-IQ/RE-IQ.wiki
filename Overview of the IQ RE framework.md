
Our framework is based on in [i*](ftp://learning.cs.toronto.edu/public_html/dist/eric/DKBS-TR-94-6.pdf)/ [secure Tropos](http://download.springer.com/static/pdf/866/art%253A10.1023%252FB%253AAGNT.0000018806.20944.ef.pdf?auth66=1418634200_6bc256d74ce3538e5217c161c2fce8b1&ext=.pdf) and extends it with the required concepts for modeling and reasoning about IQ requirements.A partial goal model of the flash crash scenario represented in \textit{i*}/ secure Tropos to clarify their main modeling concepts is shown in Figure 1 shown.


![Figure 1](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/secureTropos.png)

Figure 1 

**An actor** covers two concepts a **role** and an **agent**, where a **role **(Stock Market) is an abstract characterization of the behavior of an **actor**, and an **agent**(CME) is an **actor** within a concrete manifestations. Moreover, an **agent** can _plays _ a **role** or more (_CME plays a Stock Market_).


**Actors** can have a set of goals, it intends to achieve (_G1: Make profit by facilitate security trading_). When goals are too coarse to be achieved, they can be refined through AND/ OR-decompositions of a root goal into finer sub-goals (\texttt{G1:} is AND-decomposed into \texttt{G1.1:} and \texttt{G1.2:}), where an AND-decomposition means that in order to achieve the root goal, all of its sub-goals must be achieved, while for an OR, achieving only one of its sub-goals is enough. Moreover, softgoals (\texttt{SG1.1}) are used to represent non-functional requirements, and they do not have clear-cut criteria for achievement. 
A task is an executable process that represents a detailed way of doing something (\texttt{T2.1: Collect trading information}), and it can be AND/ OR-decomposed into finer sub-tasks. 
Moreover, tasks can be used as a means-end to achieve goals (\texttt{T2.1:} is a means-end to achieve \texttt{ G2.1:}). Resources are used to represent both physical and informational entities that are needed/ produced for/by the satisfaction of a task (\texttt{T2.1:} \texttt{produces} \texttt{I2.1:} and (\texttt{T2.2:} \texttt{needs} \texttt{I3.1:}). Actors may depend on one another for resource to be provided (\texttt{Stock trader} depend on \texttt{Stock investor} for \texttt{I3.1:}), and they may delegate goals to one another. Finally, trust is used to capture the expectation of one actor about the behavior of another concerning the subject of trust.





The Framework prototype consist of 3 main parts: 

1. a graphical user interface (GUI) developed using [Sirius](https://projects.eclipse.org/projects/modeling.sirius), which enable designers for drawing the model diagram by drag-and-drop modeling elements from palettes, and enables for specifying the properties of these elements along with their interrelations. 
2. model-to-text transformation that supports the translating of the graphical models into Datalog formal specifications depending on [Acceleo](https://projects.eclipse.org/projects/modeling.m2t.acceleo)
3. automated reasoning support ([DLV system](http://www.dlvsystem.com/dlv/)) takes the Datalog specification that resulted from translating the graphical model along with the reasoning axioms, and then verifies the correctness and completeness of the requirements model against the properties of the design.