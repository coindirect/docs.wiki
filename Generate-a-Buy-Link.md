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

> ```{
>  "type":"buy-sell",
>  "uuid":"9ac713c4-bd95-4d18-96da-548743a60722",
>  "from":"ETH",
>  "to":"ZAR",
>  "amountIn":0.13921352,
>  "amountOut":0.0425,
>  "quoteStatus":"PAYMENT_OUT_PROCESSED",
>  "paymentStatus":"SUCCESS",
>  "payoutInstruction":null
> }

Signature Example:
af30b41781bcd9a5825227ec1a5731af57a6d9d4dadbdece729d822d89983d8e

