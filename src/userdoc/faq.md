---
title: FAQ
layout: default
nav_order: 70
---
# Frequently Asked Questions
## Viewpoints
**What are Viewpoints?** 
The information handled in Systems Engineering is a complex graph of interrelated elements. Systems engineers need to capture, analyse and communicate subsets of this information landscape in various situations in the engineering workflow with various **stakeholders**.

The elements and relationships don't change if they are captured in models - MBSE does not make the situation less complex, but allows managing the existing complexity better.

**Viewpoints** are a means to cut down the complexity - they allow to define a cut-set of the information landscape represented in a model, in order to answer well-defined information needs (called **concerns**) for defined **stakeholders**.

In SAF, "Viewpoint" is used in the sense of the **architecture viewpoint** of ISO/IEC/IEEE 42010. A viewpoint specifies the conventions, the kinds of model elements and the interpretation according to which a **view** is constructed and read; a view conforms to its governing viewpoint the way a design conforms to its requirements specification. The shorter term is deliberate: within SAF it always denotes the 42010 concept, never a casual direction or angle of viewing.

*The Viewpoint Concept is laid out in ISO 42010*

See the [SAF Viewpoint documentation](viewpoints.md).

## Stakeholders
**What are Stakeholders?** 
There are two classes of Stakeholders in SAF: **System Stakeholders** and **Architecture Stakeholders**. **System Stakeholders** are the subject of system modeling and formulate needs that should be satisfied by the system of interest.
**Architecture Stakeholders** formulate information needs (**concerns**) that must be answered by the Framework's **Viewpoints**.

See the [SAF Stakeholder documentation](stakeholders.md).

*The Stakeholder concept is laid out in ISO 42010*

## Concerns
**What are Concerns?** 
The information needs of stakeholders are called concerns. In SAF, the relationship of a concern to a stakeholder is amended by a rationale, describing the reason for the information need.
This allows multiple stakeholders to have the same concern for different reasons. The reasoning provides valuable information, e.g. to support the decision why a viewpoint is needed. 

Each Stakeholder of a system - customer, user, project manager, coder, analyst, tester, and so on - has specific information needs about different characteristics of the system.

For example, the user has specific concerns about which interactions he or she has with the system; the customer has a concern whether and how the operational capabilities are supported by the system.

The stakeholders' concerns are specific to the lifecycle project phase, e.g., at a PDR, subsystem owners have the information need which system functions are delegated to their subsystems, while at a CDR they would need to know about the interface designs of other adjacent subsystems.

See the [SAF concern documentation](concerns.html).

*The Concern concept is laid out in ISO 42010*

## Domains
**What are Domains?**
The rows of the [SAF grid](../index.md#saf-grid) are called domains. They organize the viewpoints in a way that typical engineering workflows follow the viewpoints in one domain, then continue to the next domain. 

See the [SAF domain Documentation](domains.md)

*The Domain concept implements the Stakeholder Perspective laid out in ISO 42010*

## Aspects
**What are Aspects?**

The columns of the [SAF grid](../index.md#saf-grid) are called aspects. They organize the viewpoints by the kind of information need of stakeholders, typically similar diagram kinds appear together in the same aspect, and typically the same information need appears in multiple domains. 

See the [SAF aspect Documentation](aspects.md)

*The Aspect concept is laid out in ISO 42010*

## Grid
**What is the Grid?** 

The Grid of a Framework is a means to organize and structure the Viewpoints of a Framework. It is like a tool-wall in a well organized workshop. Every tool has its place and is easily accessible.

See the [SAF grid](../index.md#saf-grid)

## Conceptual and Physical Domains
**What is the difference between the Conceptual and the Physical Domain?**

The distinction between "Conceptual" and "Physical" in SAF marks an engineering perspective, not the material nature of a system:

* **Conceptual** content specifies *what the system shall be*: functions, behavior, structure and qualities, independent of how they will be built. A Conceptual System is a specification for an implementation.
* **Physical** content describes *the realization*: the chosen solution - the product breakdown, hardware, software, human operators, and their interfaces - as it will be built, bought or operated.

"Physical" therefore does **not** mean "made of matter". A purely software-intensive realization is still described in the Physical Domain, because that domain carries the realization perspective. The same holds for the context elements (e.g., a Conceptual User or a Physical User): they are the specification and the realization, respectively, of a context participant.

This specification / realization perspective is also why SAF keeps concept pairs (e.g., Conceptual System and Physical System, Conceptual Exchange Type and Physical Exchange Type) instead of a single element: the two ends answer different stakeholder concerns at different points of the engineering workflow.

## System Hierarchy
**What is a System Hierarchy or System Decomposition?**

A System Hierarchy (or a System Decomposition) is the result of partitioning a system into subsystems.
The concept of decomposition is not restricted to structure, e.g., also functions can be decomposed into subfunctions.

This is not to be confused with the term "Abstraction Level".

## Abstraction
**What is an Abstraction or Abstraction Level?**

*An abstraction is a general idea rather than one relating to a particular object, person, or situation* [^1]

An example of an abstraction is the difference between a concept and the solution. 

Architecture description content is usually separated into different abstraction levels.
The SAF Conceptual Domain and the SAF Physical Domain are on different abstraction levels - the Conceptual Domain deals with concepts (what the system shall do), and the Physical Domain covers the solution (how it is realized).

Abstraction has nothing to do with breaking down whole things into smaller parts - that would be decomposition.

[^1]:Collins Dictionary
