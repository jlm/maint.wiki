# History
## v1.0
Version 1.0 includes importing and exporting the 802 Excel maintenance database files.  The main display is centred around a list of maintenance items. Clicking the "Show" button for an item displays the item's details such as which standard and clause it applies to and its current status.  The item's history is displayed below, with an entry for each meeting at which the item was discussed.

Administrators can log in and are then able to create, edit and delete items and update the minutes for each item.

This was the first version to be publicly released supporting the 802.1 maintenance database.  Deployment was via Capistrano to a dedicated VM and the Rails app was hosted behind an Nginx front-end.

## v1.1
Version 1.1 is primarily a bug-fix release. The only significant new feature is the ability to filter open items such that items in the "Balloting" state are excluded.  The resulting set of items is a good start for a maintenance meeting agenda.

The deployment model was changed to support Docker.  This was managed first using Tutum, and then Docker Cloud when that was released.  Deployment is massively simpler using this method.

## v1.2
Version 1.2 incorporates the text of the maintenance request item into the database, instead of simply linking to it as a static PDF file.  An external Ruby program parses the maintenance database e-mail archive and creates maintenance database items and requests from the maintenance request form embedded in the e-mail message.  This allows new maintenance items to be automatically incorporated into the database.

# Future releases
What features would you like to see in the tool in future?  Some ideas are:
* Linking to the web pages documenting the development of a standard and its revisions
* Extension into a wider system for managing 802 projects
* Watch lists and email updates (unlikely to be developed by the original author)
