### Introduction
[![WibmoPay PG SDK (Wibmo Pay) ](https://img.shields.io/badge/sdk-Wibmo%20Pay-brightgreen.svg?style=flat-square)](https://github.com/mypoolin/mypoolin-sdk/wiki/Mypoolin-Payment-Gateway)

This is the documentation for integrating WibmoPay payment gateway on your iOS app.
#### Features
+ UPI
+ Cards
+ Wallets
   - Paytm
   - Mobikwik

# Integration
## **WibmoPay PG Integration Steps in Swift-Xcode**
### Step 1. 
#### Add this to your project **podfile** `pod wibmoPay`.
### Step 2. 
#### Go to terminals and go to project path and type `pod Install`,By doing so wibmoPay SDK code is download to your project and you can invoke SDK methods as follow.
### Step 3.
#### Create a struct like below in your project controller(controller - where you would like to start calling SDK methods)
##### create struct xxx: MerchantTxnProtocol{} then, you would be asked to add Protocol methods and adding so your struct would look like as below.

struct MerchantDetails: MerchantTxnProtocol {

    var merchantName: String
    
    var merchantKey: String
    
    var merchantCallbackUrl: String
    
    var merchantTxnAmount: String
    
    var merchantMessage: String
    
    var merchantTxnId: String
    
    var merchantPaymentOption: String
    
    var payerName: String
    
    var payerMobile: String
    
    var payerEmailId: String
    
    var buildEnv: BuildEnvironment
    
}

### Step 4.
## Request Code [JAVA]
| Request Parameters| Type | Mandatory |Example
|:---|:---:|:---:|
| `"merchantName"`|String | Yes |
| `"merchantAmount"`|String | Yes 
| `"merchantTxnId"`|String | Yes
| `"merchantKey"`|String | Yes
| `"payerName"`|String | No
| `"payerMobileNo"`|String | No
| `"merchantMessage"`|String | No
| `"payerEmailId"`|String | No
| `"merchantPaymentOption"`|String | No
| `"callbackurl"`|String | Yes

### Step 5.
#### Merchant Details are passed to SDK as below
```java
  let merchantDetails = MerchantDetails(merchantName: <YOUR-MERCHANT-ID>, merchantKey: <YOUR-MERCHANT-KEY>), merchantCallbackUrl: <YOUR-MERCHANT-CALLBACKURL>, merchantTxnAmount: <AMOUNT>, merchantMessage: <MESSAGE>, merchantTxnId: <UNIQUE-TRANSACTION-ID>, merchantPaymentOption: <PAYMENTOPTION>, payerName: <Name>, payerMobile: <MOBILE>, payerEmailId: <EMIAL ID>, buildEnv: <ENVINORMENT>).
```
### Example:
```java
let merchantDetails = MerchantDetails(merchantName: "test-shobhit", merchantKey: "1f5abc6e46114094b7abdbbee19a5cb9", merchantCallbackUrl: "https://testpgupi.mypoolin.com/callback", merchantTxnAmount: "1", merchantMessage: "Test", merchantTxnId: merchantTxnId, merchantPaymentOption: "paytm,mobikwik,upi,cards", payerName: "Mypoolin", payerMobile: "9535436380", payerEmailId: "hemapanjakshram@gmail.com", buildEnv:.staging)
// buildEnv can be either .staging or .production depending on your choice.
####  when buildEnv is .staging : URL is https://testpgupi.mypoolin.com/callback and when buildEnv is .production:URL is https://pgupi.mypoolin.com/callback
// PRODUCTION URL https://pgupi.mypoolin.com/callback
// TEST/STAGING URL https://testpgupi.mypoolin.com/callback
// CUSTOM https://<YOUR-DOMAIN-CALLBACK-URL> (NOTE: if setting then it Should be notified to the 
// buildEnv can be either .staging or .production depending on your choice.
```


### step 6.


 

