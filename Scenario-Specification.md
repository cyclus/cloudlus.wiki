
Two files are needed to describe an optimization scenario.  A templated Cyclus
input file and a scenario configuration file.  The significance and details of
each of these are described in the following sections.

Templated Cyclus Input File
----------------------------

This is a normal Cyclus input file (i.e. in xml format) with all the
prototypes, recipes/compositions, etc. that are to be a part of the fuel cycle
scenario being modeled.  The main difference is that, instead of normal
deployments or initial facilities being specified, a special placeholder is
used.  This allows the optimizer to fill in arbitrary combinations of
deployments that it chooses as part of the optimization processes.  To
accomplish this, the optimizer is designed to use the
[:cycamore:DeployInst](http://fuelcycle.org/user/cycamoreagents.html#cycamore-deployinst)
archetype.

A special ``DeployInst`` prototype is created for the optimizer, and one
instance of this facility is specified in the initially deployed facilities.
This can work with either the normal or flat Cyclus input file formats.  For
the normal input file format, it looks like this:

```xml
...
...
<region>
    <name>SingleRegion</name>
    <config><NullRegion/></config>
    <institution>
        <name>optim_deployer</name>
        <initialfacilitylist></initialfacilitylist>
        <config>
            <DeployInst>
                <prototypes>{{range .Builds}}
                    <val>{{.Proto}}</val>{{end}}
                </prototypes>

                <build_times>{{range .Builds}}
                    <val>{{.Time}}</val>{{end}}
                </build_times>

                <n_build>{{range .Builds}}
                    <val>{{.N}}</val>{{end}}
                </n_build>

                <lifetimes>{{range .Builds}}
                    <val>{{.Lifetime}}</val>{{end}}
                </lifetimes>
            </DeployInst>
        </config>
    </institution>
</region>
...
...
```

For the flat input file format it looks like this:

```xml
...
...
<prototype>
    <name>optim_deployer</name>
    <config>
        <DeployInst>
            <prototypes>{{range .Builds}}
                <val>{{.Proto}}</val>{{end}}
            </prototypes>

            <build_times>{{range .Builds}}
                <val>{{.Time}}</val>{{end}}
            </build_times>

            <n_build>{{range .Builds}}
                <val>{{.N}}</val>{{end}}
            </n_build>

            <lifetimes>{{range .Builds}}
                <val>{{.Lifetime}}</val>{{end}}
            </lifetimes>
        </DeployInst>
    </config>
</prototype>
...
...
...
<agent> <name>deployer1</name> <prototype>optim_deployer</prototype> </agent>
...
...
```

A full sample templated input file (using the flat schema) can be found
[here](https://github.com/rwcarlsen/cloudlus/blob/master/example/optim/cyclus-tmpl.xml).

If other initial-condition or static/single build agents/facilities need to be
a part of the scenario, they should be specified in the scenario configuration
file rather than in the input file.  The optimizer's special ``DeployInst``
should be the only agent deployed in the input file.  The optimizer's
``DeployInst`` prototype and instance don't need to have any particular or
special names - their names are arbitrary.

You can also optionally put a "handle" placeholder in allowing each input file
to be marked with the Handle field as specified in scenario configuration
file(s):

```xml
<simulation>
  <schematype>flat</schematype>
  <control>
    <simhandle>{{.Handle}}</simhandle>
    <duration>2400</duration>
    <startmonth>1</startmonth>
    ...
    ...
```

Scenario Configuration File
----------------------------


