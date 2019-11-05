This guide provides more information on integrating the Coindirect buy flow into your app. Integration is via a simple redirect.

You will need to link/redirect your users to a URL that you generate with query string parameters. These parameters are used to configure the buy flow and to guide the user through the process of buying cryptocurrency for a wallet address. At the end of the process, the user will be redirected back to a url of your choice.

![Buy Flow](https://github.com/coindirect/docs/blob/master/src/images/buyflow-landing-signup.png)

### Usage

**Base URL**

> https://business.coindirect.com/buy

**Query Parameters**

> **merchantId** - Your merchant code specific to your account which we will provide to you. This will be the same for every transaction.
> _Example: fe89af10-7d4b-11e9-a2ed-067899160a60_
> 
> **to** - The cryptocurrency code for the cryptocurrency the user would like to purchase.
> Example: btc, bch, eth
> 
> **address** - _Optional_. The on-chain address where the crypto should be sent on completion of the transaction.
> Example: 0x67Cb438A35427a7dB62e69ec091B2372b68DEB8a
> 
> **url** - _Optional_. The url that the user will be returned to on successful completion of the transaction. This url needs to be url encoded.
> Example: https%3A%2F%2Fwww.google.com%0A
> 
> **email** - _Optional_. The user’s email address. Used to pre-populate the form Coindirect buy form.
> 
> **amount** - _Optional_. The amount of cryptocurrency entered by the customer in the merchant's form.

### Basic URL

> `https://business.coindirect.com/buy?merchantId=MERCHANT_ID&to=CRYPTO_CODE`
> 
> _Example:_
> `https://business.coindirect.com/buy?merchantId=fe89af10-7d4b-11e9-a2ed-067899160a60&to=eth`

### Advanced URL

> `https://business.coindirect.com/buy?merchantId=MERCHANT_ID&to=CRYPTO_CODE&address=WALLET_ADDRESS&url=RETURN_URL`
> 
> _Example:_
> `https://business.coindirect.com/buy?merchantId=fe89af10-7d4b-11e9-a2ed-067899160a60&to=eth&address=0x67Cb438A35427a7dB62e69ec091B2372b68DEB8a&url=http%3A%2F%2Fwww.google.com`

### Next...

Once the user has [completed their journey](https://github.com/coindirect/docs/wiki/Buy-Link-user-journey) through the flow, they will be returned to your own merchant URL via a **POST** request.

**A Webhook** is also available from the Merchant Portal settings.

### Payload POST Example:

```
{
  "type":"buy-sell",
  "uuid":"9ac713c4-bd95-4d18-96da-548743a60722",
  "from":"ETH",
  "to":"ZAR",
  "amountIn":0.13921352,
  "amountOut":0.0425,
  "quoteStatus":"PAYMENT_OUT_PROCESSED",
  "paymentStatus":"SUCCESS",
  "payoutInstruction":null
}
```

**Signature Example:**

`6a7b15eef2478fbd2dd2a833eed17e85266a510400831b1b73f3ff6213a87cde`

### Validation the signature

The signature is a **SHA256 HMAC** using the merchant’s secret key (viewable on the merchant portal) of the query string and payload fields concatenated. It is recommended to validate this signature on the merchant server to avoid any tampering.

If the merchant requested a return URL of `https://merchant.com/payment?paymentId=123` the signature would be calculated firstly using:

```
paymentId=123{"type":"buy-sell","uuid":"9ac713c4-bd95-4d18-96da-548743a60722","from":"ETH","to":"ZAR","amountIn":0.13921352,"amountOut":5E+2,"quoteStatus":"PAYMENT_OUT_PROCESSED","paymentStatus":"SUCCESS","payoutInstruction":null}
```

... and with a secret key of `xyz`, then the **resulting SHA256 HMAC** in hex would be:

```
6a7b15eef2478fbd2dd2a833eed17e85266a510400831b1b73f3ff6213a87cde
```

