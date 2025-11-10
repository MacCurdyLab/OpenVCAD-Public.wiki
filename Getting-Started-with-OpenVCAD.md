# Getting Started with OpenVCAD

This tutorial will guide you through designing basic 3D objects using OpenVCAD. We will cover how to create objects with both single and multiple materials using Python and the pyvcad library. All code is accessible in the [examples directory](https://github.com/MacCurdyLab/OpenVCAD-Public/tree/main/examples/getting_started). 

> **This guide assume you have OpenVCAD installed. [Please see this page for an install guide](https://github.com/MacCurdyLab/OpenVCAD-Public/tree/main/examples/getting_started).**

# Hello World

Let's examine the Python script below. Going line by line: The `import pyvcad as pv` statement imports the pyvcad library and gives it the alias `pv`, which we'll use to prefix all our calls. We will also `import pyvcad_rendering as viz` for rendering. Next, we create a `MaterialDefs` object that loads material configurations from a JSON file. This configuration maps material names and colors for visualization, allowing us to convert named materials like "red" or "blue" into integer IDs that OpenVCAD understands. We then use `center_point = pv.Vec3(0, 0, 0)` to define the center point of our rectangular prism, and `dimensions = pv.Vec3(10,10,10)` to set its size along the `XYZ` axes. Finally, `root = pv.RectPrism(center_point, dimensions, materials.id("red"))` creates our object using these variables. Since this is our only object, we assign the `pv.RectPrism` as the design's root. The `materials` object converts the color name "red" to its corresponding integer ID. 

```python
import pyvcad as pv
import pyvcad_rendering as viz

# Load our material config. This provides a mapping between string names 
# and IDs VCAD can use
materials = pv.default_materials

# Creates a 10mm cube centered at 0,0,0
center_point = pv.Vec3(0, 0, 0)
dimensions = pv.Vec3(10,10,10)

root = pv.RectPrism(center_point, dimensions, materials.id("red"))

viz.Render(root, materials) # Render the cube via a pop-up window
```

# Composition

OpenVCAD constructs objects using tree structures based on [Constructive Solid Geometry](https://en.wikipedia.org/wiki/Constructive_solid_geometry) (CSG). OpenVCAD classifies its nodes into categories according to how many children they can have: unary (one), binary (two), and n-ary (many). At the bottom of the tree, leaf nodes define the basic geometry. Intermediate nodes transform, combine, and modify different pieces of geometry. OpenVCAD also includes material nodes that can modify multi-material distribution (more details later). Below is a complete list of composition nodes:

| Union | Translate |
| --- | --- |
| Difference | Rotate |
| Intersection | Scale |
| Tile | Sum |

Each node type has a specific method for adding children, which ensures the correct number of child nodes are attached. The following table shows the different methods used to add children for each node type.

| **Type** | **Call** |
| --- | --- |
| Leaf | NA |
| Unary | `.set_child()` |
| Binary | `.set_left()`and `.set_right()` |
| N-ary | `.add_child()` |

## Union

This example defines two spheres that overlap slightly. The `union` combines the objects into a single object.

```python
import pyvcad as pv
import pyvcad_rendering as viz

materials = pv.default_materials

# Create two overlapping spheres
radius = 5
left_sphere  = pv.Sphere(pv.Vec3(-radius/2, 0, 0), radius, materials.id("red"))
right_sphere = pv.Sphere(pv.Vec3(+radius/2, 0, 0), radius, materials.id("red"))

# Perform boolean operation
root = pv.Union()
root.add_child(left_sphere)
root.add_child(right_sphere)

viz.Render(root, materials)
```

![1_composition_union.png](images/c8ec0c17-9ca8-4d52-a83b-462e4f9ee39a.png)

## Intersection

The same overlapping spheres are intersected. 

> Note: in this example we add the children at the same time we construct the `Intersection` node. We could have added them like the previous example with `.add_child()`
> 

```python
import pyvcad as pv
import pyvcad_rendering as viz

materials = pv.default_materials

# Create two overlapping spheres
radius = 5
left_sphere  = pv.Sphere(pv.Vec3(-radius/2, 0, 0), radius, materials.id("red"))
right_sphere = pv.Sphere(pv.Vec3(+radius/2, 0, 0), radius, materials.id("red"))

# Perform boolean operation, in a single line, don't worry about the 'False' for now
root = pv.Intersection(False, [left_sphere, right_sphere])

viz.Render(root, materials)
```

![2_composition_intersection.png](images/030d6584-d753-49d7-b756-af1730e1ad80.png)

## Difference

```python
import pyvcad as pv
import pyvcad_rendering as viz

materials = pv.default_materials

# Create two overlapping spheres
radius = 5
left_sphere  = pv.Sphere(pv.Vec3(-radius/2, 0, 0), radius, materials.id("red"))
right_sphere = pv.Sphere(pv.Vec3(+radius/2, 0, 0), radius, materials.id("red"))

# Perform boolean operation, difference must have exactly two children (A - B)
root = pv.Difference()
root.set_left(left_sphere)
root.set_right(right_sphere)

# Could also do:
# root = pv.Difference(left_sphere, right_sphere)

viz.Render(root, materials)
```

![3_composition_difference.png](images/67f33f6c-282f-4686-91cf-0ab6bebbeab4.png)

## More Complex Example

This example demos using CSG along with rotation nodes.

```python
import pyvcad as pv
import pyvcad_rendering as viz

materials = pv.default_materials

# Define a cylinder we will use multiple times
# Syntax: pv.Cylinder(center point, radius, height, material id)
base_cylinder = pv.Cylinder(pv.Vec3(0,0,0), 2, 9, materials.id("gray"))

root = pv.Difference(
    pv.Intersection(False, [
        pv.RectPrism(pv.Vec3(0,0,0), pv.Vec3(8,8,8), materials.id("gray")),
        pv.Sphere(pv.Vec3(0,0,0), 5.5, materials.id("gray"))
    ]),
    pv.Union(False, [
        base_cylinder,
        #  Syntax: pv.Rotate(pitch,yaw,roll, around point, child node)
        pv.Rotate(90,0,0, pv.Vec3(0,0,0), base_cylinder), 
        pv.Rotate(0,90,0, pv.Vec3(0,0,0), base_cylinder)
    ])
)

viz.Render(root, materials)
```

![4_csg_example.png](images/6bc2f770-3949-485a-a78a-232fc6b7a1d5.png)

![image.png](images/image%206.png)

# Multi-material Design

OpenVCAD's true power lies in its multi-material design capabilities. Using the same tree structure, we can systematically define objects with multiple materials. We'll start with examples of how composition nodes interact with multiple material design. Then we'll explore how multi-material gradients can be expressed using the functional grading node.

## Basic Multi-material Design

This example uses the two overlapping spheres from the earlier demos, but now the spheres are defined with two different colors (red and blue). In OpenVCAD, most geometric leaves must be assigned a single material. When we combine these objects using boolean operations like `union` or `intersection`, their multi-material distributions must be combined. In this example, each sphere retains its original material assignment. The overlapping region will be red, though this isn't visible in the example. This occurs because there's a conflicting region where two material distributions are defined—the default behavior is to use the distribution from the first (left-hand) child of the node. We'll explore how to modify this behavior later.

```python
import pyvcad as pv
import pyvcad_rendering as viz

materials = pv.default_materials

# Create two overlapping spheres
radius = 5
left_sphere  = pv.Sphere(pv.Vec3(-radius/2, 0, 0), radius, materials.id("red"))
right_sphere = pv.Sphere(pv.Vec3(+radius/2, 0, 0), radius, materials.id("blue"))

# Perform boolean operation
root = pv.Union()
root.add_child(left_sphere)
root.add_child(right_sphere)

viz.Render(root, materials)
```

![5-1_multi_material_hello_world.png](images/16a70b04-1697-4473-b13a-12b0954b0b2a.png)

## Intersection with Multi-material Design

The `intersection` node combines multi-material distributions the same way as the `union` node. The overlapping region appears red since the left (red) sphere was added to the intersection first.

```python
import pyvcad as pv
import pyvcad_rendering as viz

materials = pv.default_materials

# Create two overlapping spheres
radius = 5
left_sphere  = pv.Sphere(pv.Vec3(-radius/2, 0, 0), radius, materials.id("red"))
right_sphere = pv.Sphere(pv.Vec3(+radius/2, 0, 0), radius, materials.id("blue"))

# Perform boolean operation
root = pv.Intersection(False, [left_sphere, right_sphere])

viz.Render(root, materials)
```

![5-2_multi_material_hello_world.png](images/a1b7d26b-4e3d-4ba6-8371-f4c893fa2dcf.png)

You can also combine the material distributions of multiple children instead of using just one. To do this, set the first parameter of the `Intersection` to true: `pv.Intersection(True, [left_sphere, right_sphere])`. When enabled, this combines and normalizes all child distributions. In this example, the intersecting region will contain equal parts red and blue, which VCAD Studio visualizes as magenta.

```python
import pyvcad as pv
import pyvcad_rendering as viz

materials = pv.default_materials

# Create two overlapping spheres
radius = 5
left_sphere  = pv.Sphere(pv.Vec3(-radius/2, 0, 0), radius, materials.id("red"))
right_sphere = pv.Sphere(pv.Vec3(+radius/2, 0, 0), radius, materials.id("blue"))

# Perform boolean operation
root = pv.Intersection(True, [left_sphere, right_sphere])

viz.Render(root, materials)
```

![5-3_multi_material_hello_world.png](images/b1bc6bda-6f9f-44f3-8b9d-306f7720d924.png)

## Functional Grading with the `FGrade` Node

OpenVCAD provides a fine-grained method to create multi-material spatial gradients. The `FGrade` node performs functional grading of its child's material by using overlapping probability density functions (PDFs) to define material composition. These functions represent the volume fractions of component materials, allowing creation of complex pseudo alloys and digital materials with spatial variance. Because functions express the gradients, the multi-material distribution is captured implicitly, enabling gradient sampling at any resolution with perfect accuracy.

Multiple component materials can be graded together with two key requirements: 1) each material must have a corresponding PDF that expresses its volume gradation, and 2) at any spatial location, all PDFs must sum to 1. It's common to create inverse PDFs to produce cross-fade gradients.

Users can specify these expressions using either math expression strings or function pointers, with math strings being the faster, preferred method. The example below demonstrates a simple rectangular prism with a linear cross-gradient between red and blue. For spatial grading, several variables are available, including `xyz` coordinates as well as spherical and cylindrical coordinates. _You can view these [expressions on a graphing calculator](https://www.desmos.com/calculator/tunonwveal)._

```python
import pyvcad as pv
import pyvcad_rendering as viz

materials = pv.default_materials

bar = pv.RectPrism(pv.Vec3(0,0,0), pv.Vec3(100,50,10), materials.id("gray"))

# A functional gradient that is 100% blue at x=-50 and 100% at x=50
root = pv.FGrade(["x/100 + 0.5", "-x/100 + 0.5"],
                 [materials.id("red"), materials.id("blue")], False)
root.set_child(bar)

viz.Render(root, materials) # Render as usual

# UNCOMMENT THIS to export the object for 3D printing, simulation, etc.
# This brings up a wizard to guide you through the export process
viz.Export(root, materials)
```

> You can export your designs to various formats by calling: viz.Export(root, materials)

![6_functional_grade.png](images/bef8a4e4-189b-4bbb-b79e-5b43319b2a83.png)

# Next Steps
You now have a basic understand of how OpenVCAD works. Here are some next steps:
1. [Explore our examples](https://github.com/MacCurdyLab/OpenVCAD-Public/tree/main/examples)
2. [Read some of our papers on OpenVCAD](https://github.com/MacCurdyLab/OpenVCAD-Public#publications)
3. [Reference the `pyvcad` documentation](https://matterassembly.org/pyvcad)

