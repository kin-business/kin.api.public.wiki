# User invites

So I will try to explain. There are public ids and internal id for invitations. There are some technical reasons for this. The internal id that we use is only random(ISH) so I want to store them with this Id for lookup but I also want a public ID that is more random and will go to the customer.

With this in mind there are two ways to find the user invite after you made the call

## The longway.
* Call groupAddMember
* Capture id given on the UserConnectionCreateRequest command (actually irrelative which id you use because they are the same.
* Use that ID that was captured with userInviteById to get the record (note the byId). You can then use the public id on the invite record to be sent to the customer. The public id is the random guid and the one that is used when registering or joining a group. It is not the internal ID

## The shortcut.
* Call the groupAddMember
* Capture the correlationId
* Send invite with 'correlationId'. This is because I reuse the random correlationId to make the public ID. This shortcut allow the invite to be sent without having to make another call.
* The userInviteByPublicId call is when the invited customer is loaded and you as client want to check it the invite has been used and is still active.




https://www.websequencediagrams.com/
title How to invite member

Mobile->Kin.Api: Call "groupAddMember"
note right of Kin.Api: Create the public id to be used be invited customer.
note right of Kin.Api: Create internal id for reference by sending user
Kin.Api->Mobile: Return create result (as correlationId and internal-id as id)
note right of Mobile: The correlation Id matches the\npublicId so you dont need to make\nthe "userInviteById" call
Mobile->Kin.Api: Call "userInviteById" with the id from command result.
Kin.Api->Mobile: Return full invite details.
Mobile->Invited Member: Send link with public id