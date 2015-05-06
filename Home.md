Welcome to the foragus wiki!

Foragus automatically generates taxonomic checklists (or collections) for provided EOL taxon ids. For background and discussion related to this tool, please see https://github.com/jhpoelen/eol-globi-data/issues/80 .

## How to use Foragus?
While foragus can be used as a commandline tool, probably the easiest way to use Foragus is to:

1. [open an issue](http://github.com/jhpoelen/foragus/issues/new) requesting permission to get write permissions 
1. login to github and go to [the eol taxon list](https://github.com/jhpoelen/foragus/blob/master/src/test/resources/popular_eol_page_ids.csv) and click ```edit``` to starting changing or updating the list. 
1. once you are done editing, click on ```commit changes``` to save the changes
1. now, an automated process is started on http://travis-ci.org/jhpoelen/foragus 
1. once the build is complete, inspect the end of the log file to find something like ```download_url: https://globi-travis.s3.amazonaws.com/jhpoelen/foragus/35/35.1/target/collections.zip```
1. download the collections archive and use however appropriate. 

(*future*) once the EOL collections write API is available, we are hoping to publish/update the checklists (or collections) straight into EOL.

Note, if you simply want to regenerate the list, without making any changes, visit http://travis-ci.org/jhpoelen/foragus and login with your github credential (after getting access to foragus). Now, find the latest build and click "rebuild" to regenerate the archives.

## Questions?
Please [open an issue](http://github.com/jhpoelen/foragus/issues/new) if you have any questions.
