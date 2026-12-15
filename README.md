# Listado de API's Públicas en Chile

*Listado de API's Públicas para distintos tipos de servicios digitales nacionales*

[Enlace](http://juanbrujo.github.io/listado-apis-publicas-en-chile/)

<a href="https://www.buymeacoffee.com/juanbrujo"><img src="https://i.imgur.com/Opq7fSe.png" width="150"></a>

---

#### Cómo Aportar:

Seguir el siguiente formato:
````
- [Nombre / Título sitio web](URL documentación API): Descripción corta de qué se trata este servicio, en general se encuentra en la misma URL ingresada anteriormente.
````

---

### Servicios Públicos / Gobierno

- [API Biblioteca del Congreso](http://www.leychile.cl/Consulta/legislacion_abierta_web_service) Leyes, Proyectos de Ley y Normas.
- [API Mercado Público](http://api.mercadopublico.cl/): Todo lo que necesitas es estar conectado con los servicios de información disponibles en api.mercadopublico.cl para crear notificaciones y estar siempre actualizado de los negocios con el Estado.
- ~[API División Político Administrativa](http://apis.digital.gob.cl/dpa/): Permite obtener Regiones, Provincias y Comunas.~ [DEPRECATED]
- [API Portal ChileAtiende](https://www.chileatiende.gob.cl/desarrolladores): API del Portal de Servicios del Estado - ChileAtiende.
- [Plataforma Ley de Lobby](https://www.leylobby.gob.cl/docs.html) La API de la plataforma Ley de Lobby implementada para el Gobierno de Chile, es la interfaz para programadores que permite integrar los contenidos de este portal en tu sitio web.
- ~[API Energía Abierta - Comisión Nacional de Energía](http://datos.energiaabierta.cl/developers/): API permite el acceso directo a los datos publicados en el sitio de datos abiertos de Comision Nacional de Energía.~ [DEPRECATED]
- [API Comisión Nacional de Energía](http://api.cne.cl/): Provee el público acceso a la información que se genera dentro de la CNE considerando sus distintos sistemas de información. Usado en [Bencina en línea](http://www.bencinaenlinea.cl/)
- ~[API Datos Peñalolen - Municipalidad de Peñalolen](http://datos.penalolen.cl/developers/): API que permite el acceso directo a los datos publicados en el sitio de datos abiertos de Peñalolén.~ [DEPRECATED]
- ~[API Datos Providencia - Municipalidad de Providencia](http://datos.providencia.cl/developers/): API que permite el acceso directo a los datos publicados en el sitio de datos abiertos de la Municipalidad de Providencia.~ [DEPRECATED]
- [Compras Transparentes](http://www.comprastransparentes.cl/api): Desarrollada en Falcon y Python, contiene todos los detalles de la API de Compras Transparentes que permite explorar las transacciones entre el Estado de Chile y las empresas, las cuales se efectúan a través de la plataforma de compras públicas.
- [ChileCompra](https://www.chilecompra.cl/api/): La API (Interfaz de Programación de Aplicaciones) de Mercado Público permite a desarrolladores y empresas acceder y consumir directamente datos de las compras públicas que realizan más de 1.000 entidades del Estado a través de la plataforma mercadopublico.cl. En particular accede a datos en tiempo real sobre licitaciones, órdenes de compra, compradores y proveedores.
- [Seguimiento de pedidos de Correos de Chile](https://github.com/josemontesp/correos-chile-npm): Módulo npm para hacer el seguimiento de uno o más pedidos de Correos de Chile.
- [Correos Chile Tracking API](https://www.aftership.com/docs/correos-chile-tracking-api): AfterShip Restful JSON APIs and webhooks allow developers to add Correos Chile tracking function easily. Support APIs Client Libraries for PHP, Java, Node.js, Python, .NET, Ruby.
- [Correos Chile API](https://www.easypost.com/correos-chile-api.html): EasyPost is a multi-carrier shipping solution. The EasyPost API is one integration point for 60+ carriers, including Correos Chile.
- [FeriadosApp](https://www.feriadosapp.com/api/): API sin restricciones y costos, que contiene todos los feriados legales de Chile.
- ~[Feriados legales de Chile](https://apis.digital.gob.cl/fl/): Esta Api te permitirá obtener los feriados legales de Chile.~ [DEPRECATED]
- [Feriados Chile — API](https://feriados-cl.netlify.app/): Consulta feriados oficiales para Chile años 2026, 2027.
- [Turnos de Farmacia](http://datos.gob.cl/dataset/farmacias-en-chile): URL para obtener en formato JSON el listado de farmacias del país y sus turnos nocturnos legales, directamente desde FARMANET del Ministerio de Salud.
- [WS para gestión de toma de muestras](https://tomademuestras.apidocs.openagora.org/): Caso de uso: Implementación de ejemplo de conexión y consumo de APIs REST para seguimiento y trazabilidad de muestras para SARS-COV-2 del Ministerio de Salud. [Enlace](https://github.com/jdeloshoyos/api-covid-minsal)
- [API REST del Congreso](http://congresorest.appspot.com/): Servicio Open Source y totalmente gratuito que mapea el contenido generado por el congreso para que desarrolladores puedan construir lo que deseen.
- [Archivo Transmisiones Convención Constitucional](https://convencion.tv/api/media?limit=0): API del sitio de streaming de la Convención Constitucional. Se puede usar el parámetro `limit=0` para obtener todos los videos.
- [Propilot API & MCP](https://propilot.ai/devs): API REST pública (OpenAPI) y servidor MCP Streamable HTTP (`https://propilot.ai/mcp`) con datos públicos estructurados de Chile y LatAm: empresas SII/RES, Diario Oficial, Bencina en Línea CNE, sueldos MiFuturo, Bonos PAD Fonasa, compras públicas ChileCompra, indicadores Banco Central y comparadores financieros CMF/SERNAC. Hasta 1.000 consultas diarias sin registro.


### Transporte

- ~[BIP](https://xor.cl/api/red/): Get your BIP balance, via xor.cl API.~ [DEPRECATED]
- [RedTransporteAPI](https://github.com/iiroak/RedTransporteAPI): API REST y CLI de transporte público de Santiago de Chile, con datos GTFS, paraderos, recorridos, planificación de viajes y predicciones en tiempo real. Requiere ser hosteada/desplegada para exponer el servicio HTTP.
- [RedTransporteMCP](https://github.com/iiroak/RedTransporteMCP): Servidor MCP de solo lectura para consultar RedTransporteAPI desde clientes de IA como ChatGPT, Claude, Codex u OpenCode. Requiere hostear/desplegar el servidor MCP y una instancia accesible por HTTPS; además consume una instancia hosteada de RedTransporteAPI.


### Economía

- [Indicadores económicos diarios](http://mindicador.cl/): Este es un servicio open source (web service) que entrega los principales indicadores económicos para Chile en formato JSON. Tanto los indicadores diarios como históricos para que desarrolladores puedan utilizarlos en sus aplicaciones o sitios web.
- [Indicadores económicos Chile](https://findic.cl/): API gratuita que entrega los principales indicadores económicos de Chile en formato JSON. Entrega resúmenes diarios y resultados históricos de cada indicador para usar libremente en aplicaciones o sitios web. También genera archivos CSV estáticos diarios para descarga, con todo el histórico de cada indicador.
- [Indicadores del Día](http://indicadoresdeldia.cl/pages/code/): Los indicadores que entregamos en el servicio, aparecen en el sitio del Banco Central de Chile (http://www.bcentral.cl/), estos datos son actualizados cada una hora y servidos en diferentes formatos como xml, json, csv y javascript.
- [API SBIF](http://api.sbif.cl/index.html): La API de SBIF permite obtener información de manera directa desde la base de datos del sitio web utilizando los servicios web provistos en esta plataforma.
- [Buda.com](https://api.buda.com/): La API REST de [Buda.com](https://www.buda.com/), exchange de criptomonedas por moneda local en Chile, Colombia, Perú y Argentina. Permite el manejo de ordenes de compra/venta, abonos/retiros e información del mercado en tiempo real.
- [BCI](https://apimarket.bci.cl/): API públicas del Banco de Crédito e Inversiones. Permite obtener información sobre cuentas, indicadores económicos, información del banco, entre otros.
- [queAFP](https://queafp.cl/api): API de datos de las AFP.
- [API CMF](https://api.cmfchile.cl): API de la "Comisión para el Mercado Financiero - Bancos e Instituciones Financieras" para obtener diversos datos de indicadores financieros y reportes bancarios de Chile, tanto al día como históricos en formato JSON y XML.
- [queTalMiAfp](https://www.quetalmiafp.cl/AccederCuotas): API de los valores de las cuotas de las AFP, gratuita.
- [API BDE: Bases de Datos Estadísticos del Banco Central](https://si3.bcentral.cl/estadisticas/Principal1/web_services/index.htm): API BDE del Banco Central de Chile. Se adjuntan códigos, manuales y documentación para el acceso, ejemplos utilizando Python, R y C#, así como la documentación de las APIs, junto a las condiciones de uso.
- [DolarApi.com](https://dolarapi.com/docs/chile/): API para obtener el precio del Dólar y otras Monedas en Chile.
- [Bolsa de Santiago API's](https://startup.bolsadesantiago.com/): Conoce las API que la Bolsa de Santiago tiene disponible para developers.
- [SII - Valores Económicos](https://zeus.sii.cl/admin/rss/sii_ind_rss.xml): RSS con valores diarios de dólar, UF y mensual de la UTM.
- [Toolrail](https://toolrail.dev/es): API y MCP con UF, UTM, conversión UF/CLP, validación de RUT, días hábiles y feriados de Chile. Demo gratuita sin cuenta; uso de producción pagado por llamada (x402).
- [API SII Chile - Webempresario](https://api-sii-chile.webempresario.com/documentacion/): Datos de más de 3.370.000 empresas chilenas por RUT desde el padrón del SII: razón social, actividades económicas, direcciones con coordenadas y vigencia. API REST en JSON y servidor MCP para Claude y ChatGPT. 25 consultas gratis al registrarse; luego paquetes prepago sin vencimiento.

### Medios de Pago

- [BIN Lookup](https://teriko.cl/bin-lookup): Buscador de BINs chilenos (y extranjeros) con información actualizada.
- [Khipu](https://khipu.com/page/api-para-integradores): API REST para crear cobros y recibir pagos con Khipu.
- [Flow](https://www.flow.cl/apiFlow.php): Flow es una plataforma de pagos online que te permite pagar y recibir pagos de cualquier persona usando tarjetas de credito o débito.
- [Kushki](https://docs.kushkipagos.com/api): Vende de forma global y recibe dinero en tu moneda local. Conecta distintos medios de pago en cada país con una sola integración.
- [Reveniu](https://docs.reveniu.com/): Con la API Reveniu puedes gestionar el cobro de suscripciones y pagos recurrentes de la forma más rápida y ad hoc al modelo de cobros de tu negocio.
- [Fintoc](https://docs.fintoc.com/reference/introduction): API para iniciación de pagos mediante transferencias bancarias, tarjetas y conciliación de movimientos.


### Sistemas de Alerta

- [Sismos Chile](https://api.gael.cloud/general/public/sismos): Últimos sismos en Chile.
- ~[API Sismología U. de Chile.](https://e.xor.cl/posts/apis/#api-sismolog%C3%ADa-u-de-chile): Scrapping de la página del Centro Sismológico Nacional de la U. de Chile, que permite obtener en un formato amigable información de los sismos de cualquier fecha.~ [DEPRECATED]
- [Chile Alerta - Api](https://github.com/TBMSP/ChileAlertaApi): Boletines de Tsunami en Chile, Últimos sismos en Chile y Últimos sismos en países específicos y el Mundo. Diferentes fuentes de información además de software gratuito en el sitio web de servicios de la App Chile Alerta.
- [api-sismologia-chile](https://api-sismologia-chile.herokuapp.com/): Últimos 15 sismos en Chile con sus respectivos mapas. Próximamente acceso a registros anteriores.


### Mapas / Geocodificación

- [API Planos.cl](http://apiplanos.amarillas.cl/): API Planos.cl de hibu está conformada por clases desarrolladas en lenguaje Javascript.
- [MiCodigoPostal.Fun API](https://micodigopostal.fun/developers/): API gratuita y pública para obtener el código postal de Chile por comuna y, opcionalmente, calle y número. Las direcciones se validan contra la fuente oficial y quedan guardadas, así que las consultas siguientes responden casi al instante. También ofrece búsqueda inversa desde coordenadas, las 16 regiones y 346 comunas del país, y documentación OpenAPI/Swagger. No requiere autenticación ni API key.
- ~[API de Mapas y Geocodificación de Mapcity](http://api.mapcity.com/docs/tutorial.php): La API de MapCity es una extensión de Openlayers y ExtCore. Los tipos básicos de la API y los controles son derivados de los tipos y controles de OpenLayers, por lo tanto la mayoría de las funciones de OpenLayers aplican a las funciones de la API.~ [DEPRECATED]


### Entretención y ocio

- [Horóscopo devsChile](https://horoscopo.devschile.cl/): API y bot de horóscopo diario en español neutro para la comunidad devsChile: la versión clásica y la versión developer, generadas por IA cada día. Versión libre y versión de pago.


### Clima

- ~[API Tiempo Meteored.cl](http://api.meteored.cl/): La Api de Meteored.cl es una aplicación con la que usted puede obtener la predicción meteorológica de las localidades que desee a diario.~ [DEPRECATED]
- [JSON Calidad del Aire Chile](https://sinca.mma.gob.cl/index.php/json/listadomapa2k19/): El Sistema de Información Nacional de Calidad del Aire provee este JSON donde muestran información en tiempo real de las estaciones de todo el país.
- [API de Climatología de la Dirección Meteorológica de Chile](https://climatologia.meteochile.gob.cl): Proporciona datos meteorológicos en tiempo real y registros históricos de estaciones automáticas en Chile, accesibles en formato JSON para integración en aplicaciones.
- [API de ARClim (Atlas de Riesgo Climático)](https://arclim.mma.gob.cl/atlas/api/): Ofrece acceso a indicadores climáticos históricos y proyectados, junto con capas geográficas y atributos asociados, facilitando análisis de riesgos climáticos en Chile.
- [API de RedMeteo (Red Meteorológica Aficionada de Chile)](https://redmeteo.cl/api.html):Permite obtener observaciones meteorológicas recientes y metadatos básicos de estaciones ciudadanas en Chile, actualizados cada 5 minutos en formatos JSON o CSV.

### Otros
-  ~[Rutificador](https://rutificador.porsilapongo.cl/):	Pequeño servicio REST que nos permite obtener los datos de una persona buscando a través de su nombre o rut.~ [DEPRECATED]
-  ~[RAE](https://rae.porsilapongo.cl/): Api-REST que extrae informacion desde la RAE (Real Academia española) el significado de una palabra.~ [DEPRECATED]
-  ~[ByPassCors](https://bypasscors.porsilapongo.cl/): Crea una solicitud http la cual incluye los encabezados CORS en la respuesta con el fin de bypasear y/o saltar los bloqueos de extraccion de datos.~ [DEPRECATED]

- [🇨🇱 Chilean Birds 🐦 ](https://aves.ninjas.cl/api/birds): API con información sobre Aves de Chile usando datos de [Buscaves.cl](http://buscaves.cl/).
-  ~[LibreAPI](https://libreapi.cl): LibreAPI es una API multipropósito, gratuita y de código abierto que ofrece busqueda de RUTs, información meteorológica, conversión de divisas, datos económicos y más. Docs [EN](http://docs.libreapi.cl/en/)/[ES](http://docs.libreapi.cl/es/).~ [DEPRECATED]
- [🐶🐇 Plataforma de adopción animal 🐾 Huachitos](https://huachitos.cl/docs):  API abierta con listado de los animales disponibles para adopción, encontrados o perdidos y los equipos públicos en la plataforma, ofreciendo distintos endpoints por región, comuna o equipo/fundación.
- [Un montón de API de uso libre](https://api.boostr.cl/): Accede libremente y de forma gratuita a muchas API útiles.
