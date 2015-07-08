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
 + the status has to be ACTIVE to be used for sync
 + one mailbox has to be referred
 + optionally a clamav server might be configured for checking attachments from within emails
 +  in case permissionUserGroup is defined the sender  has to be a member of the group matching the email-address
 +  in case calendarId is defined and the email is of event mimetype the event is added to respective calendar
 +  in case documentFolder is defined the email includes attachments the document gets stored there
 +  in case webcontentFolder is defined the email message body is stored as webContent there
 +  in case vocabulary is defined the subject might optionally include a category (#category#Title...) the assets are tagged with
 +  webContent and documents are linked as related assets
* Display of sync log history 

## further plugins planned in future ....
