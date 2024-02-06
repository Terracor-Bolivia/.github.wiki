*Terracor Integración*

Estamos iniciando una integración con el sistema de terracor.

En este grupo nos encontramos todos los participantes de la integración.


Al realizar la anterior integración con multipagos se habilitaron unos endpoints para acceder a sus servicios.

Para obtener una integración completa con nuestra app serán necesarios varios *Endpoints* entre ellos los que se utilizaron con multipagos.

## Lista de servicios

- ✅ Endpoint activo
- ⚠️ Endpoint pendiente
- ⛔ Endpoint sugerido

Aquí colocar la lista de servicios que ya posee terracor.

- ✅ *ObtenerVentas:* Obtienes listado de ventas segun el Codigo o Carnet digitado por el Usuario.

```bash
curl -X POST https://sistemas.com.bo:443/web_services_test/SOAP/terracor-servisofts/ws_ObtenerContratos.php \
    -H "Content-Type: text/xml; charset=utf-8" \
    -H "SOAPAction: https://sistemas.com.bo/web_services_test/SOAP/terracor-servisofts/ws_ObtenerContratos.php/GetData.GetDataObtenerContratos" \
    -d '<?xml version="1.0" encoding="utf-8"?>
        <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" 
                       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                       xmlns:xsd="http://www.w3.org/2001/XMLSchema">
          <soap:Body>
            <GetData.GetDataObtenerContratos xmlns="urn:wsOrange">
              <searchType>1</searchType>
              <searchField>7466515</searchField>
            </GetData.GetDataObtenerContratos>
          </soap:Body>
        </soap:Envelope>'

```
- ✅ *ObtenerCuotas:* Obtienes las Cuotas de una Venta especifica.
```bash
curl -X POST https://sistemas.com.bo/web_services_test/SOAP/terracor-servisofts/ws_ObtenerCuotas.php/wsdl \
    -H "Content-Type: text/xml; charset=utf-8" \
    -H "SOAPAction: https://sistemas.com.bo/web_services_test/SOAP/terracor-servisofts/ws_ObtenerCuotas.php/wsdl/GetData.GetDataObtenerCuotas" \
    -d '<?xml version="1.0" encoding="utf-8"?>
        <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                       xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
                       xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" 
                       xmlns:tns="urn:wsOrange">
          <soap:Body>
            <tns:GetData.GetDataObtenerCuotas>
              <company>1</company>
              <contractCode>8884</contractCode>
            </tns:GetData.GetDataObtenerCuotas>
          </soap:Body>
        </soap:Envelope>'

```
- ✅ *ConfirmarPago:* Registra el Pago de las Cuotas seleccionadas.
```bash
curl -X POST https://sistemas.com.bo/web_services_test/SOAP/terracor-servisofts/ws_ConfirmarPago.php \
    -H "Content-Type: text/xml; charset=utf-8" \
    -H "SOAPAction: https://sistemas.com.bo/web_services_test/SOAP/terracor-servisofts/ws_ConfirmarPago.php/GetData.GetDataConfirmarPago" \
    -d '<?xml version="1.0" encoding="utf-8"?>
        <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                       xmlns:xsd="http://www.w3.org/2001/XMLSchema"
                       xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
                       xmlns:tns="urn:wsOrange">
          <soap:Body>
            <tns:GetData.GetDataConfirmarPago>
              <payer>
                <name>John Doe</name>
                <idNumber>123456</idNumber>
                <phone>123456789</phone>
                <email>johndoe@example.com</email>
              </payer>
              <company>1</company>
              <contractCode>8884</contractCode>
              <paymentDetails>
                <ItemsPayment>
                  <feeCode>101</feeCode>
                  <feeAmount>100.00</feeAmount>
                </ItemsPayment>
              </paymentDetails>
              <transactionNumber>TX123456</transactionNumber>
              <currency>USD</currency>
              <exchangeRate>6.97</exchangeRate>
            </tns:GetData.GetDataConfirmarPago>
          </soap:Body>
        </soap:Envelope>'
```

- ✅ *AnularPago:* Anula el registro de un Pago en especifico, indicando Nro de Transaccion.
```bash
curl -X POST https://sistemas.com.bo/web_services_test/SOAP/terracor-servisofts/ws_AnularPago.php \
    -H "Content-Type: text/xml; charset=utf-8" \
    -H "SOAPAction: https://sistemas.com.bo/web_services_test/SOAP/terracor-servisofts/ws_AnularPago.php/GetData.GetDataAnularPago" \
    -d '<?xml version="1.0" encoding="utf-8"?>
        <soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                       xmlns:xsd="http://www.w3.org/2001/XMLSchema"
                       xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
                       xmlns:tns="urn:wsOrange">
          <soap:Body>
            <tns:GetData.GetDataAnularPago>
              <company>1</company>
              <multipagoTransaction>MP123456</multipagoTransaction>
              <comerceTransaction>CT123456</comerceTransaction>
              <reason>Test Reason</reason>
              <user>TestUser</user>
            </tns:GetData.GetDataAnularPago>
          </soap:Body>
        </soap:Envelope>'

```

## Cotizacion de servicios nuevos.

- ⚠️ *Registro de cliente*: Endpoint para registrar un cliente en Orange.
- ⚠️ *Listado de productos y servicios con su precio y caracteristicas:*  Un endpont para  los productos y servicios  que tenemos para ofrecer a nuestros clientes, como lotes, casas, limpieza de casa, etc...
- ⛔ *Planimetria*: Si es posible un endpont para obtener la planimetria de los terrenos disponibles u otras caracteristicas (Explicar como funciona).
- ⚠️ *Compra de terreno o servicio*: Es necesiario un endpont para registrar la compra en el sistema Orange.


Para los servicios extras ellos solo manejan un formulario

![Untitled](https://github.com/Terracor-Bolivia/.github/assets/7370358/a40232d2-1832-4a65-98fc-a0f97a38f40a)

Es por esto que necesitamos dos servicios para registrar los servicios jaja:

- ❓Registro de clientes (Precio api)
- ❓Listado de terrenos (Precio api)
- ❓Compra de terreno (Precio api)
- ❓LIstado de tipo producto (Precio api)
- ❓Registro de  producto (Precio api)

