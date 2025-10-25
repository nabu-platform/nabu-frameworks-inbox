Message types:

- specific notification: something happens, you want to notify everyone with a particular permission in a context that it happened. only people at the time of occurence should be notified
- global notification: you want to inform everyone the system is going down, regardless of when someone joins, you want to show the message and (crucially) after the downtime is done, no one should see the message
- tasks: cta to actually do something
- processes: information that something is ongoing outside of your control but that does impact you


# Timeline

It is created at a certain time with a certain start time.
It _can_ be created with a stop time immediately (if you know it) or it can be updated to stopped at a later time.

There are a number of additional date offsets:
- due: if a due duration is configured, the stopped is automatically filled in on that based on the started. As long as the stopped in the future, it is not considered stopped.
- expires: we calculate the recipients for a message, however they should "read" it before the expires. At that time it is irrelevant, it will remain in their feed but no longer be flagged as "unread"
	functionally it fills in the read date for a recipient, as long as the read is in the future however it is considered unread
- archived: we can precalculate an archival date or the user can archive proactively, this is when it will be removed from their feed.

# Special indexes

```sql
create index idx_inbox_message_coalesce_stopped on inbox_messages (coalesce(stopped, cast('2199-01-01' as date)));
create index idx_inbox_recipients_coalesce_archived on inbox_message_recipients (coalesce(archived, cast('2199-01-01' as date)));
create index idx_inbox_recipients_coalesce_read on inbox_message_recipients (coalesce(read, cast('2199-01-01' as date)));
```

# Goal

There are two different goals depending on how "smart" the frontend component is:

- we standardize inbox messages but assume a "smart" frontend component which can have a different visualisation for each type of inbox message, this solves things like:
	- link templates
	- icons
	- severity (it might time-based? based on the type? based on...)
	- specific buttons rather than redirects, e.g. "ok!"
- we standardize inbox messages to be able to plug into a "dumb" frontend component which just lists all messages and has no knowledge of the contents
	- we need solutions for the above things
	- link templates are a good one BUT they are still hard coupled to the frontend layout and do not contain "structural" data that can be used in for example a REST call

So while link templates were part of the original design, they only solve a small part. It is currently not needed so it is skipped for now.

## How long should it stay active

If someone should see a message but is not logged in for a year, it is (generally) not ideal to get a massive backlog of messages.
Some messages might be important enough though, eg regulatory changes.
Sometimes it is enough that only one person associated to the ownerid reads it, sometimes everyone has to read it.

## Who should see it

Some messages are only relevant to people present at the time of creation (present being for instance related to the owner). Some messages are relevant for everyone regardless of when they joined the particular owner.

# Types

## Global

Set the stopped to when you know it will no longer be relevant (e.g. downtime over) with an explicit timeout of P0D meaning no one should see it after it has been stopped.

# Recipient

You can use the recipient to send a targetted message. If not filled in, we do a permission check on the owner to see who should see it.
When a message is _stopped_, we calculate the permission and generate the recipients left (based on the read entries) that should still see it.