# Changes

## There calls remain for firebase

* func sendMagicLink(to email: String, completion: @escaping (KinError?) -> Void)
* func signInWithLink(_ link: String, and email: String, completion: @escaping (KinUser?, Bool, KinError?) -> Void)
* func signOut()


## One to one(ish) match 


* func fetchUser(uid: String, completion: @escaping (KinUser?, KinError?) -> Void)

`Note: no uid required`

```graphql
{
    me {
    id,
    email,
    }
}
```

* func fetchGroups(for userId: String, completion: @escaping ([Group], KinError?) -> Void)

`Note: no userId required`

```graphql
{
  groups {
    id
    name
    members {
      id
      name
      userId
      status
    }
  }
}

```

* func createGroup(name: String, for userId: String, username: String, completion: @escaping (Group?, KinError?) -> Void)

`Note: no user or username required`

```graphql
mutation create($name : String!) { groupCreate(name: $name) { id }}
```

* func link(memberId: String, toUserId userId: String, forGroupId groupId: String, completion: @escaping (Group?, KinError?) -> Void)

`Note: I assume this link the member to the group`

```graphql
mutation ($inviteId: String!) { acceptGroupInvite(inviteId: $inviteId) { id }}
```

* func updateGroup(for groupId: String, with name: String, completion: @escaping (KinError?) -> Void)

```graphql
mutation ($id: String!, $name : String!) { groupUpdateName(id: $id, name: $name) { id }}
```

* func createInvitation(groupId: String, groupName: String, memberId: String, invitingMemberName: String, completion: @escaping (Invitation?, KinError?) -> Void)

`Note: Its is one call with createInvite true and the transaction id returned will be the invite id`

```graphql
mutation ($groupId: String!, $name : String!, $email : String, $createInvite : Boolean!) { groupAddMember(groupId: $groupId, email: $email, name: $name, createInvite: $createInvite) { id ,transactionId }}
```

* func fetchInvitation(invitationId: String, completion: @escaping (Invitation?, KinError?) -> Void)

```graphql
query ($publicId: String!) { userInviteByPublicId( id:$publicId ) { id, name } }
```

* func expireInvitation(invitationId: String, completion: @escaping (KinError?) -> Void)

`Note: this will be done automatically by accepting the invite. Next time it is accepted by anyone it will not work. (note that you will be able to load the invite to see if it has been used already`

```graphql
mutation ($inviteId: String!) { acceptGroupInvite(inviteId: $inviteId) { id }}
```

* func createTransaction(_ transaction: Transaction, in groupId: String)

`Note: I can't see your transaction but hope it is close`

```graphql
mutation ($groupId:String!,$responsibleMember:String!,$member1:String!,$member2:String!) {
  transactionCreate(groupId: $groupId, 
    transaction: {responsibleMemberId: $responsibleMember, type: Paid, 
      description: "Indus seal Minoan Bull Leaper", 
      date: "2018-08-27T15:35:54.4394517+02:00", 
      amount: {currencyIso: "ZAR", cents: -40000}, split: {type: Ratio, portions: [
        {memberId: $member1, size: 1},
        {memberId: $member2, size: 1}
      ]}})
  {
    id
  }
}

```

* func deleteTransaction(uid: String, in groupId: String)

```graphql
mutation ($transactionId:String!) { transactionRemove(transactionId:$transactionId) {id} }
```

* func fetchGroup(uid: String, completion: @escaping (Group?, KinError?) -> Void)

```graphql
{ group(id:.....) {  members {       id,      name,      userId, status   } } }
```

## Not really needed

* func fetchGroupMember(groupId: String, memberId: String, completion: @escaping (GroupMember?, KinError?) -> Void)

`Note: this is the normal group (with id) call (we always return all members)`

```graphql
{ group(id:.....) {  members {       id,      name,      userId, status   } } }
```

* func createGroupMember(name: String, groupId: String, completion: @escaping (GroupMember?, KinError?) -> Void)

`Note: this is done alreay with the addGroupMember? `

```graphql
{ group(id:.....) {  members {       id,      name,      userId, status   } } }
```

* func fetchMembers(for groupId: String, completion: @escaping ([GroupMember], KinError?) -> Void)

`Note: `this is the normal group (with id) call

```graphql
{ group(id:.....) {  members {       id,      name,      userId, status   } } }
```

* func updateMemberStatus(groupId: String, memberId: String, status: MemberStatus, completion: @escaping (KinError?) -> Void)

`Note: this is done automatically by the user accepting the token`


## Missing

* func updateUser(uid: String, name: String, completion: @escaping (KinError?) -> Void)

I have sign up for this but it is a bit differnt. Will have to add something else.

... ready 
```
mutation ($name : String! , $inviteId: String) { signUpAuthenticatedUser(name: $name, inviteId: $inviteId) { id }}
```

* Also I don't have a way to invite a member again.

... ready
```

mutation ($groupId: String!, $memberId : String!, $email : String) { groupInviteExistingMember(groupId: $groupId, email: $email, memberId: $memberId) 
  { 
    id ,transactionId }}
```
  