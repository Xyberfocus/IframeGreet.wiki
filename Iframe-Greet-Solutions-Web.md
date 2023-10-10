# Great Solutions iFrame Technical Documentation

## Part 1: How to Invoke iFrame

To implement the iFrame provided by Great Solutions on your test web page, follow these steps:

1. **iFrame Implementation URL:**

   Use the following URL as an example to embed the iFrame on your test web page:

   [https://test-dot-greet-solutions-app.uc.r.appspot.com/test-iframe](https://test-dot-greet-solutions-app.uc.r.appspot.com/test-iframe)

   The "Client Token ID" is the identifier of the user to be registered.

2. **iFrame Tag:**

   Add the following iFrame tag to your HTML code:

   ```html
   <iframe *ngIf="urlIframe" [src]="urlIframe | safe" width="400" height="400" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>
   ```

3. **URL for iFrame Invocation (urlIframe):**

   The URL to invoke the iFrame is as follows:

   ```
   https://test-dot-greet-solutions-app.uc.r.appspot.com/auth-iframe?id={{CLIENT_ENCRYPTED}}
   ```

   Example URL with the "Client Token ID" encrypted:

   ```
   https://test-dot-greet-solutions-app.uc.r.appspot.com/auth-iframe?id=U2FsdGVkX1%2Bu1CBYwd9oBdUl7U%2BkzE%2FuwoInIZjuH3VIfUzDztT2Ol2dzeZEIVIs
   ```

## Part 2: iFrame Security

To ensure the security of your website, consider the following points:

1. **Parameter Encryption:**

   All parameters sent via query params should be processed using the JavaScript `encodeURIComponent` method. For example, when sending the "id" parameter, encrypt and encode it as shown:

   ```javascript
   {{SITIO_WEB_GREET}}/auth-iframe?id=U2FsdGVkX1%2BOGxBkHRQRnQfK7S4h%2FQH4PYSdZmH%2FrgU%3D
   ```

   Where "id" is the result of:

   ```javascript
   encodeURIComponent("U2FsdGVkX1+OGxBkHRQRnQfK7S4h/QH4PYSdZmH/rgU=")
   ```

2. **Encryption and Decryption Libraries:**

   Use the CryptoJS library for the encryption and decryption of values. Make sure to import this library into your project. The following functions are to be used:

   ```javascript
   import * as CryptoJS from 'crypto-js';

   secretKey = "STORED IN A FILE";

   encrypt(value) {
       return CryptoJS.AES.encrypt(value, this.secretKey.trim()).toString();
   }

   decrypt(textToDecrypt) {
       return CryptoJS.AES.decrypt(textToDecrypt, this.secretKey.trim()).toString(CryptoJS.enc.Utf8);
   }
   ```

3. **Security Seed:**

   Carefully manage and maintain the security seed sent to the client, as it serves as the key for encrypting and decrypting messages. It is used for both the query param and the postMessage. Remember that the postMessage will send an object with a "success" or "error" type.

## Part 3: Examples

Here are some examples of how to use the Great Solutions iFrame:

- **Invoking the iFrame:**

   Use the provided URL with the encrypted "Client Token ID" to invoke the iFrame on your test web page.

- **Receiving a Response:**

   From the page that calls the iFrame, be sure to add a listener to the "message" event to receive the response object. The object will contain a type ("success" or "error") and the encrypted response message.

Example Response:

```json
{
   "type": "success" or "error",
   "encryptedMessage": "encrypted response message"
}
```

By following these steps, you can implement and secure the Great Solutions iFrame on your web page effectively.