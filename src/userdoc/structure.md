---
title: Framework Structure
layout: default
nav_order: 20
---

# Framework Structure 

### Stakeholders of the Architecture and their Information Need
SAF partitions the amount of modeling work for e.g. a whole system architecture into smaller parts, which each deliver value for [stakeholders of the architecture](faq.md#stakeholders) by satisfying their information needs.

### Viewpoints satisfying Information Needs
These smaller parts are called [viewpoints](faq.md#viewpoints). They each serve a certain purpose, address stakeholders' [concerns](faq.md#concerns) by presenting stakeholders with a subset of the whole model. 

### Viewpoints used to plan and partition work
This allows to partition and plan the work on the MBSE effort according to the problem at hand and helps to focus on the most important parts of the work. An MBSE approach can be planned by defining which viewpoints must be worked on in which phase of the MBSE effort, and it also could prioritize work or define different depths of elaboration for the viewpoints to work on.

Because of this, SAF helps to execute an MBSE effort by a plan which is backed by reasoning about the information need of stakeholders.

### Viewpoints guide modeling effort to deliver stakeholder value
The viewpoints specify which model elements shall be created in which kind of diagrams to serve the viewpoint's purpose and address the concerns of the stakeholders interested in the viewpoints. 

### SAF Viewpoint Grid
The SAF Viewpoints are organized as a Grid featuring [Domains](domains.md) as rows and [Aspects](aspects.md) as columns.
See the [SAF grid](../index.md#saf-grid)

### Domains follow engineering workflow
The [Domains](domains.md) are based on a typical engineering workflow. 
 * The [Architecture Management Domain](archfound.md) contains workflow overarching content such as Terms and Standards. 
 * The [Operational Domain](operational.md) addresses information need during the Business and Mission Analysis Process and Stakeholder Needs and Requirements Definition Process
 * The [Conceptual Domain](conceptual.md) addresses information needs during the System Requirements Definition Process (the conceptual System black box) and information needs during the Architecture Definition Process (the conceptual System Whitebox)
 * The [Physical Domain](physical.md) addresses information needs during the Design Definition Process (System Black Box and Whitebox on solution / design level)

### Aspects follow kinds of concerns
The [Aspects](aspects.md) are oriented by the kind of information needs, e.g. questions about structure are answered by viewpoints in the taxonomy and structure aspect. Typically similar kinds of questions need to be answered in multiple domains, hence the organisation of grid columns.

{% include grid.html %}


## Recursive Application of the Framework due to System decomposition
Typically, a system consists of subsystems in multiple [hierarchy or decomposition](faq.md#system-hierarchy) levels. 

The Conceptual and Physical Domains are applied recursively for systems and subsystems.

Since the Mission Analysis and Stakeholder Requirements definition Processes cover the whole system, they are typically executed with the top-level system scope. (These processes may require iterations when something new is learned, e.g. new stakeholders might be discovered during the selection of solutions for a subsystem, requiring the content of operational domain viewpoints to be updated)

The same applies to the Architecture Management Domain, it is also valid for all decomposition levels.

{: .todo }
here an image of the vee should be shown with decomposition levels and domains covering the whole vee and others repeated. we could also show a decomposition tree, and the dev workflow tree with the gates (scr, srr, pdr, cdr)

## Application to System of Systems
SAF describes systems; it provides no dedicated System-of-Systems (SoS) metamodel. An SoS adds the property that its constituent systems are independently developed and/or operated, with independent lifecycles; this is not a structural feature SAF models, so claims about SoS specifics must be handled in the method, not in the framework.

In practice, an SoS scenario is covered by applying SAF per constituent system and sharing overarching Operational Domain content: separate operational domain descriptions for each system, while sharing common elements.

The MBSE work on systems of systems could share a common model supporting a concept of operations (ConOps), in a common model library, and have individual operational domain descriptions supporting the ConOps of the individual systems.

Which approach to choose depends on the SoS scenario: how tightly the participating organizations cooperate, and how many stakeholders need a shared view of the SoS. Strong cooperation and many shared concerns argue for a common model library with shared ConOps; loosely coupled constituent systems argue for independent SAF applications with only shared Operational Domain elements.

## Typical Engineering Workflow

{: .todo }
here an image of the Vee should be placed with domains showing where on the vee, or a workflow with the gates. a detail view should show flow through the viewpoints, perhaps with key concerns they address.
This is complex. details must go to multiple sub pages, possibly organized by the SE process phases of the INCOSE SE Handbook. There are also different usage scenarios of SAF
