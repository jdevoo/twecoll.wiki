# Introduction
This page collects some additional twecoll examples and handy data processing tips.

# Randomized Sets
Twecoll uses simple files to store its data. If you have access to GNU/Linux utilities such as grep, sort, or head you can perform additional steps in data preparation.

For example, the snippet below samples 100 handles from a large .dat file collected via init.

`$ sort -R input.dat | head -n 100 >output.dat`

# Mixing Sets
Twecoll supports mixing multiple sets of handles. The following example shows how to visualize the overlap between two handles oazanon and lemanamana.

First, let's retrieve the data.

`$ twecoll init oazanon`

`$ twecoll fetch -c 20000 oazanon`

`$ twecoll init lemanamana`

`$ twecoll fetch -c 20000 lemanamana`

Now, we can generate the combined GML file of handles from oazanon and lemanamana as follows.

`$ twecoll edgelist oazanon lemanamana`

Twecoll recognizes that multiple handles are passed to edgelist. In that case, shapes are assigned to each handle instead of the usual up and down triangles. If edgelist is called with the strong ties switch (-s), community coloring is preserved, otherwise a unique color is assigned to each handle and edges remain grey. The GML file captures the source .dat file for each node.

![](https://farm1.staticflickr.com/697/22819479903_6a3e9a6258_z_d.jpg)

In the resulting diagram, yellow circles represent the second handle (lemanamana's) and red squares the first handle (oazanon's). Black round circles are used for handles of lemanamana which exceeded the fetch count (> 20000 friends).