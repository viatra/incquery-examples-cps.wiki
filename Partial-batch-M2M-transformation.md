#Partial batch M2M transformation

This page provides a summary for the partial batch transformation.

##Introduction

The partial batch transformation performs an initial, complete transformation for the model. Then, the changes of the source CyberPhysicalSystem model are traced and collected using a change monitor. Upon re-transforming the model, the transformation runs for only the changed parts of the model.

##How does it work

