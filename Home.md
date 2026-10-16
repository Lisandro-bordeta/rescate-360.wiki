# INFORME DEL PROYECTO RESCATE360
## Aplicación de localización y coordinación de emergencias ante catástrofes naturales

### 1. Introducción

Rescate360 es una propuesta de aplicación móvil y plataforma digital diseñada para mejorar la respuesta ante catástrofes naturales, como inundaciones, terremotos y deslizamientos de tierra. Su objetivo principal es facilitar la localización de civiles afectados, agilizar las solicitudes de ayuda y mejorar la coordinación entre los servicios de emergencia.

Durante una catástrofe, las autoridades pueden enfrentarse a dificultades para identificar a las personas que necesitan asistencia, conocer su ubicación exacta y organizar los recursos disponibles. Estas dificultades aumentan cuando las comunicaciones se interrumpen, las calles quedan bloqueadas o grandes sectores de una localidad resultan inaccesibles.

Frente a esta problemática, Rescate360 propone integrar la geolocalización, las comunicaciones digitales, los mapas interactivos y la gestión centralizada de incidentes en un mismo sistema.

### 2. Objetivo general

Desarrollar una herramienta tecnológica que permita registrar y localizar a personas que necesitan asistencia, transmitir solicitudes de emergencia y proporcionar a los organismos de respuesta información organizada para mejorar la coordinación de los operativos de rescate.

### 3. Objetivos específicos

- Facilitar que los civiles comuniquen rápidamente que necesitan ayuda.
- Obtener y transmitir su ubicación geográfica con los permisos correspondientes.
- Permitir que los operadores visualicen las solicitudes de emergencia en un mapa centralizado.
- Organizar los incidentes según su estado y las necesidades declaradas.
- Facilitar la asignación de equipos de rescate a las emergencias registradas.
- Incorporar información meteorológica e hidrológica procedente de fuentes confiables.
- Investigar alternativas de comunicación para situaciones en las que no haya conexión a Internet.
- Reducir las dificultades de coordinación y mejorar la disponibilidad de información durante las operaciones.

### 4. Descripción general de la aplicación

Rescate360 estará compuesto por tres elementos principales: una aplicación móvil para los civiles, un panel de operaciones para los servicios de emergencia y un servidor central encargado de procesar y almacenar la información.

La aplicación móvil permitirá que una persona se registre, autorice el uso de su ubicación y solicite asistencia cuando lo necesite. El panel de operaciones permitirá que el personal autorizado consulte los incidentes, observe las ubicaciones disponibles y coordine la respuesta.

El servidor conectará ambos componentes, validará los datos recibidos y mantendrá actualizada la información de los incidentes.

Además, el sistema estará diseñado para incorporar, en una etapa posterior, dispositivos físicos de localización que puedan funcionar de manera independiente del teléfono celular.

### 5. Funcionamiento de la aplicación para los civiles

La primera parte del sistema estará destinada a las personas que se encuentren en una zona afectada por una catástrofe.

**Registro de usuarios:** las personas podrán crear una cuenta y completar los datos básicos necesarios para utilizar la aplicación. También podrán registrar un contacto de emergencia de manera opcional.

**Ubicación geográfica:** con la autorización del usuario, la aplicación utilizará los servicios de localización del teléfono para obtener sus coordenadas. También registrará la hora de la medición y la precisión estimada, cuando estos datos estén disponibles.

**Botón SOS:** la pantalla principal contará con un botón de emergencia que permitirá generar una solicitud de asistencia. La persona podrá indicar el tipo de situación que atraviesa, por ejemplo, una inundación, un derrumbe, una necesidad de evacuación o una emergencia médica.

**Envío de la solicitud:** cuando exista conexión, la aplicación transmitirá la solicitud al servidor. El sistema mostrará si el mensaje fue enviado, recibido o quedó pendiente por falta de conectividad.

**Seguimiento de la solicitud:** el usuario podrá consultar el estado de su incidente y recibir actualizaciones cuando el sistema tenga habilitadas las notificaciones correspondientes.

