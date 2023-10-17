
# Benchmarks
![Render of benchmarking objects (a though d)](images/benchmarking_composite.png)

a. shows a mesh node that is graded with two materials

b. shows a screwdriver that consists of a mesh node and graded with three materials

c. shows a soft actuator that consists of a functional geometry node and graded with three materials

d. shows a mug that is designed using multiple functional geometry nodes and boolean operations

### Timing Results
|   **Example**    	   | **Object  Size (mm)** 	|      **Voxels**     	| **Evaluation Time (s)** 	| **Slicing Time (s)** 	| **Voxels per second** 	|
|:--------------------:|:---------------------:	|:-------------------:	|:-----------------------:	|:--------------------:	|:---------------------:	|
| OpenVCAD Text (a) 	  |      140 x 7 x 28     	| $2.8 \times 10^{8}$ 	|            21           	|           7          	|  $1.0 \times 10^{7}$  	|
|  Screwdriver (b)  	  |     22 x 144 x 22     	| $6.7 \times 10^{8}$ 	|            97           	|          15          	|  $5.9 \times 10^{6}$  	|
| Soft  Actuator (c) 	 |      48 x 48 x 75     	| $1.8 \times 10^{9}$ 	|           251           	|          41          	|  $6.3 \times 10^{6}$  	|
|    Mug (d)      	    |      96 x 63 x 90     	| $5.6 \times 10^{9}$ 	|           836           	|          120         	|  $5.9 \times 10^{6}$  	|

# Case Studies
## Functionally Graded Gyroidal Wing
OpenVCAD's functional geometry node is well suited to express triply periodic geometry like the gyroid pattern in the figure below. Functional patterns can be clipper with a boundary mesh to form infill patterns. Additionally, geometric features can be parameterized on spatial location. In the below example, the unit cell size is linearly decreased along the x-axis. The example was generated using 8 line OpenVCAD script.  
![Network and render of gyroidal wing](documentation/wing_network.png)
```
root((-23, -5, -1), (23, 5, 3), (0.05, 0.05, 0.05)){
	fgrade(["0.021739 * x + 0.5", "-0.021739 * x + 0.5"], ["red", "blue"], "prob"){
		intersection(){
			mesh("OpenVCAD-Examples/multi-material/wing/wing.stl", "red");
			function("sin(((2 * pi) / (-0.06304347 * x + 1.55)) * x) * cos(((2 * pi) / (-0.06304347 * x + 1.55)) * y) + 
				  sin(((2 * pi) / (-0.06304347 * x + 1.55)) * y) * cos(((2 * pi) / (-0.06304347 * x + 1.55)) * z) + 
				  sin(((2 * pi) / (-0.06304347 * x + 1.55)) * z) * cos(((2 * pi) / (-0.06304347 * x + 1.55)) * x)", "red");
}}}
```