## Code Samples

### Getting your merchant IDs

`Authentication: API Key`

`GET: /api/v1/merchant`

**REQUEST BODY**
```
none
```

**TYPICAL RESPONSE**

```
[
    {
        "displayName": "Acme Inc",
        "id": "1234a20d-78a7-11e9-bc8d-0a4d4f559498",
        "wallet": {
            "address": "D12344809",
            "balance": 450000,
            "currency": {
                "code": "ZAR",
                "depositFee": 0,
                "fiat": true,
                "icon": null,
                "id": 1,
                "name": "South African Rand",
                "options": {},
                "supportsDeposits": false,
                "supportsWithdrawals": true,
                "withdrawalFee": 0,
                "withdrawalParameters": []
            },
            "description": "South African Rand",
            "id": 1,
            "lookup": null,
            "supportsDeposits": true,
            "supportsWithdrawals": true
        }
    }
]
```

### Creating an “IN” payment

`Authentication: API Key`

`POST: /api/v1/pay`

**REQUEST BODY**
```
{
	"type": "IN",
	"currency": "ZAR",
	"amount": 500,
	"merchantId": "{{merchantId}}",
	"reference": "Youruniquereference001",
	"returnUrl": "{{returnUrl}}",
	"expiryMinutes": 1440
}
```

**TYPICAL RESPONSE**

```
{
   "id": 1,
   "reference": "Youruniquereference001",
   "uuid": "dd2d3c9d-e54a-4a9b-bffe-b467ad03c2a3",
   "dateCreated": 1565076076654,
   "expiryDate": 1565079676507,
   "type": "IN",
   "status": "PENDING",
   "quote": {
      ...
   },
   "currencies": null,
   "payInstruction": {
       "action": "REDIRECT",
       "form": null,
       "redirectUrl": "https://business.coindirect.com/payin?uuid=dd2d3c9d-e54a-4a9b-bffe-b467ad03c2a3",
       "displayParameters": null
   },
   "merchantId": "...",
   "returnUrl": "..."
}
```


### Creating an “OUT” payment

`Authentication: API Key`

`POST: /api/v1/pay`

**REQUEST BODY**
```
{
	"type": "OUT",
	"currency": "ZAR",
	"amount": 500,
	"merchantId": "{{merchantId}}",
	"reference": "Youruniquereference001",
	"returnUrl": "{{returnUrl}}",
	"expiryMinutes": 1440
}
```

**TYPICAL RESPONSE**

```
{
   "id": 1,
   "reference": "Youruniquereference001",
   "uuid": "dd2d3c9d-e54a-4a9b-bffe-b467ad03c2a3",
   "dateCreated": 1565076076654,
   "expiryDate": 1565079676507,
   "type": "OUT",
   "status": "PENDING",
   "quote": {
      ...
   },
   "currencies": null,
   "payInstruction": {
       "action": "REDIRECT",
       "form": null,
       "redirectUrl": "https://business.coindirect.com/payin?uuid=dd2d3c9d-e54a-4a9b-bffe-b467ad03c2a3",
       "displayParameters": null
   },
   "merchantId": "...",
   "returnUrl": "..."
}
```