**Información de emergencia:** la aplicación también podrá mostrar alertas oficiales, refugios registrados y otra información útil para la población afectada.

El uso de la ubicación deberá ser transparente y estar sujeto a los permisos y controles correspondientes. La aplicación no realizará un seguimiento oculto de las personas.

### 6. Sistema de localización de civiles

Una de las funciones más importantes de Rescate360 será facilitar que los servicios de emergencia encuentren físicamente a una persona que haya solicitado ayuda.

El sistema utilizará inicialmente la geolocalización del teléfono celular. Mediante señales de satélites de navegación y otros recursos de posicionamiento disponibles, el dispositivo podrá calcular su ubicación geográfica.

Las coordenadas obtenidas se transmitirán al servidor mediante Internet, cuando exista conectividad. El centro de operaciones podrá visualizarlas en un mapa y utilizarlas como referencia para coordinar la búsqueda.

Cada ubicación deberá acompañarse de información temporal y de precisión. Esto permitirá distinguir una posición reciente de otra que fue registrada antes de una interrupción de las comunicaciones.

La aplicación no garantizará una ubicación exacta en todas las circunstancias. Los edificios, los escombros, las condiciones ambientales y la disponibilidad de señales pueden afectar la precisión del posicionamiento.

### 7. Incorporación de un localizador físico

Como una mejora importante del proyecto, se propone desarrollar un pequeño dispositivo electrónico que pueda llevar una persona consigo, por ejemplo, en una pulsera, un colgante o un elemento personal.

Este localizador tendría una batería propia y podría integrar los siguientes componentes:

- Un receptor GNSS para obtener coordenadas geográficas.
- Un módulo de radio LoRa para transmitir mensajes cortos a una estación receptora compatible.
- Un botón SOS físico para solicitar ayuda.
- Un identificador único que permita asociar el dispositivo con un registro de emergencia.
- Un indicador del estado de funcionamiento, cuando el hardware lo permita.

Si la persona activa el botón de emergencia, el dispositivo intentará obtener una ubicación y transmitir un mensaje con su identificador y las coordenadas disponibles.

Una estación receptora compatible podría recibir ese mensaje y retransmitirlo al sistema central cuando disponga de conectividad. De esta manera, se podría estudiar una alternativa a la transmisión directa mediante redes celulares.

Es importante aclarar que LoRa no garantiza comunicación a cualquier distancia. Para que el sistema funcione se necesitarían estaciones receptoras, cobertura de radio adecuada y pruebas de funcionamiento en el terreno.

El localizador también tendría limitaciones: si no logra obtener coordenadas o no existe una vía de comunicación con los receptores, no podrá garantizar que la posición llegue al centro de operaciones.

### 8. Panel de operaciones para los servicios de emergencia

La segunda parte del sistema será un panel web destinado a operadores, coordinadores y personal autorizado.

Su función principal será centralizar la información de los incidentes y facilitar la organización de los operativos.

El panel incluirá un mapa interactivo en el que se podrán visualizar las solicitudes de ayuda, las ubicaciones recibidas, los refugios registrados y los equipos de rescate disponibles.

Al seleccionar un incidente, el operador podrá consultar su identificador, el tipo de emergencia, la hora de creación, la última ubicación recibida y las necesidades de asistencia declaradas.

También podrá modificar el estado de una solicitud y asignarla a un equipo de rescate.

Los incidentes podrán organizarse en diferentes estados, como recibido, pendiente de revisión, asignado, equipo en camino, en atención y resuelto.

El sistema registrará los cambios realizados por los operadores para mantener un historial de las acciones y facilitar la coordinación.

La asignación de un equipo no significará automáticamente que este recibió la orden o que ya llegó al lugar. Esas acciones deberán confirmarse mediante los mecanismos de comunicación que estén efectivamente disponibles.

### 9. Comunicación durante una catástrofe

La conectividad representa uno de los principales desafíos de la propuesta.

En condiciones normales, Rescate360 utilizará Internet mediante las redes celulares o una conexión Wi-Fi para transmitir la información entre los teléfonos, el servidor y el panel de operaciones.

