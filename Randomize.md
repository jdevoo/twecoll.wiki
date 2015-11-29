Twecoll uses simple files to store its data. If you have access to GNU/Linux utilities such as grep, sort, or head you can perform additional steps in data preparation.

For example, the snippet below samples 100 handles from a large DAT file collected via init.

`sort -R input | head -n 100 >output`