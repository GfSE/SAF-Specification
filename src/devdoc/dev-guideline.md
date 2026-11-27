---

parent: Developer Documentation  
title: Development Guideline  
layout: default  
nav\_order: 20

---

# SAF Developement Guideline

For details on how to model, please refer to the [metamodeling guide](metamodel-guideline/modelguideline.md).

## Mastership of Truth

Most content of the SAF specification is developed using a Model. Most of the files in this repository are generated from this Model. So the best way to apply a change is to change the Model and generate again. We use Magic Draw to maintain the Model.

## Core Elements to know

The main elements to understand and to know are Stakeholders, Concerns, Rationale, Viewpoints and Concepts. See [Core Concepts](./devdoc.md#core-concepts) about their definition and relationships.

## Viewpoint Development

The main questions to be asked when developing a viewpoint should be:

1.  who cares ?
2.  why ?
3.  what information does she/he need ?
4.  in which way is this information related to other concepts in the framework ?
5.  how is this information presented to adress the need ?

The first two questions result in the Elaboration of Stakeholders, their Concerns and the Rationale:

*   Who needs / produces a certain information, and why is this important to the stakeholder.

The next two Question leads to the development of concepts, abstracting the information. New concepts shall be aligned with the existing concepts, and linked, as appropriate according to viewpoints concerns.

The last Question leads to the selection of appropriate diagrams/tables.

The decisions taken in viewpoint development should be such, that the viewpoint under development should "fit into the framework well".

## Profile Development

To foster the development of profiles for various SysML Tools, we export also a [stereotype json file](https://github.com/GfSE/SAF-Specification/blob/main/src/_data/stereotypes.json) containing entries for each of the SAF Profiles stereotypes.

**Fields**

*   Name : Name of Stereotype
*   ID : Unique Identifier in the SAF Spec
*   Documentation : Documentation of Stereotype
*   Metaclass : What UML Metaclass the Stereotype extends
*   General : Inheritance from other Stereotypes if applicable

**Example of  JSON File:**  

```
[
{
"Name" : "SAF_ConceptualEnvironment",
"ID" : "_19_0_2_26f0132_1562313107961_803548_148677",
"Documentation" : "Specification of the natural or built surroundings with which the SOI exchanges energy, matter or information across its boundary in a defined System Context. E.g., air, dirt, sun, road. Concept for a Physical Environment (concepting).

Implementation of SAF Concept Conceptual Environment",
"MetaClass" : [ "Class" ],
"General" : [ "Block", "SAF_AbstractItem" ]
}, {
"Name" : "SAF_ConceptualExchangeType",
"ID" : "_19_0_3_26f0132_1614938958203_459716_5653",
"Documentation" : "Specification for any type of conceptual item (energy, material, information, etc.) to be exchanged on Conceptual (Functional Architecture and Logical Architecture) Level. The Conceptual Exchange Type is agnostic to any realization on Physical Level.

Implementation of SAF Concept Conceptual Exchange Type",
"MetaClass" : [ "Class", "DataType" ],
"General" : [ "SAF_AbstractItem", "Block", "ValueType" ]
}
]
```

### Stereotype Icons

The icons of stereotypes are in a specific folder. They should be used in profile implementations. See the [Icon Design Guide](icons/readme.md)