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