![Screenshot from 2024-01-11 22-44-15](https://github.com/Terracor-Bolivia/.github/assets/7370358/e05e167a-bb86-473b-837d-3317df14fc3d)

## Introducción

Desde 1996 Terracor se especializa en ingeniería, arquitectura, construcción de viviendas, edificios de departamentos, urbanizaciones, venta de inmuebles y terrenos.

Más de 30 proyectos consolidados a lo largo de 25 años de existencia, distribuidos en los 4 puntos cardinales del Departamento de Santa Cruz, les ha permitido convertirse en una de las empresas con mayor prestigio y confiabilidad, en la región y el país.


## Investigación

- La empresa Terracor adquiere el sistema de venta de lotes de la empresa [OrangeGroup](https://orangegroup.com.bo/)
- El servidor en el que se encuentra alojado el sistema no es de Terracor, es un servidor de OrangeGroup por lo cual nadie puede acceder a el.




Sistema Administrativo: SAS Orange Group 

### Participantes

|Cargo|Nombre|Telefono|Email|
|------|------|------|------|
|Terracor Dueño|Carlos Terrazas|+59172150638|calberto.terrazas@terracor.com.bo|
|Terracor encargado de sistemas|Ruddy Vargas|+59176656009|sistemas@terracor.com.bo|
|Encargado de orange|Jhoel|+59175616697|jhoel@orangegroup.com.bo|
|Encargado de orange|Marco|+59162036685|S/A|
|Servisofts|Ricardo Paz Demiquel|+59175395848|rickypazd@icloud.com|
|Servisofts|Roy Ruddy Paz Demiquel|+59175666929|ruddypazd@gmail.com|


### 11/01/2024

- Se realizó la primer reunion.
- Se obtivieron los numeros de telefonos.
- Se investiga como manejan su sistema.
- Terracor tiene una pagina web que puedes ver [terracor.com.bo](https://terracor.com.bo/).
- No sabemos quien desarrolló la pagina web.
- En la pagina tiene integracion con multipagos.
- Hablando con Ruddy Vargas nos envió la url de el sistema que utilizan puedes verla [terracor.sistemas.com.bo](https://terracor.sistemas.com.bo/).
- Utilizan un sistema para manejar la empresa, no son dueños del sistema, alquilan el sistema a la empresa [OrangeGroup](https://orangegroup.com.bo/).
- Despues de saber esto nos comunicamos con Marco de Orange que nos deribó con Jhoel.

### 12/01/2024
- Jhoel nos explicó que no son propietarios del sistema que utilizan, es alquilado, por lo tanto es imposible que nos den acceso a sus servidores.
- Jhoel me dice que para comunicarnos con sus sistema es madiante API.
- Se le pregunta a Jhoel si tenemos APIS disponibles.
- Jhoel nos pide enviar un correo para que nos den acceso a las APIS donde este copiado el dueño.
- Se envió el correo.
![Screenshot from 2024-01-12 14-00-41](https://github.com/Terracor-Bolivia/.github/assets/7370358/4896c18e-c9d2-4572-8eeb-d2a5d421bde0)

Estamos iniciando una integración con el sistema de terracor.

En este grupo nos  encontramos todos los participantes de la integración.

Al realizar la anterior integración con multipagos se habilitaron unos endpoints para acceder a sus servicios.

Para obtener una integración completa con nuestra app serán necesarios varios servicios entre ellos los que se utilizaron con multipagos.

Lista de servicios

- ✅ Endpoint activo
- ⚠️ Endpoint pendiente
- ⛔ Endpoint sugerido

Estos son los servicios activos que provee Orange a terracor, a los cuales ya tenemos acceso. 

- ✅ ObtenerVentas: Obtienes listado de ventas segun el Codigo o Carnet digitado por el Usuario.
- ✅ ObtenerCuotas: Obtienes las Cuotas de una Venta especifica.
- ✅ ConfirmarPago: Registra el Pago de las Cuotas seleccionadas.
- ✅ AnularPago: Anula el registro de un Pago en especifico, indicando Nro de Transaccion.


Cotizacion de servicios nuevos.

- ⚠️ Registro de cliente: Endpoint para registrar un cliente en Orange.
- ⚠️ Listado de productos y servicios con su precio y caracteristicas:  Un endpont para  los productos y servicios  que tenemos para ofrecer a nuestros clientes, como lotes, casas, limpieza de casa, etc...
- ⛔ Planimetria: Si es posible un endpont para obtener la planimetria de los terrenos disponibles u otras caracteristicas (Explicar como funciona).
- ⚠️ Compra de terreno o servicio: Es necesiario un endpont para registrar la compra en el sistema Orange.

Respuesta Orange

- Registro de clientes
- Listado de terrenos
- Compra de terreno
- Listado de tipo producto
- Registro de  producto 
-------------------------------------
Costo: 800 USD
Fecha Entrega: 22-23 Febrero

## Propuesta


## Maqueta de la app

Para la maqueta en linea sigue el siguiente link a [figma](https://www.figma.com/file/JN0jsdO9thzC03C1O1L0DA/Terracor?type=design&node-id=22-122&mode=design&t=ru82BWvoPgVRI3bi-0)





