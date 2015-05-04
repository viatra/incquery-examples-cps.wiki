#Partial batch M2M transformation

This page provides a summary for the partial batch transformation.

##Introduction

The partial batch transformation performs an initial, complete transformation for the model. Then, the changes of the source CyberPhysicalSystem model are traced and collected using a change monitor. Upon re-transforming the model, the transformation runs for only the changed parts of the model.

##How does it work

This transformation uses the Event-driven Virtual Machine (EVM) feature of the EMF-IncQuery. Registrations of changes are triggered by an appearing or disappearing EMF-IncQuery pattern match. Based on the appearance, disappearance or update of a model element since the last transformation, actions are to be taken when the transformation is initiated again.

The EMF-IncQuery query definitions of the transformation for the model elements are detailed below.

