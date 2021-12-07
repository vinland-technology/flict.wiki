# Rough idea 

## Input 

* scan report (e.g. Scancode JSON)
* directives to:
    * split package into sub packages
    * include files and directories in to sub packages
    * exclude files and directories in to sub packages
    * curate licenses 

## Output

A report (JSON, our own format) with information about
* list of sub packages with
    * copyright statements
    * license expressions

### Export

It should be possible to export the report to an SBoM (SPDX 2.2.1/3.0 (SPDX Lite?)).

# Similar tools

[Scancode-manifestor](https://github.com/vinland-technology/scancode-manifestor) does a similar thing. Some ideas can be reused (and certainly lessons learned) but a rewrite is needed.