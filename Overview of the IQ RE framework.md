
Our framework is based on in [i*](ftp://learning.cs.toronto.edu/public_html/dist/eric/DKBS-TR-94-6.pdf)/ [secure Tropos](http://download.springer.com/static/pdf/866/art%253A10.1023%252FB%253AAGNT.0000018806.20944.ef.pdf?auth66=1418634200_6bc256d74ce3538e5217c161c2fce8b1&ext=.pdf) and extends it with the required concepts for modeling and reasoning about IQ requirements.

![Figure 1](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/secureTropos.png)

Figure 1 

A partial goal model of the flash crash scenario represented in \textit{i*}/ secure Tropos to clarify their main modeling concepts is shown in Figure 1 shown.






The Framework prototype consist of 3 main parts: 

1. a graphical user interface (GUI) developed using [Sirius](https://projects.eclipse.org/projects/modeling.sirius), which enable designers for drawing the model diagram by drag-and-drop modeling elements from palettes, and enables for specifying the properties of these elements along with their interrelations. 
2. model-to-text transformation that supports the translating of the graphical models into Datalog formal specifications depending on [Acceleo](https://projects.eclipse.org/projects/modeling.m2t.acceleo)
3. automated reasoning support ([DLV system](http://www.dlvsystem.com/dlv/)) takes the Datalog specification that resulted from translating the graphical model along with the reasoning axioms, and then verifies the correctness and completeness of the requirements model against the properties of the design.