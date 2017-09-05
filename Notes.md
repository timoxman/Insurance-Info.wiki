

* Look like text messages, store message, type of message, who when. Cant edit. (versioning)
Filter to show notes of client, quote, both. push to portal.
- text added (viewed on all polices) store text, who entered when, starred notes. (appear first) push to portal?

Note Table
* NoteID
* Version - increments by one each time it's edited. (historic versions of notes saved)
* Note - large text field
* EntityAttachedTo - code - eg. Client, Policy, Quote etc.
* EnitiyID
* PushToPortal - Y/N - is it available to be seen externally on portal. Default to no.
* Importance - 1..5 - if 5 different behavior (5 = Stared notes)
* CreatedBy - UserID
* CreatedDate  Date/Time
* Deleted - Y/N - logically deletes note.