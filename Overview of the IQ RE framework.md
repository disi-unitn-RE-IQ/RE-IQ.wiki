Overview:

The Framework prototype consist of 3 main parts: 

1. a graphical user interface (GUI) developed using [Sirius](https://projects.eclipse.org/projects/modeling.sirius), which enable designers for drawing the model diagram by drag-and-drop modeling elements from palettes, and enables for specifying the properties of these elements along with their interrelations. 
2. model-to-text transformation that supports the translating of the graphical models into Datalog formal specifications depending on [Acceleo](https://projects.eclipse.org/projects/modeling.m2t.acceleo)
3. automated reasoning support ([ DLV system](http://www.dlvsystem.com/dlv/)) takes the Datalog specification that resulted from translating the graphical model along with the reasoning axioms, and then verifies the correctness and completeness of the requirements model against the properties of the design.
