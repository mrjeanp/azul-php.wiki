## Resumen

Webservices AZUL permite procesar transacciones con tarjetas VISA, MasterCard, American Express, Discover y Diners. La implementación de estos webservices es totalmente independiente de la plataforma tecnológica que tu empresa haya utiflzado en sus sistemas. El comercio afiliado puede desarrollar una aplicación en cualquier lenguaje de programación que soporte integración con webservices (ASP, .NET, PHP. Java, etc.). Es decir. que sin importar el tipo de servidores donde corro lo aplicación de tu empresa o el lenguaje de programación o las tecnologías que se utilizaron para desarrollar. los sistemas pueden ser integrados a la plataforma de pagos de AZUL a través del consumo de los Webservicz AZUL. Los AZUL están publicados en formato JSON, HTTPS Post Form y SOAP para la integración de tus aplicaciones con nuestra plataforma de pagos. Lo elección del formato a implementar depende del afiliado.

**Nota:** Para brindar la seguridad necesaria en la captura y envío de los datos hacia AZUL, el comercio deberá tener un tipo de autentificación para el formulario de tarjetas e implementar la conexión TLS 1.2.

***

Antes de empezar el proceso de integración/implementación, se debe establecer Una comunicación segura entre el site del afiliado y el site de la plataforma de pagos de AZUL; para lo cual debe de elegirse entre:

* VPN Site-to-Site.
* Autenticación Mutua con Certificados Digitales emitidos localmente por AZUL.

Esta configuración debe realizarse tanto para el ambiente de pruebas como para el ambiente de producción; es un requisito para AZUL proveerles los factores de autenticación indicados en la secciön Autenticación Webservice.

## Mutual Authentication (Autenticación mutua con Certificados Digitales)

Para la implementación de una comunicación segura con autenticación mutua, el afiliado debe presentar un Client Certificate emitido por AZUL (no tiene costo).


Para obtener el certificado digital primero debes generar un archivo CSR (Certificate Signing Request) y su llave (Key) de 4096 bits:

```
$ openssl req -new -newkey rsa:4096 -nodes -keyout your_domain.key -out your_domain.csr
```
Envía este archivo CSR a tu representante de AZUL, este te enviará el certificado digital que usarás para hacer llamadas a HTTP a Webservices junto con el archivo .key que creaste.

Las especificaciones con las cuales debe ser remitido el archivo CSR correspondiente son las siguientes:

### Producción

| Campo                      | Valor                       |
| -------------------------- | --------------------------- |
| Common Name\*              | URL del sitio web           |
| Organization Name\*\*      | Servicios Digitales Popular |
| Organization Unit Name\*\* | Produccion                  |
| Country Name\*\*           | DO                          |
| State or Province\*\*      | Santo Domingo               |
| Locality Name\*\*          | Distrito Nacional           |
| Level Encryption\*\*       | 4096 bits                   | 

### Pruebas

| Campo                      | Valor                       |
| -------------------------- | --------------------------- |
| Common Name\*              | URL del sitio web           |
| Organization Name\*\*      | Servicios Digitales Popular |
| Organization Unit Name\*\* | Desarrollo                  |
| Country Name\*\*           | DO                          |
| State or Province\*\*      | Santo Domingo               |
| Locality Name\*\*          | Distrito Nacional           |
| Level Encryption\*\*       | 4096 bits                   |

\* Debes indicar la URL de tu negocio (según el ambiente que se trate).

\** Los archivos CSR deben llegar con estas informaciones, los valores son fijos sin importar el país o provincia en que se encuentren.

**Notas Importantes**

* Los datos de pruebas y de producción nunca van a ser similares 
* Los factores de autenticación de prueba y producción nunca van a ser los mismos 
* Las URL de pruebas y Ias de producción no son las mismas

## Integración
Este documento solo usa la integración con JSON. Para más información, consulta el PDF original de AZUL.

#### Producción
* **SOAP**: https://pagos.azul.com.do/webservices/SOAP/Default.aspx
* **HTTP**: https://pagos.azul.com.do/webservices/HTTP/Default.aspx
* **JSON**: https://pagos.azul.com.do/webservices/JSON/Default.aspx

#### Sitio Alterno
* **SOAP**: https://contpagos.azul.com.do/webservices/SOAP/Default.aspx
* **HTTP**: https://contpagos.azul.com.do/webservices/HTTP/Default.aspx
* **JSON**: https://contpagos.azul.com.do/webservices/JSON/Default.aspx

#### Pruebas
* **SOAP**: https://pruebas.azul.com.do/webservices/SOAP/Default.aspx
* **HTTP**: https://pruebas.azul.com.do/webservices/HTTP/Default.aspx
* **JSON**: https://pruebas.azul.com.do/webservices/JSON/Default.aspx

Debes aplicar el Content-Type de la llamada según el tipo que vayas a utilizar: 
* **SOAP:** `text/xml` 
* **JSON:** `application/json` 
* **HTTP Forms:** `application/x-www-form-urlencoded`

**Nota:** El desarrollo debe estar preparado para intentar por la URI del sitio alterno en caso de fallo de la URL principal.

### Autentificación

Los 3 tipos de servicios requieren ser provistos de dos valores de autenticación, los cuales serán entregados por AZUL durante el proceso de afiliación al servicio, el funcionamiento es similar al de un usuario/password. Debes incluir estos valores en los headers como `Auth1` y `Auth2` respectivamente.

```
POST /webservices/JSON/Default.aspx
Content-Type: application/json
Auth1: usuario
Auth2: password
```
Los factores de autentificación para el ambiente de pruebas son diferentes a los que se les proveerá en el ambiente de producción.

### Invocación

Ejemplo de una llamada (Sale):
```
curl -X POST \
  https://pruebas.azul.com.do/WebServices/JSON/Default.aspx \
  -H 'Content-Type: application/json' \
  -H 'Auth1: test' \
  -H 'Auth2: test' \
  --cert '/absolute/path/to/azul.crt' \
  --key '/absolute/path/to/azul.key' \
  -d '{
    "Channel": "EC",
    "Store": "1234567890",
    "CardNumber": {{ValidCardNumber}},
    "Expiration": {{ValidExpiration}},
    "CVC": {{ValidCVC}},
    "Amount": 650730,
    "Itbis": 99264,
    "PosInputMode": "E-Commerce",
    "TrxType": "Sale",
    "CurrencyPosCode": "$",
    "Payments": "1",
    "Plan": "0",
    "AcquirerRefData": "1",
    "RRN": null,
    "CustomerServicePhone": "809-111-2222",
    "OrderNumber": "",
    "ECommerceUrl": "yourdomain.com",
    "CustomOrderId": 1,
    "DataVaultToken": "",
    "ForceNo3DS": "1",
    "SaveToDataVault": "0"
}'
```