# Documentación Técnica de Great Solutions Iframe

## Parte 1: Cómo Invocar el iFrame

Para implementar el iframe proporcionado por Greet Solutions en su página web de pruebas, siga estos pasos:

1. **URL de Implementación en iFrame:**

   Utilice la siguiente URL como ejemplo en una página de ejemplo donde ha sido incrustar el iFrameas:
   
   [https://test-dot-greet-solutions-app.uc.r.appspot.com/test-iframe](https://test-dot-greet-solutions-app.uc.r.appspot.com/test-iframe)

   El "Client Token ID" es el identificador del usuario que se registrará.

2. **Etiqueta del iFrame:**

   Agregue la siguiente etiqueta de iFrame en su código HTML:

   ```html
   <iframe *ngIf="urlIframe" [src]="urlIframe | safe" width="400" height="400" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>
   ```

3. **URL para Invocar el iFrame (urlIframe):**

   La URL para invocar el iFrame es la siguiente:

   ```
   https://test-dot-greet-solutions-app.uc.r.appspot.com/auth-iframe?id={{CLIENT_ENCRIPTADO}}
   ```

   Ejemplo de URL con el "Client Token ID" encriptado:

   ```
   https://test-dot-greet-solutions-app.uc.r.appspot.com/auth-iframe?id=U2FsdGVkX1%2Bu1CBYwd9oBdUl7U%2BkzE%2FuwoInIZjuH3VIfUzDztT2Ol2dzeZEIVIs
   ```

## Parte 2: Seguridad de iFrame Greet

Para garantizar la seguridad del sitio web, tenga en cuenta los siguientes puntos:

1. **Encriptación de Parámetros:**

   Todos los parámetros enviados a través de query params deben pasar por el método `encodeURIComponent` en JavaScript. Por ejemplo, si envía el parámetro "id", encripte y codifique como se muestra:

   ```javascript
   {{SITIO_WEB_GREET}}/auth-iframe?id=U2FsdGVkX1%2BOGxBkHRQRnQfK7S4h%2FQH4PYSdZmH%2FrgU%3D
   ```

   Donde "id" es el resultado de:

   ```javascript
   encodeURIComponent("U2FsdGVkX1+OGxBkHRQRnQfK7S4h/QH4PYSdZmH/rgU=")
   ```

2. **Librerías de Encriptación y Desencriptación:**

   Utilice la librería CryptoJS para la encriptación y desencriptación de valores. Asegúrese de importar esta librería en su proyecto. A continuación, se muestran las funciones para encriptar y desencriptar:

   ```javascript
   import * as CryptoJS from 'crypto-js';

   secretKey = "PASO EN UN ARCHIVO";

   encrypt(value) {
       return CryptoJS.AES.encrypt(value, this.secretKey.trim()).toString();
   }

   decrypt(textToDecrypt) {
       return CryptoJS.AES.decrypt(textToDecrypt, this.secretKey.trim()).toString(CryptoJS.enc.Utf8);
   }
   ```

3. **Semilla de Seguridad:**

   La semilla de seguridad es crucial para la encriptación y desencriptación de mensajes. Asegúrese de mantener esta semilla segura, ya que se utiliza tanto en el query param como en el envío del postMessage. El postMessage enviará un objeto con una respuesta que puede ser de tipo "success" o "error."

## Parte 3: Ejemplos

A continuación, se proporcionan ejemplos de cómo usar el iFrame de Greet Solutions:

- **Invocación del iFrame:**

   Utilice la URL proporcionada con el "Client Token ID" encriptado para invocar el iFrame en su página web de pruebas.

- **Recepción de Respuesta:**

   Desde la página que llama al iFrame, asegúrese de agregar un listener al evento "message" para recibir el objeto de respuesta. El objeto contendrá el tipo ("success" o "error") y el mensaje encriptado de la respuesta.

Ejemplo de Respuesta:

```json
{
   "type": "success" o "error",
   "encryptedMessage": "mensaje encriptado de la respuesta"
}
```

Siguiendo estos pasos, podrá implementar y asegurar correctamente el iFrame de Greet Solutions en su página web.