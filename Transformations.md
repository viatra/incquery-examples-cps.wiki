We are planning to provide multiple implementations of the same transformation tasks with different methods.

## Model-to-model transformation

This transformation takes a CPS model as input and creates the corresponding deployment model.

### Alternatives

These implementations will be created under the [transformations](https://github.com/IncQueryLabs/incquery-examples-cps/tree/master/transformations) folder in the repository and under the `org.eclipse.incquery.examples.cps.xfrom.m2m.<id>` namespace.

#### Batch 

1. Xtend (`id = batch.simple`)
1. Xtend + EMF-IncQuery (`id = batch.eiq`)

#### Incremental

For the incremental alternatives, a differentiating factor is the method to identify changes in the source model which must be synchronized to the target ("dirty flag")

1. Source-target comparison (`id = incr.expl`)
 * dirty: explicit traceability
1. Source only (`id = incr.qrbm`)
 * dirty: query result bookmarking, traceability saved in deltamonitor
1. Direct notification (`id = incr.direct`)
 * dirty: EMF adapter
1. Filter changes  (`id = incr.aggr`)
 * dirty: low level change aggregation
1. Change-driven transformations  (`id = incr.cdt`)
 * dirty: EVM activation life-cycle
1. VIATRA EMF-based [transformation API](http://wiki.eclipse.org/VIATRA2/EMF/Transformation_API)  (`id = incr.viatra`)

## Model-to-text transformation

This transformation takes a deployment model and produces a corresponding textual representation.