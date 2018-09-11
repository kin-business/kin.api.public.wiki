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


![Send invite](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgSG93IHRvIGludml0ZSBtZW1iZXIKCk1vYmlsZS0-S2luLkFwaTogQ2FsbCAiZ3JvdXBBZGRNACIFIgpub3RlIHJpZ2h0IG9mIAAjCnJlYXRlIHRoZSBwdWJsaWMgaWQgdG8gYmUgdXNlZCBiZQBpB2QgY3VzdG9tZXIuAC0faW50ZXJuYWwgaWQgZm9yIHJlZmVyZW5jZSBieSBzZW5kaW5nIHVzZXIKAIEsBy0-AIE-BjogUmV0dXJuIGMAgQ8GcmVzdWx0IChhcyBjb3JyZWxhdGlvbklkIGFuZABdCS1pZCBhcyBpZCkAgVQPAEwIVGhlADMMIElkIG1hdGNoZXMgdGhlXG4AgXEGSWQgc28geW91IGRvbnQgbmVlAIICBW1ha2VcbnRoZSAidXNlckkAgnYFQnlJZCIgY2FsbACCZRgAHBB3aXRoAIJfBWlkIGZyb20gY29tbWFuZACBXAcuAIFxGWZ1bGwAg2kIZGV0YWlscy4Ag2kJAIEIBmQgAINdBjogU2VuZCBsaW5rAGoGAINHCQ&s=napkin)

![The invited user flow.](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgSG93IHRvIGFjY2VwdCBpbnZpdGUKCm5vdGUgcmlnaHQgb2YgTW9iaWxlOiBVc2VyIHNpZ25lZCBvbiB3aXRoIHB1YmxpY0kAMwVMaW5rCgoAKAYtPktpbi5BcGk6IE11dGF0ZSAic2lnblVwQXV0aGVudGljYXRlZFVzZXIiAEMGdGhlAEUIZABxDwBBCUFwaSB3aWxsAIEABSB1cCBhbmQgbGluayB1c2VyXG5iYXMAgRUGAIFCBiB1c2FnZSAob25seSBcbmZpcnMAgVsIABQHAEgFADwFdGhlAEAFKQCBOQg8AIE3C1F1ZXJ5ICJ1c2VyAIFkBkJ5UACBJAcAgRwiAII2CElmAIFfBQCBKgVoYXMgbm90IGV4cGlyZWQAgUMFdGhlIHRyaWVkXG5hZGQgZ3JvdXAgaXMgemVybyBkaXNwbGF5IHBvcHVwIHRvIGpvaW4AHgYAglcbAINQBkdyb3VwAIMcBiIgaWYgY2xpY2tlZCB5ZXMK&s=napkin)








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

title How to accept invite

note right of Mobile: User signed on with publicInviteLink
Mobile->Kin.Api: Mutate "signUpAuthenticatedUser" with the publicId
note right of Kin.Api: Api will sign up and link user\nbased on invite usage (only \nfirst invite usage will link the user)
Mobile<->Kin.Api: Query "userInviteByPublicId" with the publicId
note right of Mobile: If the link has not expired and the tried\nadd group is zero display popup to join group
Mobile->Kin.Api: Mutate "acceptGroupInvite" if clicked yes
