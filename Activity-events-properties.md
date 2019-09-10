# Activity Events Properties
The kin api provides several events that describe interactions in the system. These events provide additional data that consumers can retrieve to query additional information with their request. This information is made available inside the Properties section of the response body and may differ based on the request made or other contributing factor.

The list of  defined properties are as follows:

## transactionRecordId
### Type : uid
Uniquely describes a transaction record in the Kin System

## transactionType
### Type: oneOf[paid, planned, settle]
Defines the current state of a transaction between parties

## flow
Type: oneOf[income, expense]
Defines if the transaction causes the users balance to be affected and in what capacity

## amountCents
### Type: number
The transaction amount in cents

## amountCurrencyIso
### Type: string
ISO 4217 Currency Code for the amount

## changes
### Type: string
In an activity, a recorded action that occurred

## isLatestTransaction
### Type: bool
Indicates whether the record was the latest transaction in the context of the associated activities.

## requestId
### Type: uid
Uniquely identities  an activity

## requestByUserId
### Type: uid
Uniquely identifies the By user

## requestByMemberId
### Type: uid
Uniquely identifies the 'By' user

## requestFromMemberId
### Type: uid
Uniquely identifies the 'From' user group

## requestAction
### Type: oneOf[pay, nudgeAgain]
Indicates whether the interaction that the user must perform to handle the request
