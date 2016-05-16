
This example assumes that you have [Cyclus](http://github.com/cyclus/cyclus)
and [Cycamore](http://github.com/cyclus/cycamore) installed locally.  You will
also need to install the ``pswarmdriver`` command from the cloudlus
repository.  The installation instructions for on the [cloudlus repository
readme](https://github.com/rwcarlsen/cloudlus) should install it (in addition
to the other cloudlus tools).

Preparing Optimization Files
-------------------------------

There are 2 files needed in order to perform a Cyclus deployment optimization:

* **templated Cyclus input file**: This file is a mostly normal Cyclus input
  file containing all the details of the facilities, etc. that you want in the
  fuel cycle scenario.  A sample templated input file can be found
  [here](https://github.com/rwcarlsen/cloudlus/blob/master/example/optim/cyclus-tmpl.xml).
  The only required difference from a normal input file is that, instead of
  listing deployment for facilities, you will have a special placeholder with
  a ``:cycamore:DeployInst`` that looks roughly like this:

```xml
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
```

* **scenario configuration file**: This is a JSON formatted file that defines
  prototypes available for construction (i.e. optimizer variables),
  constraints such as availability dates for prototypes, initial facility
  conditions, etc.  A sample scenario configuration file can be found
  [here](https://github.com/rwcarlsen/cloudlus/blob/master/example/optim/scenario.json).

The scenario configuration file has a lot of parameters that control both
simulation details and control over the optimization.  Some of the parameters
must be set consistent with the templated input file.  These include:

* ``SimDur``: The simulation duration.

* ``CyclusTmpl``: The name of the templated Cyclus input file.

* ``Facs``: A list of facility types (i.e. prototypes) - any Life/Cap
  parameters must must match corresponding prototype lifetimes and capacities
  in the Cyclus input file.

The ``BuildPeriod`` sets how often new facility deployments can be made (e.g.
every 24 months) allowing control of the optimization granularity and number
of (input) variables.  ``StartBuilds`` allows the specification of static
facility builds (i.e. not part of the optimization variables).  And finally
``MinPower`` and ``MaxPower`` define a capacity curve in terms of the ``Facs``
``Cap`` values that the constrain deployment schedules the optimizer is
allowed to choose.  This allows users to define upper and lower bounds for any
arbitrary capacity curve over time.  Each entry in each of the two series'
represents the min or max capacity that must be deployed/active at each
deployment period.  A 1200 month simulation with a 24 month build period must
have 50 entries in each of these series'.

Running the Optimization
--------------------------

Assuming you have download the sample [Cyclus input
file](https://github.com/rwcarlsen/cloudlus/blob/master/example/optim/cyclus-tmpl.json)
and [scenario configuration
file](https://github.com/rwcarlsen/cloudlus/blob/master/example/optim/scenario.json)
(or created/modified your own) do the following inside the same directory as
the just mentioned files:

```bash
pswarmdriver -scen scenario.json -npar 60 > optim.log
```

This will start an optimization run on your local machine with 60 particles
(i.e. 60 simulations per iteration), running hundreds of Cyclus simulations in
several optimizer iterations.  The particular objective function selected in
our scenario configuration file rewards fast reactor energy and penalizes
light water reactor energy effectively driving toward a fast transition to
fast reactors.  If you run out of patience, you can kill the optimization any
time.

Looking at Results
-------------------



