# Structure of the lessons 

The lessons of Ranke.2 are of two types: lessons with components and assignments, one the one hand; and tutorials, on the other hand. The former deal with a type of historical source and propose assignments that help the users apply the principles of digital source criticism to the given type of source. The latter are how-to guides allowing the users to acquire the technical skills that could be useful to them while working with certain assignments. The tutorials are partly heirs of a certain type of teaching aids that were proposed in the first phase of Ranke.2 (in form of PDF documents). Technically they belong to the `layout` unit where they represent the `layout-type` - the aim of this change being to have the tutorials displayed as HTML pages. 

This page offers information about the structure of the components stored in the folder `/_units/`. Relevant information about the `assignments` is already available on [this page](https://github.com/C2DH/ranketwo/wiki/Structure-of-assignment/). The current page was created as a complement but also because the components are now also the base for creating the tutorials and this resulted to certain changes in the yaml metadata scheme. The scheme is presented in detail below. 

## Folders and files organization for lessons

The files of the lessons are markdown files (`.md` extension). There are two types of lessons: 
* lessons with assignments `layout: unit`
* tutorials or technical guides `layout: unit`, `layout-type: tutorial`
(see for more details the yaml [metadata scheme](#metadata-scheme) below. 

The lessons are found in two folders: 
* `ranketwo/_units`
* `ranketwo/_assignments`

The folder `_units` contains: 
* three Markdown files of each lesson named after its slug: `SLUG-OF-THE-LESSON.md` and specifying the language (see below)
* a folder for each lesson named after its slug: `SLUG-OF-THE-LESSON`

The Markdown file of each lesson named after its slug contains basically the yaml metadata of the lesson and a very short abstract (the one that is displayed under the title of the lesson on the lesson's page). There are actually three files of this type for each lesson, and this is obligatory. Each file corresponds to one of the three languages the lessons are available: English, French, German. The language is stated in the slug: `SLUG-OF-THE-LESSON.md` or `SLUG-OF-THE-LESSON.en.md` for the English version; `SLUG-OF-THE-LESSON.fr.md` for the French version; and `SLUG-OF-THE-LESSON.de.md` for the German version. It is obligatory to create all three files when a lesson comes in, even if it is not tr     

The folder of each lesson named after its slug contains two types of Markdown files files for each lesson, and each file exists in three languages (the language is specified in the slug of the lesson). 
* Markdown file with the metadata of the video animation, three files, one for each language the lessons are available at. Example of a lesson file in English: `_units/archival-digital-turn/clip.en.md`
* Markdown file with the metadata of the introduction of the lesson, three files, one for each language the lessons are available at. Example of a lesson file in French; `_units/archival-digital-turn/introduction.fr.md`



 these units have a main `component` st

## Naming convention

## Metadata schemes for lesson components (including tutorials) 

### 
Metadata of lesson in _units/lesson-slug.md

```
layout: unit
layout-type: tutorial [if not tutorial, then no layout-type field necessary in the metadata]
lang: en [one of: en OR fr OR de]
unit_id: here-lesson-slug [for ex. guide-collecting-tweets-netlytic]
link: /u/here-lesson-slug/ [same for all three language files]
permalink: /u/here-lesson-slug/ [add language prefix for fr and de, for ex. /de/u/guide-collecting-tweets-netlytic/] 
title: Lesson title here [for ex. A guide to collecting tweets with Netlytic]
~~requirements~~ 
~~learning outcomes: [list of sentences]~~
tags:
authors:
  - author-slug [must exist in _data/people.yaml, for ex. frederic-clavert]
editors: 
  - editor-slug [must must exist in _data/people.yaml] 
publication_date: YYYY-MM-DD
translation_date: YYYY-MM-DD
toc: [one of values: on OR off]
mediatypes: 
  - id-mediatype [must exist in _data/tags.yaml, for ex. web-social-media]
research-phase: heuristics [one value - must exist in _data/research-phase.yaml]
activity: web-scraping [maximum two values - must exist in _data/activities.md]
cover:
  url: link-towards-avatar-image-of-the-lesson [The link can either be a web url OR point to the /assets/images/ folder for ex. /assets/images/guide-collecting-tweets-netlytic/guide-netlytic-avatar.jpg)
```

### Metadata scheme of introduction of lesson 
In `_units/[lesson-slug].[langcode].md`, for example `_units/archival-digital-turn/introduction.fr.md`
 
```
title: Introduction
type: introduction
parent: archival-digital-turn
lang: fr
link: /u/archival-digital-turn/
```

### Metadata scheme of clip of lesson 
In  `_units/[lesson-slug]/clip.[langcode].md`, for example `_units/archival-digital-turn/clip.en.md`

```
title: "Animation: From archival to digital turn"
type: clip
lang: en
parent: archival-digital-turn
iframe: archival-to-digital-turn
```

## Metadata scheme for assignment component

```
layout: assignment
unit: lesson-slug 
lang: langcode (one of: en, fr, de)
title: "Title of the lesson"
cover:
tags:
requirements: 
learning outcomes:
  - [A short phrase explaining the learning outcome]
documents:
  - document-slug
order: 1 (defines the order of display of the assignment)
outcomes: [see with FredReis: why repeat the outcome?]
 - Learning about the relationship between reproduction technology and reuse of material in the analogue era
 - Learning to consult the Internet Archive
 - Learning how digital technology and the web influence knowledge about an artist/photographer 
```