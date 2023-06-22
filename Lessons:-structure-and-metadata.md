# Structure of the lessons 

The lessons of Ranke.2 are of two types: lessons with components and assignments, one the one hand; and tutorials, on the other hand. The former deal with a type of historical source and propose assignments that help the users apply the principles of digital source criticism to the given type of source. The latter are how-to guides allowing the users to acquire the technical skills that could be useful to them while working with certain assignments. The tutorials are partly heirs of a certain type of teaching aids that were proposed in the first phase of Ranke.2 (in form of PDF documents). Technically they belong to the `layout` unit where they represent the `layout-type` - the aim of this change being to have the tutorials displayed as HTML pages. 

This page offers information about the structure of the components stored in the folder `/_units/`. Relevant information about the `assignments` is already available on [this page](https://github.com/C2DH/ranketwo/wiki/Structure-of-assignment/). The current page was created as a complement but also because the components are now also the base for creating the tutorials and this resulted to certain changes in the yaml metadata scheme. The scheme is presented in detail below. 

## Folders and files organization for lessons

The files of the lessons are markdown files (`.md` extension). Whether lessons with assignments or tutorials, these units have a main `component` st

## Naming convention

## Metadata scheme for lesson components (including tutorials) 

Yaml metadata in _units/lesson-slug.md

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
mediatype: id-source-type [one value - must exist in _data/tags.yaml] <!-- à noter ici: le field yaml est mediatype, l'explication utilise le terme source type, et le fichier s'appelle tags => cela fait beaucoup de termes différents pour la même chose, peut générer de la confusion? --> 
research-phase: heuristics [one value - must exist in _data/research-phase.yaml]
activity: web-scraping [maximum two values - must exist in _data/activities.md]
cover:
  url: link-towards-avatar-image-of-the-lesson [The link can either be a web url OR point to the /assets/images/ folder for ex. /assets/images/guide-collecting-tweets-netlytic/guide-netlytic-avatar.jpg)
```

