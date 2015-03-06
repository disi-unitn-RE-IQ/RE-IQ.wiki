The Eclipse Framework requires 

1. Sirius project that enables for modeling the requirements models; 
2. Acceleo project (Model-to-Text Transformation) that enables for transforming the requirements models into formal Datalog language.

Constructing your framework:

1- Open Eclipse framework;

2- Import com.unitn.it.iqtool.zip (File-> Import -> Existing Projects into Workplace);

![Figure 1](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/manual1.PNG)

Figure 1

3- Run configuration; 

![Figure 2](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/manual2.PNG)

Figure 2

In the resulting Eclipse framework,
 
1- Open Sirius perspective (Windows-> Open Perspective-> Other);

![Figure 3](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/manual3.PNG)

Figure 3


2-	Import the following projects (File-> Import -> Existing Projects into Workplace) 
- it.unitn.iqre.model.zip;
- it.unitn.iqre.design.zip;
- it.unitn.iqre.DLVSolver.zip;
- it.unitn.iqre.predicatesgenerator.zip.

![Figure 4](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/manual4.PNG)

Figure 4

3- Press the (new Design Diagram) and your modeling framework will open, where you can draw the requirements diagrams;

![Figure 5](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/manual5.PNG)

Figure 5

![Figure 6](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/manual6.PNG)

Figure 6

4- Open Acceleo perspective (Figure 7) then Run configuration  (Figure 8) – add Acceleo new configuration and fill it as in figure 9, and then press run;

![Figure 7](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/manual7.PNG)

Figure 7

![Figure 8](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/manual8.PNG)

Figure 8

5- Run DlvProject that will verify the requirements model you created, you can run it as Java Application (Figure 9);

![Figure 9](https://github.com/disi-unitn-RE-IQ/RE-IQ/blob/master/pics/Capture%2010.PNG)

Figure 9