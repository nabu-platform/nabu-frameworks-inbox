Message types:

- specific notification: something happens, you want to notify everyone with a particular permission in a context that it happened. only people at the time of occurence should be notified
- global notification: you want to inform everyone the system is going down, regardless of when someone joins, you want to show the message and (crucially) after the downtime is done, no one should see the message
- tasks: cta to actually do something
- processes: information that something is ongoing outside of your control but that does impact you


# Timeline

## Archival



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