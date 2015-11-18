# Phase 1

This is the rough outline of tasks for the online editor, there are more sub-tasks to be added; and more on other phases of development.

## Planning UI and its functionality to perform basic core operations

* functionality flow
* explore saving on browser/state machine/session (check how annotation is being done)
* [mockup of UI elements](https://projects.invisionapp.com/share/CT3BSFX3M#/screens)

## Initialise basic core operations

* load and save from local FS, load from URL (at this point a edit one simple item - label, for example - on the manifest to test save option)
* parse/split manifest (single sequence/one image per canvas)

## More core functionality

* display labels/metadata (using UI decisions/mockup)
* manifest editor - attribute/value pairs (label, description, thumbnail, viewing hint/direction, licensing, logo, related/seeAlso, others?)
* drag and drop options [(example)](https://github.com/bodleian/dmt/tree/master/ui-explorations/drag-n-drop)

## Start with sequences and canvases

Sequence:
* edit sequence specific metadata e.g. label, etc.
* create new sequence (using drag and drop)

Canvases:
* edit canvas specific metadata e.g. label, etc. (already on M2 roadmap)
* insert canvas
* delete canvas
* re-order canvases

## Remaining on the 'todo list' for 1st phase

Still on canvases:
* change canvas properties, e.g. aspect ratio/size
* change image on a canvas
* change orientation of image on canvas
* change label of a canvas
* change label/label sequence of multiple canvases (bulk actions e.g. if we re-order canvases, automatically relabel in order)

_Keep in mind authorisation/authentication (monitoring the OAUTH standard coming up for IIIF)_

