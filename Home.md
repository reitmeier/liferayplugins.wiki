# Welcome to the liferayplugins wiki!

## Mailbox Sync Plugin
Objective is
development of a liferay plugin portlet which syncs entries from external mailboxes 
* events into liferays calendar events database
* emails with attachments into WebContent database and Documents and Media Folders
* virus scanner integration e.g. ClamAV
* cluster support,
* contribution via Liferay Marketplace

Portlet functionalities:
* Administration for mailbox config values
* Administration for Tasks (e.g. vocabularies)
 + the sender  has to be a member of the permissionUserGroup
 +  in case the email is of event mimetype the calendarId is used to add the event
 +  in case the email includes attachments the documentFolder is used to store the documents
 +  in case the email includes a messagebody the webcontnetFolder is used to store a webContent
 +  the subject optionally includes a category from a vocabulary (#category#Title)
 +  webContent and documents are linked as related assets
 +  webContent and documents become tagged with the category
* Display of sync log history 

## further plugins planned in future ....
