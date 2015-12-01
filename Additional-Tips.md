# Introduction
This page collects some additional twecoll examples and handy data processing tips.

# Randomized Sets
Twecoll uses simple files to store its data. If you have access to GNU/Linux utilities such as grep, sort, or head you can perform additional steps in data preparation.

For example, the snippet below samples 100 handles from a large .dat file collected via init.

`sort -R input.dat | head -n 100 >output.dat`

# Mixing Sets
Twecoll supports mixing multiple sets of handles. The following example shows how to visualize the overlap between two handles oazanon and lemanamana.

First, let's retrieve the data.
`twecoll init oazanon`

`twecoll fetch -c 20000 oazanon`

`twecoll init lemanamana`

`twecoll fetch -c 20000 lemanamana`