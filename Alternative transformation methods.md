We are planning to provide multiple implementations of the same transformation tasks with different methods.

## Model-to-model transformation

This transformation takes a CPS model as input and creates the corresponding deployment model.

### Alternatives

These implementations will be created under the [transformations](https://github.com/IncQueryLabs/incquery-examples-cps/tree/master/transformations) folder in the repository and under the `org.eclipse.incquery.examples.cps.xfrom.m2m.<id>` namespace.

#### Batch 

1. Xtend (`id = batch.simple`)
  * Details at [[Simple-batch-M2M-transformation]]
1. Xtend + EMF-IncQuery (`id = batch.eiq`)
  * Details at [[Simple-Xtend-and-IncQuery-M2M-transformation]]

#### Incremental

For the incremental alternatives, a differentiating factor is the method to identify changes in the source model which must be synchronized to the target ("dirty flag")

1. Direct notification (`id = incr.direct`)
 * dirty: EMF adapter/IQBase
1. Explicit traceability (`id = incr.expl`)
 * dirty: traceability model state
 * Details at [[Explicity-traceability-M2M-transformation]]
1. Query result traceability (`id = incr.qrt`)
 * dirty: query result bookmarking, traceability saved in deltamonitor
 * Details at [[Query-result-traceability-M2M-transformation]]
1. Partial batch transformation (`id = incr.aggr`)
 * dirty: consider query results as notifications/events, low level change aggregation (transform bigger parts)
 * advanced: notifications independent of source model, transformation may run in background
1. Change-driven transformations  (`id = incr.cdt`)
 * dirty: EVM activation life-cycle
1. VIATRA EMF-based [transformation API](http://wiki.eclipse.org/VIATRA2/EMF/Transformation_API)  (`id = incr.viatra`)

## Model-to-text transformation

This transformation takes a deployment model and produces a corresponding textual representation.