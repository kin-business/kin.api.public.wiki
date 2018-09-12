# Peach payment

```
-----------------------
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
# Peach adding a card

# Peach removing a card

# Making payment with a existing card

