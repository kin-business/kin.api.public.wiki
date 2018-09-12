# Peach payment
## Flow
![Flow](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgRmlyc3QgcGVhY2ggcGF5bWVudCAobm8gY2FyZCkKQXBwLT5BcGk6IGNhbGwgbXV0YXRpb24gYHRyYW5zYWN0aW9uUmVjb3JkSW5pdGlhdGVDYXJkU2V0dGxlbWVudGAKQXBpPC0-UGVhY2g6IAAdCCBhAGQICkFwaS0-QXBwOiByZXR1cm4gJ1AAgQAGUHJvdmlkZXJJZCcgdW5kZXIgY29tbWFuZCByZXNwb3NlIHBhcmFtZXRlcnMKAIEjBisAYAdIYW5kIG92ZXIgdG8AgVQHc2RrIHdpdGggAE0RCgpub3RlIHJpZ2h0IG9mIACBBwVXYWl0IGZvcgCCCgkAbwVuc2UKAIFFBS0-LQCBLAdzdWwAMQUAgUcIAIECBwCCKQpxdWVyeQCCHRMAghoOU3RhdHVzYCB0byBnZXQgcwAKBQCCLg5HAA8JAGQMAII6BQCBBwZSAIEeBWQAgWEGADkJAIM4CFEAgQMFdG8gAIMvCyByAIM2BSBhcyBub3JtYWwKCgoKCgo&s=napkin)
## TransactionRecordInitiateCardSettlement
```
Query:  
fragment commandData on Command {
        id,
        command,
        correlationId,
        parameters {
          key,value
        }
      } mutation ($groupId : String!, $settlement: TransactionRecordSettlement! , $cardTokens : [String]  ) { transactionRecordInitiateCardSettlement(groupId: $groupId, settlement: $settlement , cardTokens: $cardTokens ) { ...commandData }}

Variables:
{groupId:"5b98b40d2e02f8438415eda0",settlement:{fromMemberId:"5b98b40d2e02f8438415eda1",description:"Settle with Ashley",date:"2018-09-12T07:37:07.4786921+02:00",to:[{memberId:"5b98b40e2e02f8438415eda2",amount:{currencyIso:"ZAR",cents:6674}}]},cardTokens:null}

Response:
{
  "Data": {
    "transactionRecordInitiateCardSettlement": {
      "id": "5b98b4132e02f8438415edb2",
      "command": "CardSettlementCreateRequest",
      "correlationId": "5fb07a8d6b4e47ccab18e64c8948ea1c",
      "parameters": [
        {
          "key": "PaymentProviderId",
          "value": "B86130B1D026305058AA4BC3A10318D2.sbg-vm-tx01"
        }
      ]
    }
  },
  "Errors": null
}
```
## CardSettlementStatusContext
```
Query:
 fragment  cardSettlementStatusData on CardSettlementStatusContext {code,description,state} query ($requestId: String!) { transactionRecordCardSettlementStatus( requestId:$requestId ) { ...cardSettlementStatusData } }

Variables:
{requestId:"2DD097007604F6CF5265444BC9FDBA5F.sbg-vm-tx01"}

Response:
{
  "Data": {
    "transactionRecordCardSettlementStatus": {
      "code": "000.200.000",
      "description": "transaction pending",
      "state": "Pending"
    }
  },
  "Errors": null
}

```
# Peach adding a card

# Peach removing a card

# Making payment with a existing card

