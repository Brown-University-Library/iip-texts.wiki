## Overview
For 10 weeks in summer 2017, there will be 5 iUTRA students working on various aspects of IIP. One important part of their work to begin with will be to implement new IIP features that are delineated in Elaine Froelich's wireframes. This is not completely designed, but may be used to identify new features and interactions.

It seems easiest and most effective to continue to work in Django, although we will create a new, clean install for the student work. 

## New Features
* Map search view (map and interface)
* Blog/news
* Stories
* Inscription of the day
* Social links
* Commenting feature 

## Preparation for Summer Work

1. clean up current code base, getting rid of old cruft (not necessary for student work, but should be done and will contribute to the cleaner files we want them to work on)

2. Make new, clean repo that focusses on viewing IIP data. We will continue handle admin things in the current repo, such as proofreading and re-indexing, for now. However we don’t want to copy those) 

2a. Carlos/Joseph modify API so it will permit cross site linking. This will allow the student site to use the live index or provide copy of frozen index.

2b. Create and document a new dev environment for students

3. Decide which server the live code should be on. One suggestions is the CDS server (pcdscit.services.brown.edu) which is not behind a firewall and is not a library dev/prod server. This might make it easier for students to handle frequent pull requests. EM needs to mail Joe M. and Jean R. to ask about the server

4. Workflow: Ideally the students will develop locally. Need to determine who handles pull requests (Birkin? Carlos in June?) touch base with Jean to make sure she is ok with workflow.

## Starting Work
Ask students to make static pages using current API, and to implement some of the new interface features. This will let them get familiar with the API and also to test out some of the design features. The wireframes are not intended to be final specifications, so there may be some experimentation involved.

## To Do
check where indexing happens, make sure that indexing xsl is part of resources dir on git. It should be. EM test
