[Galaxy](https://galaxyproject.org/) is an _open, web-based platform for data intensive biomedical research_. Galaxy can be accessed on a free public server http://usegalaxy.org/, or [installed locally in the lab](https://wiki.galaxyproject.org/Admin/GetGalaxy).

Rather than building a workflow up-front, Galaxy uses a _data playground_ approach, effectively building a workflow implicitly by applying a series of operations on the data items, keeping a _History_ of all intermediate data items that are produced (and how they were made), making it easy to rerun parts of the workflow and share the results with others.

Galaxy has tight integration with a [large collection of tools](https://toolshed.g2.bx.psu.edu/) for genomics and sequence analysis, and is therefore popular for Next-Gen Sequencing data analysis. Adding a new tool is done by making a little Python wrapper and a description.


Maintaining a Galaxy instance can be a challenge, as it means also keeping track of all the installed tools and reference datasets. Recently Galaxy is also available as a [Docker](Docker) image, which simplifies the installation.

Galaxy is working on [Common Workflow Language](Common Workflow Language) support.