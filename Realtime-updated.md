# Pusher

## Docs

* https://pusher.com/docs/ios_quick_start
* https://pusher.com/docs/android_quick_start

## Find channel name

To subscribe to a channel you will need to build the name. Find the `channelId` for the current active user and build the channel as follows.

eg `{user.channelId}_{type}`

## Existing channels and events

### Group

Contains all updates that should update the group details.
eg `xxxxxxxxxxxxxxxxx_group`

Events
* 'groupupdated',
* 'groupmemberadded',
* 'acceptgroupinvite',
* 'groupupdated'

### User

Contains all updates that should update the group details.
eg `xxxxxxxxxxxxxxxxx_user`

Events
* 'groupupdated',
* 'groupmemberadded',
* 'acceptgroupinvite',
* 'groupupdated'





