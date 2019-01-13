This page details in human-readable language the Peritext model. A machine-readable equivalent can be found [on this repository, formatted according to JSON-schema specification](https://github.com/peritext/peritext-schemas/blob/master/production.json).

Concepts and objects
--------------------

## `Production`

#### Definition

A peritext `production` gathers the contents associated with a specific editiorial project conducted with the peritext ecosystem.

#### Composition

A `production` object _must_ be represented by :

*   a `metadata` object describing global properties of the production:
    *   a `title`
    *   a `subtitle`
    *   a list of `authors` which are a list of structured object containing a first name, a family name, a role (in the production making), and an affiliation
    *   an `abstract` to be used for indexation and display
*   a dictionary of `sections` (see below)
*   a native `order of sections` describing an ordered list of sections as represented for the section (note: this order can be altered at the level of a specific edition)
*   a dictionary of `resources` (see below)
*   a dictionary of `contextualizers` (see below)
*   a dictionary of `contextualizations` (see below)
*   a dictionary of `editions` (see below)

## `Section`

#### Definition

A `section` is a discrete and meaningful group of contents to be used in a `production`. Depending on editorial projects types, it can relate to a chapter, a part, a subsection, … they gather section-specific metadata, and a series of content objects.

#### Composition

A `section` object _must_ be represented by:

* a `metadata` object constituted of:
    *   a `title`
    *   a `subtitle`
    *   a list of `authors` which are a list of structured object containing a first name, a family name, a role (in the production making), and an affiliation
*   a `contents` object representing the main contents of the section
*   a `dictionary of note objects`, which _must_ provide a contents object and _may_  provide a specific note order to be displayed by outputs
*   a `notes order` array, specifying in which order notes should be displayed

## `Resource`

#### Definition

A `resource` represents a content object referring to an external element to be displayed in a `production`’s `editions`. It can describe such things as images or videos, tables, web resources, code, or glossary-related elements.

#### Composition

A `resource` _must_ be represented by :

*   a `metadata` object constituted of :
    *   a `title`
    *   a `description`
    *   a `source` referring to the provenance of the resource
    *   a `publication date`
    *   a list of `authors` which are a list of structured object containing a first name, a family name, a role (in the production making), and an affiliation
*   a `data` object representing the data of the resource, depending on resource type. Rich/heavy data properties (such as images data) _may_  refer to assets objects (see below)

## `Contextualizer`

#### Definition

A `contextualizer` is a set of parameters that describes how a `resource` should be represented in a `production`’s `editions`.

#### Composition

A `contextualizer`:

* _must_ be represented by a `type` property, which describes the type of form that should be given to contextualizations using it to contextualize a resource.
* _may_  be represented by a `parameters` property, exposing fields that depend on the `contextualizer` type.

#### Examples

A “video” `contextualizer` used to contextualize a “video” `resource` is represented by :

*   a “video” `type`
*   a `parameters` object describing whether the contextualized video should by muted, expose controls for seeking inside the video, …

A “vega lite” `contextualizer` used to contextualize a “table” `resource` is represented by:

*   a “vega-lite” `type`
*   a `parameters` object describing the vega-lite specification to use in order to display the table as a data visualization

## `Contextualization`

#### Definition

A `contextualization` is an object which describes the contextualization of a `resource` at a specific point of `contents` according to a specific `contextualizer`.

#### Composition

A `contextualization` _must_ be represented by :

*   a `contextualizer id` which points to a specific contextualizer to use to perform the contextualization
*   a `resource id` which point to a specific resource to contextualizer
*   a `section id` pointing to the section id pointed by the contextualization (this is a redundant/conveniance property used for making contextualization-related computational operations more effective)

A contextualization _may_  also be represented by :

*   a specific `title`
*   a specific `legend`
*   a `visibility` dictionnary, describing for which types of editions the contextualization should be visible (e.g. ['screened', 'paged'])

#### Examples

A “vega lite” `contextualization` used to contextualize a “table” `resource` would :

*   use a “vega-lite” `contextualizer` to know how to represent the table data as a visualization
*   target a specific `section` to inform where to put the visualization
*   provide a specific `title` and `legend` to display for this specific contextualization
*  indicate `visibility` settings to decide whether to show this contextualization in all edition types or just selected types

## `Edition`

#### Definition

An `edition` is a specific contextualization of a `production` to be used to produce publications in the form of files, websites, or publication instructions.

#### Composition

An `edition` _must_ be represented by :

*   a `metadata` object which provides:
    *   a `type` specifying the target support of the edition (e.g. “screened”, “paged”)
    *   a `title` allowing to identify the edition (e.g. “print version A”)
    *   a `description` allowing to document and annotate the edition
    *   a `template id` specifying which rendering template should be used to shape the edition
*   a `data` object which:
    *   _must_ provide a `plan` property which describes the composition of the contents of the edition, depending on the template used by the edition (examples of plan items : front cover, sections contents, back cover, colophon,...)
    *   _must_ provide a `citation style` object to be used for bibliographic references, containing data formatted in `XML` format
    *   _must_ provide a `citation locale` object to be used for bibliographic references, containing data formatted in `CSL` format
    *   _must_ provide a `style` object which provides production CSS rules to apply to the edition, and specifies if production-specific CSS rules should be added to template's default style or replace them
    *   _may_  provide a `template options` object which describe template-specific settings for the edition
    *   _may_  provide a `publication title` to substitute to the production title if the edition’s title should be different from the production’s title
    *   _may_  provide a `publication subtitle` to substitute to the production subtitle if the edition’s subtitle should be different from the production’s subtitle
    *   _may_  provide a `bibliographic type` to be used for populating the metadata of the edition

## `Asset`

#### Definition

An `asset` is the representation of a primitive dataset used by one or several `resources`. `Assets` are separated from `resources` (instead of being nested inside them) in order to allow batch operations during bundling or preparation for producing `editions` outputs (e.g. writing all assets data in separated output files).

#### Composition

An `asset` _must_ be represented by :

*   a `filename` property which indicates the original filename from which the data was extracted
*   a `mimetype` property which indicates the media type of the asset

An asset _may_  include :

*   a `data` property which contains a serialized representation of the data (e.g. for an image, the base64-encoded raw data of the image)

#### Examples

Assets _may_  refer to image data (data would possibly be stored as a bas64-encoded string) or table data (data would possibly be stored as a JSON array).

## `Contents`

#### Definition

`Contents` objects are representation of contents formatted according to an annotation paradigm, as specified for the [draft-js](https://draftjs.org/) technology.

#### Composition

A `contents` object is constituted of :

*   a `blocks` property, which describes the contents as a series of blocks which can be paragraph, titles, … or specific objects called atomic blocks
*   an `entityMap` dictionary, which documents the complex objects referenced inside the contents

A block object is constituted of :

*   a `text` string of characters
*   a `type` describing whether the bloc is a paragraph, a title, a rich element,...
*   a series of `style annotations`, specifying which parts of the texts have specific inline styles and what these styles should be
*   a series of `entity annotations`, specifying parts of the texts which related to rich objects.

An entity dictionnary item _may_  refer to `contextualizations` (e.g. bibliographic reference), note pointers, or section pointers (internal links to other sections).

Please refer to [draft-js rawContent specification](https://draftjs.org/docs/api-reference-data-conversion) for more informations.

Relations between objects
-------------------------

![Peritext schema relations diagram](https://github.com/peritext/peritext-schemas/blob/master/peritext-schema-relations.png)

Formalization of the model in a data format
-------------------------------------------

In this repository, Peritext schema is formalized thanks to [JSON-schema](https://json-schema.org/) formalization. JSON-schema is produced by the [Internet Engineering Task Force](https://www.ietf.org/), and is on its path to standardization.

Another implementation through an XML-friendly formalization _may_  be envisaged in the future.