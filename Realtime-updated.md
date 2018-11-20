# Pusher

## Docs

* https://pusher.com/docs/ios_quick_start
* https://pusher.com/docs/android_quick_start

## Find channel name

To subscribe to a channel you will need to build the name. Find the `channelId` for the current active user and build the channel as follows.

eg `{user.channelId}_{type}`

## Existing channels and events
## Channel Group
Contains all group events. Id should relate to Group.
eg `xxxxxxxxxxxxxxxxx_group`

*Events:*
* `created` triggered when group created
* `memberadded` triggered when group member added
* `acceptgroupinvite` triggered when accept group invite
* `updated` triggered when group updated
* `invitedexistingmember` triggered when group invited existing member
* `removed` triggered when group removed
* `memberleft` triggered when group member left


### Channel User
Contains all user events. Id should relate to User.
eg `xxxxxxxxxxxxxxxxx_user`

*Events:*
* `updated` triggered when user updated
* `bankdetailremoved` triggered when user bank detail removed
* `bankdetailupdateorcreated` triggered when user bank detail update or created
* `cardremoved` triggered when user card removed
* `invitecreated` triggered when user invite created
* `pushtokenwasset` triggered when user push token was set
* `signedup` triggered when user signed up


### Channel UserActivity
Contains all user activity events. Id should relate to UserActivity.
eg `xxxxxxxxxxxxxxxxx_useractivity`

*Events:*
* `created` triggered when user activity created


### Channel TransactionRecord
Contains all transaction record events. Id should relate to TransactionRecord.
eg `xxxxxxxxxxxxxxxxx_transactionrecord`

*Events:*
* `created` triggered when transaction record created
* `updated` triggered when transaction record updated
* `removed` triggered when transaction record removed
