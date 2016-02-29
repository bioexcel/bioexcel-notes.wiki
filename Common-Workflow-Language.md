The [Common Workflow Language](http://commonwl.org/) (CWL) is a pragmatic approach to a standardized workflow language for executing command line tools on the cloud and on local servers, with a particular focus on coordinating bioinformatics command line tools using [Docker](Docker).

CWL is a [YAML](http://yaml.org/)-based dataflow format, describing how command line tools can be wired together in a pipeline. An example workflow: 

```yaml
#!/usr/bin/env cwl-runner
class: Workflow
requirements:
  - class: ScatterFeatureRequirement
  - class: DockerRequirement
    dockerPull: "debian:8"
inputs:
  - id: "#pattern"
    type: string
  - id: "#infile"
    type: {type: array, items: File}
outputs:
  - id: "#outfile"
    type: File
    source: "#wc.outfile"
steps:
  - id: "#grep"
    run: {import: grep.cwl.yaml}
    scatter: "#grep.infile"
    inputs:
      - id: "#grep.pattern"
        source: "#pattern"
      - id: "#grep.infile"
        source: "#infile"
    outputs:
      - id: "#grep.outfile"

  - id: "#wc"
    run: {import: wc.cwl.yaml}
    inputs:
      - id: "#wc.infile"
        source: "#grep.outfile"
    outputs:
      - id: "#wc.outfile"

```
_Source:
https://github.com/common-workflow-language/workflows/blob/master/workflows/FestivalDemo/filtercount.cwl.yaml_


CWL has a [vibrant community](https://gitter.im/common-workflow-language/common-workflow-language) and [multiple implementations](http://common-workflow-language.github.io/#Implementations), including [Rabix](https://github.com/rabix/rabix), [Galaxy](https://galaxyproject.org/) and a Python-based reference implementation _cwltool_.