Sin embargo, una catástrofe puede provocar cortes de energía, daños en las antenas y pérdida de conectividad.

Por ese motivo, se propone desarrollar un sistema que contemple tres escenarios:

**Primer escenario: conectividad disponible.** Las solicitudes y ubicaciones se enviarán directamente al servidor, y el panel podrá actualizarse en tiempo real.

**Segundo escenario: conectividad interrumpida.** La aplicación guardará localmente las solicitudes pendientes y tratará de transmitirlas cuando vuelva la conexión. En este escenario, la información almacenada no llegará automáticamente a los rescatistas mientras no exista un canal de comunicación.

**Tercer escenario: comunicación alternativa.** Los localizadores físicos y las estaciones receptoras LoRa podrán evaluarse como una vía complementaria para transmitir mensajes sin depender directamente de Internet. También podrán estudiarse equipos de comunicación satelital y otros medios utilizados por los servicios de emergencia.

Estas alternativas requerirán hardware compatible, infraestructura, pruebas y coordinación con los organismos responsables.

### 10. Integración con información meteorológica e hidrológica

Rescate360 podrá incorporar información de organismos oficiales para proporcionar contexto sobre las condiciones de las zonas afectadas.

Entre las fuentes que se podrían investigar se encuentran el Servicio Meteorológico Nacional y el Instituto Nacional del Agua de Argentina.

La integración podría permitir visualizar alertas meteorológicas, información hidrológica disponible y avisos relacionados con fenómenos que puedan afectar a una localidad.

Los datos deberán mostrar su fuente y la hora de actualización, para que los operadores puedan evaluar su vigencia.

En una etapa posterior, esta información podría combinarse con los incidentes registrados para facilitar la identificación de sectores que requieren una evaluación prioritaria.

No obstante, la aplicación no deberá presentar predicciones como certezas ni determinar por sí sola que una ruta es segura. La información tendrá que ser evaluada junto con los datos disponibles y los criterios de los responsables de la emergencia.

### 11. Gestión de incidentes y recursos

Además de localizar personas, el sistema buscará mejorar la organización de la respuesta.

Cada solicitud tendrá un registro propio y podrá asociarse a un equipo de rescate, una ubicación y un conjunto de necesidades declaradas.

El panel permitirá consultar cuántos incidentes están pendientes, cuántos tienen un equipo asignado y cuáles se encuentran en atención.

También se podrán registrar refugios, su ubicación y su disponibilidad cuando esta información haya sido verificada.

En futuras versiones se podrá incorporar una gestión más avanzada de recursos, como vehículos, equipos médicos y estaciones receptoras.

El objetivo será proporcionar una visión común de la situación para que los responsables puedan distribuir los recursos de manera más organizada.

### 12. Tecnologías propuestas

Para desarrollar el proyecto se propone utilizar tecnologías que permitan construir una aplicación móvil, un servidor y un panel web.

**Flutter y Dart:** se utilizarán para crear la aplicación móvil, con una base de código que permita desarrollar para Android y, si se requiere, iOS.

**Geolocator:** permitirá obtener la ubicación del dispositivo y consultar información sobre su precisión.

**Flutter Map y OpenStreetMap:** se utilizarán para representar ubicaciones, incidentes y refugios en mapas interactivos.

**FastAPI y Python:** constituirán la base del servidor, encargado de recibir solicitudes, validar los datos y gestionar las operaciones.

**PostgreSQL y PostGIS:** permitirán almacenar información de incidentes y realizar consultas geográficas.

**WebSockets:** facilitarán la actualización del panel cuando se reciban nuevas solicitudes o cambien los estados de los incidentes.

**ESP32, GNSS y LoRa:** se investigarán para construir el prototipo de localizador físico y su sistema de comunicación.

Estas tecnologías constituyen una propuesta inicial y deberán validarse durante el desarrollo. La integración definitiva dependerá de las características del hardware, los servicios externos y las pruebas realizadas.

### 13. Seguridad y protección de los datos

Como la aplicación manejará información de ubicación y situaciones de vulnerabilidad, será necesario aplicar medidas de seguridad desde el comienzo.

