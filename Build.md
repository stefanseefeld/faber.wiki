A build is a single execution of a build process as defined in build scripts.

The build process is defined in terms of a set of inter-dependent _targets_ that form a direct acyclic graph (DAG) combined with actions that encode how to make them. A build request uses one or more of these targets as the goal, and invokes all the necessary actions in the DAG to build it.

Typically, a build process is parametrized using different features, tools, etc., so a single build will be an instance of a particular [[build variant|Build Variant]].

Build variants may be built one after another from the same sources, though to avoid target files to collide, it is recommended to specify separate build directories for each.