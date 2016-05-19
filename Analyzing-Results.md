
The optimization process generates several artifacts/files:

* ``<stdout>``: The ``pswarmdriver`` command prints the best point found at each
  iteration.  It is often useful to redirect this output to a file for later
  use.  The format of the per iteration best points is:

  ```
    Iter <iter-number> (<cumulative-number-evals>):  f[<var1-val> <var2-val> <var3-val> ...] = <objective-val>
  ```

* **run.log**: This file contains the stdout from running the actual
  simulations (i.e. Cyclus commands).  It is empty if the simulation are being
  run remotely. 

* **obj.log**: This is a human readable text file containing a list of every
  evalutation (i.e. variable values and associated objective value) performed
  by the optimizer - one per line.  The evaluations appear in iteration order,
  although evaluations within a single iteration appear in no particular
  order.  The format is:

  ```
    f[<var1-val> <var2-val> <var3-val> ...] = <objective-val>
  ```

* **pswarm.sqlite**: This is a SQLite database file with several tables
  recording a detailed progression of the entire optimization process. A
  discription of each of these tables and associated fields follows:

  - *patterninfo*: Provides the per-iteration overview of the algorithm's
      progression.

      - iter: optimizer iteration number - one entry for each iteration. 

      - step: step size for the grid/mesh used for e.g. pattern search
          polling.

      - nsearch: number of objective evaluations performed on this iteration
          by the particle swarm portion of the algorithm.

      - npoll: number of objective evaluations performed on this iteration by
          the pattern-search portion of the algorithm.

      - val: best objective value found by the *start* of this iteration.

      - posid: position ID indexing into the posid of the *points* table where
          the best current objective value was found.

  - *patternpolls*: Provides a list of polling points for each iteration
      selected by the pattern-search portion of the algorithm.

      - iter: optimizer iteration number - several entries for each iteration. 

      - val: objective value for this polling position.

      - posid: polling position ID indexing into the posid of the *points*
          table where this objective value was found.

  - *swarmbest*: Records the best point found by the particle swarm portion of
      the algorithm at each iteration - one entry for each iteration.

      - iter: optimizer iteration number.

      - val: best objective value found by the swarm up to the current
          iteration.

      - posid: position ID indexing into the posid of the *points* table where
          the best current objective value was found.

  - *swarmparticles*: Records the point sampled by each particle in the
      particle swarm portion of the algorithm at each iteration - one entry
      for each particle on each iteration.

      - particle: particle ID number.

      - iter: optimizer iteration number.

      - val: objective value for the current particle position.

      - posid: position ID indexing into the posid of the *points*
          for the current particle position.

      - velid: ID indexing into the posid of the *points* table for the
          "point" representing the current velocity in each dimension of the
          particle.

      - vel: The current L2 norm speed of the particle.

  - *swarmparticlesbest*: Records the best point found (among all iterations
      up to the current one) by each particle in the particle swarm portion of
      the algorithm at each iteration - one entry for each particle on each iteration.

      - particle: particle ID number.

      - iter: optimizer iteration number.

      - best: best objective value found by the particle up to this iteration.

      - posid: position ID indexing into the posid of the *points* for the
          particle's best found position.

  - *swarmparticlesmesh*: Records the mesh-projected points sampled by each
      particle in the particle swarm portion of the algorithm at each
      iteration.  This provides the same info as the *swarmparticles* table
      because the in-code configuration for the algorithm has been set to not
      project the particle positions onto the pattern-search mesh.  There is
      one entry for each particle on each iteration.

      - particle: particle ID number.

      - iter: optimizer iteration number.

      - val: objective value for the projected current particle position.

      - posid: position ID indexing into the posid of the *points* for the
          particle's projected position.

  - *points*: Records the optimization variable value for each dimension of
      the optimization for each evaluated point.  This table provides the
      actual variable values associated with all the positions/points provided
      in the other tables.  There is one row for each dimension for each position.

      - posid: ID for the position.

      - dim: dimension or variable number.

      - val: variable value

Using the Data
---------------
