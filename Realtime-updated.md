# Pusher

## Docs

* https://pusher.com/docs/ios_quick_start
* https://pusher.com/docs/android_quick_start

## Find channel name

To subscribe to a channel you will need to build the name. Find the `channelId` for the current active user and build the channel as follows.

eg `{user.channelId}_{type}`

## Existing channels and events
### Channel Group
Contains all group events. Id should relate to Group.
eg `xxxxxxxxxxxxxxxxx_group`

*Events:*
* `created` triggered when group created
* `memberadded` triggered when group member added
* `acceptgroupinvite` triggered when accept group invite
* `updated` triggered when group updated
* `memberupdated` triggered when group member updated
* `invitedexistingmember` triggered when group invited existing member
* `memberremoved` triggered when group member removed
* `resetlinkdone` triggered when group reset link done
* `membermerged` triggered when group member merged
* `memberleft` triggered when group member left
* `left` triggered when the current user leaves the group


### Channel User
Contains all user events. Id should relate to User.
eg `xxxxxxxxxxxxxxxxx_user`

*Events:*
* `updated` triggered when user updated
* `bankdetailremoved` triggered when user bank detail removed
* `bankdetailupdateorcreated` triggered when user bank detail update or created
* `cardremoved` triggered when user card removed
* `invitecreated` triggered when user invite created
* `connectionupdated` triggered when user connection updated
* `signedup` triggered when user signed up
* `activitymarkedasseen` triggered when user activity marked as seen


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
* `imageupdated` triggered when transaction record image updated
* `imagesremoved` triggered when transaction record images removed


### Channel Commenting
Contains all commenting events. Id should relate to Commenting.
eg `xxxxxxxxxxxxxxxxx_commenting`

*Events:*
* `commentcreated` triggered when comment created
* `commentupdated` triggered when comment updated
* `commentremoved` triggered when comment removed


### Activity feed types
* `AcceptGroupInvite` triggered when accept group invite
* `GroupCreated` triggered when group created
* `GroupInvitedExistingMember` triggered when group invited existing member
* `GroupMemberAdded` triggered when group member added
* `GroupUpdated` triggered when group updated
* `GroupMemberRemoved` triggered when group member removed
* `GroupMemberMerged` triggered when group member merged
* `GroupMemberUpdated` triggered when group member updated
* `GroupMemberLeft` triggered when group member left
* `UserSignedUp` triggered when user signed up
* `UserBankDetailUpdateOrCreated` triggered when user bank detail update or created
* `UserBankDetailRemoved` triggered when user bank detail removed
* `UserUpdated` triggered when user updated
* `UserInviteCreated` triggered when user invite created
* `UserCardRemoved` triggered when user card removed
* `TransactionRecordCreated` triggered when transaction record created
* `TransactionRecordUpdated` triggered when transaction record updated
* `TransactionRecordRemoved` triggered when transaction record removed
* `TransactionRecordImageUpdated` triggered when transaction record image updated
* `TransactionRecordImagesRemoved` triggered when transaction record images removed

