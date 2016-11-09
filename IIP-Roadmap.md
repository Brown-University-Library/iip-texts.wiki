# Roadmap

Starting in November 2016 IIP is moving into a phase of more intense development, focussing primarily on rewriting the search results interface, integrating the static pages with the dynamic search portion of the site, and providing editing infrastructure that will make it easier to generate Epidoc files that are self contained, and therefore archival.  

## User story 1: Editing Static Pages
As researchers who maintain this site, the PI and his graduate students/postdocs want to be able to easily edit the static "About" pages on the site. 

* They are able to edit in md.
* They would like to add new pages if necessary.
* They can link new pages in by creating links in the text.
* If they need a page added as a menu item, this would have to be done in the django web interface.

## User Story 2: Viewing Search results
As users of this site (mostly people who read Hebrew, Greek and Latin), I would like to have a cleaner experience when presented with a list of search results. 

* The formatting of the results, especially of the transcribed text should be accurate. 
* The user should see a single list of search results. 
* The search results page should have a visible URL that can be used to recreate the search.

## User Story 3: Editing and uploading IIP inscriptions
As the encoding  manager for IIP, I need to be able to manage finished work in a version control system and trigger indexing for new and old inscriptions

* The version control system needs to be easy to access for contributors who are at Brown and also outside.
* There should be a script that indexes new inscriptions
* There should be a trigger that re-indexes edited inscriptions and doesn't change their proofreading status.
* As the proofreader for IIP, I need to be able to see which inscriptions need proofreading, then change to "Approved" or "Needs Work" as appropriate. 

## User Story 4: Archiving IIP inscriptions
A