Los datos personales solo estarán disponibles para las personas autorizadas. Los civiles no podrán consultar las ubicaciones de otros usuarios y el panel operativo requerirá autenticación.

El sistema deberá proteger las credenciales, utilizar conexiones cifradas en los entornos desplegados y registrar las acciones relevantes de los operadores.

También deberá limitar la recopilación de información a los datos necesarios para el funcionamiento del sistema.

La ubicación se compartirá con autorización y de acuerdo con las condiciones informadas al usuario. Se establecerán políticas para eliminar o anonimizar los datos cuando dejen de ser necesarios.

Para las demostraciones se utilizarán datos ficticios, evitando exponer información personal real.

### 14. Etapas de desarrollo

El proyecto se organizará en etapas para facilitar su implementación y evaluación.

**Primera etapa: aplicación básica.** Se desarrollarán el registro, la ubicación autorizada, el botón SOS y la creación de solicitudes.

**Segunda etapa: panel de operaciones.** Se implementarán el mapa, la consulta de incidentes, los estados y la asignación de equipos.

**Tercera etapa: conectividad limitada.** Se incorporarán el almacenamiento local, los reintentos de transmisión y la identificación de ubicaciones desactualizadas.

**Cuarta etapa: localizador físico.** Se desarrollará un prototipo con receptor GNSS, comunicación LoRa y una estación receptora de prueba.

**Quinta etapa: información externa.** Se investigarán e implementarán las integraciones meteorológicas e hidrológicas disponibles.

**Sexta etapa: pruebas y evaluación.** Se simularán diferentes escenarios para comprobar el funcionamiento, la seguridad, la comunicación y la facilidad de uso.

### 15. Limitaciones y desafíos

Rescate360 será una herramienta de apoyo para la gestión de emergencias, no un reemplazo de los servicios de rescate ni de sus sistemas profesionales.

Entre sus principales desafíos se encuentran la disponibilidad de conectividad, la precisión de la geolocalización, la autonomía de los dispositivos, la instalación de estaciones receptoras y la integración con sistemas utilizados por los organismos públicos.

También será necesario comprobar que la información recibida sea confiable y que las ubicaciones antiguas no se confundan con posiciones actuales.

El sistema deberá ser probado en condiciones controladas antes de considerar su utilización durante emergencias reales. Su implementación operativa requerirá validación técnica, medidas de seguridad y coordinación con las autoridades competentes.

### 16. Resultados esperados

Se espera que el prototipo permita demostrar un procedimiento de asistencia más organizado, desde que una persona genera una solicitud hasta que un operador la visualiza y asigna un equipo.

Entre los resultados esperados se encuentran:

- Centralización de las solicitudes de ayuda.
- Visualización geográfica de los incidentes.
- Mejor seguimiento del estado de las operaciones.
- Mayor disponibilidad de información para los responsables.
- Evaluación de alternativas de comunicación ante fallas de conectividad.
- Posibilidad de incorporar localizadores físicos y fuentes oficiales de información.

Los beneficios reales deberán evaluarse mediante pruebas, indicadores de funcionamiento y simulaciones representativas.

### 17. Conclusión

Rescate360 propone integrar herramientas digitales para abordar uno de los problemas más importantes durante una catástrofe natural: localizar a las personas afectadas y coordinar la asistencia que necesitan.

La combinación de una aplicación móvil, un panel operativo y una infraestructura de comunicación permitiría centralizar solicitudes de ayuda, consultar ubicaciones disponibles y organizar la respuesta de los equipos de emergencia.

La incorporación futura de localizadores físicos con GNSS y LoRa podría ampliar las alternativas de comunicación cuando las redes habituales fallen, siempre que exista infraestructura receptora adecuada.

En conclusión, Rescate360 busca aportar una solución tecnológica que mejore la organización y la disponibilidad de información durante las catástrofes. Su desarrollo progresivo, las pruebas controladas y la colaboración con los organismos de emergencia serán fundamentales para evaluar su utilidad y determinar las condiciones necesarias para una implementación real.