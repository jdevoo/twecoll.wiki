# Introduction
This page collects some additional twecoll examples and handy data processing tips.

# Randomize Sets
Twecoll uses simple files to store its data. If you have access to GNU/Linux utilities such as grep, sort, or head you can perform additional steps in data preparation.

For example, the snippet below samples 100 handles from a large .dat file collected via init.

`sort -R input.dat | head -n 100 >output.dat`