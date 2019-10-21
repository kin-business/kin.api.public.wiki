## Currently on development environment.

## 0.0.2.635  Auto invite invited members if they already accepted invites. (#464) 2019-10-21

*  Auto invite invited members if they already accepted invites. (#464)
*  Migrate transactions to SQL (#466)

## 0.0.2.618  Adding settlement across groups notifications (#445) 2019-10-07

*  Adding create group with members and a transaction (#445)
*  Adding graphql unified logging (#427)
*  Adding settlement across groups notifications (#434)
*  Adding standard for building friend (#442)
*  Change connection nudge email body and subject (#437)
*  Fix connection nudge email test. (#438)
*  Fix duplicate friends when group members have same userId. (#443)
*  Look up fromConnectionId in active groups when marking as paid with contact. (#439)
*  Use instigator as ByUser in both mark as paid activity feed events (#444)

## 0.0.2.601 Add global activity feed 2019-09-19

*  Add ActivityType to User Activity, deprecate EventType and Icon (#408)
*  Add comment created activity feed and send push notification (#407)
*  Add Flow to User Activity Event's parameters (#411)
*  Add noImage property to Welcome to Feed item (#421)
*  Adding a graphql call to get dynamic links. (#416)
*  Adding attached to id to the push notification meta data. (#410)
*  Adding changes to seen flag and correcting flow direction for settlements (#424)
*  Adding mark as seen call for activity feed (#412)
*  Adding update iac to use shared tfvars (#413)
*  Fix Adding new seen date field to maintain backwards compatibility (#420)
*  Fix ContainsMember to not throw exception when no split was specified. (#417)
*  Fix mark as seen not marking all activities (#419)
*  Move from kinapp.com to kin.me (#409)
*  Seen date should be date time not just date. (#418)
*  Update Activity Feeds according to Notifications doc (#415)

## 0.0.2.582  Adding reporting service  2019-09-04

*  Adding filter sns messages 
*  Adding reporting service
*  Update the auth call. It should return json object. 

## 0.0.2.568  Add commenting  2019-08-21 

*  Adding comment api #373
*  Adding engagement emails reports 
*  Bug - duplicate memberId when re-inviting member that has already left 
*  Bug - in app settlement fix no batch id flag.
*  Update to use simplified balances on the balance calculator.

## 0.0.2.543  Adding net settle. 2019-08-08

*  Adding android fallback link.
*  Adding cache loading on group create.
*  Adding net settlement in group 
*  Adding nudge connection 
*  Adding pay a connection across groups in app 
*  Adding user and group detail report 
*  Apply simplified balance from the source balances.

## 0.0.2.517  Added GroupBalanceSummary  2019-07-19

*  Added GroupBalanceSummary 
*  Added tests and updated calculations 
*  Adding #337 as user i would like to activity list text cleanup 
*  Adding ad hoc group names to be generated  
*  Adding auto accept ad hoc group invites on connection 
*  Adding connection on invitee when connection accepted. 
*  Adding connection reference for direct invite. 
*  Adding directed to the new web app 
*  Adding group type to group reference
*  Adding image to group member when they are activated. 
*  Adding image upload fix
*  Adding member status on the balance call 
*  Adding move to payments across groups 
*  Adding random image when the group is created.
*  Adding reserved_concurrent_executions till we resolve the mongo-db concurrency issue.
*  Adding update nuget packages 
*  Adding when date was sent as null set to valid date 
*  Adding when inviting existing user on kin they should be added to group automatically 
*  Adding zendesk auth endpoint 
*  Allow ad hoc groups to be displayed on dev.
*  Allow connection that have been merged to still use group invites. 
*  Allow date null on transaction record. 
*  Always sent the creater an activity feed item.
*  Bugs/fix issues around ad hoc groups 
*  Cleanup the first split when building name.
*  Cleanup the reference.
*  Fix card remove issue where token changed.
*  Fix card remove issue where token changed. 
*  Fix for empty properties.
*  Fix has HasReceivingAccount account to be populated on creating new ad hoc member. 
*  Fix logging appender after nuget update.
*  Fix short name test.
*  Fix the app origin settings.
*  Fix the embedded file issue.
*  Fix Total Balance Calculations 
*  Fix kin payment references 


## 0.0.2.464  Added Adhoc balances  2019-06-26

*  Added Adhoc balances 
*  Added check for invite used
*  Added connection defaults to user balance summary 
*  Adding activity feed lookup by friend 
*  Adding ad hoc transactions 
*  Adding balance call add tests and cleanup 
*  Adding connection invites feature 
*  Adding delta for groups 
*  Adding direct connection invites 
*  Adding direct connection invites requestedchanges 
*  Adding more information when viewing the invite that was sent 
*  Adding stop sending the real token for the card to the apps only send a id #88 
*  Adding unauthorized response on bad login - issue #262 
*  Fix for balances
*  Fix for invites 
*  Fix for user friend list builder not requiring group lookup.
*  Fix issue where the update date on ghosts are not displayed correctly using graphQL
*  Fix link to community.thekinapp.com to be help.thekinapp.com
*  Fix payments report 
*  Fix user activity feed 
*  Fix user reference names on connection 

## 0.0.2.432  Update to allow card add changes. 2019-06-13
*  Fix for account name required
*  Adding admin user balances 
*  Change slack channels again !
*  Merge branch 'master' of https://github.com/kin-business/kin.api
*  Fix slack logging channels.
*  Adding call userCardAddRefreshStatus. 
*  Hotfix for Connections when adding members. Requires further investigation
*  Hotfix for AccountHolder Names
*  Added Card Details 
*  Adding user balance across groups 
*  Lower casing image keys
*  Adding logging to remove image handler for transactions
*  Removed bad exception
*  Throwing new error in PeachAddCardCallbackHandler
*  Adding shopperResultUrl for peach register card requests.

## 0.0.2.412  Move push notifications, pusher and emails out of the API calls and into their own lambda 2019-05-29

*  Adding group member balance timestamp 
*  Adding slow command notifications report
*  Adding user invite index recommended by mongodb-cloud.
*  Adding index on syncId
*  Adding remove duplicate connection migration
*  Increase the default limit for queries.
*  Move push notifications, pusher and emails out of the API calls and into their own lambda 
*  Remove deprecated API calls.
*  Adding pre-built dynamic links 
*  Adding allow members to be merged from admin system 
*  Adding 404 result on failed images. Adding tests for failed results. 
*  Added User Agent and Format Exception to validation errors 

## 0.0.2.397  Adding transaction images and more reporting 2019-05-15

*  Fix: Truly active report
*  Enable error logging on API gateway.
*  Report: Adding user sessions report. 
*  Report: Adding report for users using push notifications. 
*  Report: Adding group summary report 
*  Report: Update first interaction report, adding group by type name to report. 
*  Report: Adding invited users to report.
*  Revert "Added AccountHolderName to system"
*  Adding image removal
*  Added expense image upload

## 0.0.2.351  Adding friends and user images  2019-04-29

* Adding `userFriends` call to App API for getting friends of the current user.
* Adding `groupAddMemberFromFriends` call to add a friend that has been invited in the past.
* Adding `userImageUpdate` call to remove a current user image.
* Adding api/users/{id}/image to upload a user image.
* Adding `userInvitesWaitingConfirmation` call to to get list of invites for recipient users. Use the publicId on the response to accept group member invites.
* Adding `declineGroupInvite` call. This allows a user to decline the group invite. If they do this it will no longer appear in their `userInvitesWaitingConfirmation` call.
* Adding session capture to determine user session duration and platform used.
* Account number validation added (only allowing 13 characters)


## 0.0.2.321  Fixed group image upload activity feed
* Group images and activity are not set when creating a group
* Welcome activity message when joining or creating a group


## 0.0.2.315  Fixed incorrect prod bucket name 2019-03-18
*  Resetting link if the group invite gets reset. 
*  Adding user information to the connection.
*  Added image upload
*  Adding first interaction report
*  Adding inviting people via a share link to group 
*  Adding campaign capability 

## 0.0.2.281  Upgrades for Admin System, Api Error Codes, Bugfixes  2019-03-06
*  Adding dashboard metrics
*  Validate responsible member and all members with a split size greater than 0 
*  Adding warning message on known exceptions.
*  Adding ability to mark user as removed using the admin system. 
*  Adding daily summary report for groups. 
*  Adding daily summary report for users.
*  Adding daily summary report for kin system overview.
*  Adding daily summary report for dashboard summary.
*  Added google auth for admin system.
*  Added error codes to known exceptions. 

## V0.0.2.238  Adding terraform  2019-02-20

*  Adding terraform deployment scripts
*  Fix production settings for peach. Fix the logging of status codes.
* Add `syncId` to the 'createTransactionRecord' and  'updateTransactionRecord' mutations. When sending this syncId, only the first mutation for this Id will be actioned.
*  Adding cors to the app API

## V0.0.2.226 Change group order and fix to email 2019-01-30

* Adding UI changes to email.
* Bug fix when users are removed or leave we should expire all invites.
* Add `transactions` onto the graphQl group specification to contain all transactions for that group.
* Add `myActivities` onto the graphQl group specification to contain all user activities for that group
* Change the group list sort order to have the latest updated item first.

## V0.0.2.213 Adding request for payment and bank details 2019-01-22

* Add mutation `groupRequestBankDetails`. This allows member to request bank details for payment.
* Add mutation `groupNudgeMember`. This allows member to be nudged for payment.
* Add activity metadata properties[`requestByMemberId`, `requestFromMemberId`, `requestAction`] for the `RequestPaymentCreated` activity.
* Add mutation `userUpdate`. This allows users to change their name.
* Add mutation `groupRemoveMember`. Allows a user to remove a member that is in a `NotInvited` or `Invited` state.
* Fix: Updated ErrorHandlingMiddleware to exclude FirebaseAuthMessages from log.

## V0.0.2.167 Adding push notifications 2018-12-10

* Add `IsNotificationEnabled` to member on group. This will be true if the user has set the group notification as enabled.
* Add mutation `groupMemberSetNotification`. Sending a `groupId` and the `isEnabled` flag will change the push status per member.
* Add mutation `setPushToken`. This will enable push notification for the user. Apps can just send expired as null.
* Add mutation `unSetPushToken`. This will remove the token for the user.
* Add list of tokens on user. See property `pushTokens`
* Add `currentMember` to group object. It returns the member for the requesting user.
* Marked `groupRemove` as depreciated. Please use `groupLeave`.
* Marked `isAllowedToBeRemoved` as depreciated. Please use `isAllowedToLeaveGroup`.
* Update `groupLeave`, user allowed to leave group if he is the last active member.
* Add on transaction there is now a property 'isLatestTransaction' with value true if it was the last transaction.

## V0.0.2.141 Adding activity feed and push 2018-11-12

* Add `userActivitiesRecent` query to get users activities.
* Add push notifications
* Add pusher channels. 
* Add 'channelId' on 'me'. 
* Fix Balance not displaying correctly when changed amount and added member.

## V0.0.2.117 Adding group leave and remove 2018-11-12

* Add `isAllowedToLeave`to group record to tell if the current user is allowed to leave this group.
* Add mutation `groupMemberLeave()` so that users can leave the group.
* Add `purpose` field to group.
* Add mutation `groupUpdate` to set and update purpose of the group.
* Add purpose field mutation `groupCreate` to set purpose of the group on create.
* Add mutation `groupRemove` to remove the group.
* Add field to group `isAllowedToBeRemoved` check if the current user is allowed to remove the group.
* Re-order members to have current user first then in alphabetical order.



## V0.0.2.102 Fixed group validation 2018-10-29

* Add _isExpired_ and _ExpiredReason_ to invite specification.
* Better validation around accepting invites.
* Better validation around groups.

## V0.0.2.94 Show isInAppSettlements  2018-10-19

* Add `isInAppSettlement` property to TransactionRecord.
* More validation around readonly TransactionRecords.


## V0.0.2.65 Adding card settlement stuff 2018-09-20

* Add eft call for card settlement
* Add `totalSettlement` to group summary

## V0.0.2.57 Add group images 2018-09-14

* Add `image` property to group. Image will be randomly selected for now on create.


## V0.0.2.57 Add group images 2018-09-14

* Add `image` property to group. Image will be randomly selected for now on create.


## V0.0.2.56 Bug fixes 2018-09-14

* Fix issue where members that are only in invited state was returning `object not set to instance of an object`
* Add `brand` to card.


## V0.0.2.49 Bug fixes 2018-09-13

* Allow group information from the invite.
* Fix bug where the total owed and owing just increased.

## V0.0.2.47 Card payments 2018-09-12

* Change transaction records. Ideas can be added without the split property.
* Change groups are now returned with last created first.

* Adding flag on group `hasTransactions` to indicate if there are any transactions (for onboarding empty states)
* Adding flag on group member `hasReceivingAccount` to indicate if the user has a receiving account setup.
* Add property on user for `cards`
* Add mutation to start peach add flow `userCardAddInitiate` (use the id with peach)
* Add mutation remove user card `userCardRemove` (use the token from user.card.token)
* Add query to get card add status after peach flow `userCardAddStatus`
* Add mutation to start peach payment flow `transactionRecordInitiateCardSettlement` (check the reponse params for the peachID)
* Add query to get peach settlement status after exiting peach flow `transactionRecordCardSettlementStatus`



## V0.0.1

* Initial release