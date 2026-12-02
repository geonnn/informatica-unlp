# Práctica 9
# Capa de Enlace

## 1. ¿Qué función cumple la capa de enlace? Indique qué servicios presta esta capa.

---
### **1. ¿Qué función cumple la capa de enlace?**

La **capa de enlace de datos** (Capa 2 del modelo OSI / nivel de enlace en el modelo TCP/IP) tiene como responsabilidad fundamental **transferir datagramas de la capa de red desde un nodo hacia otro nodo adyacente (físicamente conectado) a través de un canal o enlace de comunicación individual (_link_)**.

- **Alcance de la comunicación:**  
    A diferencia de la capa de red (que provee comunicación lógica extremo a extremo entre hosts origen y destino) y la de transporte (que conecta procesos de aplicación), la capa de enlace opera **salto a salto (_hop-by-hop_) entre interfaces y nodos vecinos contiguos** (por ejemplo: host a switch, switch a router, o router a router).
- **Unidad de Datos de Protocolo (PDU):**  
    La PDU de esta capa se denomina **trama (_frame_)**, la cual encapsula al datagrama IP agregando una cabecera (_header_) y una cola (_trailer_).

---
### **2. Servicios que presta la Capa de Enlace**

Los servicios específicos varían según la tecnología o protocolo de enlace implementado (por ejemplo, Ethernet, Wi-Fi 802.11 o PPP), pero los principales servicios que puede prestar son:

#### **a. Entramado (_Framing_)**
- Encapsula el datagrama recibido desde la capa de red dentro de una **trama de enlace**.
- Agrega un **encabezado (_header_)** y una **cola (_trailer_)**, definiendo la estructura de campos, delimitadores de inicio y fin de trama, y la longitud de los datos.

#### **b. Acceso al medio (_Link Access / Medium Access Control - MAC_)**
- Regula y coordina la transmisión de tramas a través del enlace físico, lo cual es crítico en **medios compartidos o de difusión (_broadcast links_)** para evitar o gestionar colisiones (utilizando protocolos de acceso al medio como CSMA/CD en Ethernet o CSMA/CA en Wi-Fi).
- Provee **direccionamiento físico o de hardware (direcciones MAC)** dentro de los encabezados para identificar de manera unívoca al transmisor y al receptor en el segmento local.

#### **c. Entrega confiable (_Reliable Delivery_)**
- Garantiza que cada datagrama viaje a través del enlace libre de errores mediante acuses de recibo (ACKs) y retransmisiones locales.
- **Aclaración importante:** Rara vez se utiliza en medios cableados de muy baja tasa de error (como fibra óptica o pares trenzados Ethernet) para no sumar sobrecarga innecesaria; sin embargo, es un servicio común y esencial en **enlaces inalámbricos (como IEEE 802.11 Wi-Fi)**, donde las interferencias y pérdidas son elevadas.

#### **d. Control de flujo (_Flow Control_)**
- Mecanismo de sincronización y acuerdo entre los nodos emisor y receptor adyacentes para **evitar que un emisor rápido desborde la capacidad de memoria intermedia (_buffers_) o de procesamiento del receptor local**.

#### **e. Detección de errores (_Error Detection_)**
- Permite detectar alteraciones de bits producidas por ruido electromagnético o atenuación de la señal en el medio físico.
- El emisor incluye bits de control de redundancia (típicamente **CRC / FCS - _Cyclic Redundancy Check_**) en la cola de la trama.
- Al recibirla, el receptor recalcula el código: si detecta errores, **descarta la trama** o solicita retransmisión.

#### **f. Corrección de errores (_Forward Error Correction - FEC_)**
- Permite al receptor no solo detectar la presencia de errores en la trama, sino **identificar exactamente la posición de los bits erróneos y corregirlos localmente** sin necesidad de solicitar una retransmisión.

#### **g. Modos de transmisión dúplex**
- Define si los nodos en los extremos del enlace pueden transmitir y recibir simultáneamente (**Full-Duplex**, como en Ethernet conmutado por switch) o en un sentido a la vez (**Half-Duplex**, como en topologías con hub o canales inalámbricos).

---
## 2. Compare los servicios de la capa de enlace con los de la capa de transporte.

Aunque ambas capas implementan mecanismos conceptualmente semejantes (como control de flujo, detección de errores y transferencia confiable), **su alcance, el lugar donde se ejecutan y sus objetivos de diseño son sustancialmente distintos**:

---
### **1. Alcance de la comunicación (_Scope_)**

- **Capa de Enlace:**  
    Proporciona comunicación local **salto a salto (_hop-by-hop_) entre dos nodos adyacentes directamente conectados** a través de un canal o enlace físico común (por ejemplo, de un host a un switch, o entre dos routers vecinos).
- **Capa de Transporte:**  
    Proporciona comunicación lógica **extremo a extremo (_end-to-end / process-to-process_) entre procesos de aplicación** que se ejecutan en los sistemas terminales (_hosts_) origen y destino, de forma totalmente transparente e independiente de la cantidad de saltos intermedios.

---
### **2. Dónde se implementa en la red**

- **Capa de Enlace:**  
    Está presente y se ejecuta en **todos y cada uno de los dispositivos e interfaces de la red**: hosts emisores y receptores, routers (en cada una de sus interfaces físicas) y switches de Capa 2. Se implementa mayoritariamente en hardware/firmware dentro del adaptador de red (_NIC_).
- **Capa de Transporte:**  
    Se ejecuta **exclusivamente en los sistemas terminales (_hosts_ en los extremos)**. Los routers y switches que conforman el núcleo de la red (_network core_) conmutan datagramas y tramas sin inspeccionar ni mantener estado de los protocolos de transporte.

---
### **3. Detección de errores**

- **Capa de Enlace:**  
    Diseñada para detectar errores físicos provocados por ruido electromagnético y atenuación de la señal en el canal. Utiliza mecanismos de alta robustez basados en hardware mediante códigos de redundancia cíclica (**CRC / FCS - _Frame Check Sequence_**), capaces de detectar ráfagas consecutivas de bits alterados en la trama.
- **Capa de Transporte:**  
    Diseñada para detectar corrupciones que hayan sobrevivido a las capas inferiores o que hayan ocurrido en la memoria de los routers intermedios. Utiliza el algoritmo de **Checksum de Internet** (suma en complemento a 1 de 16 bits), el cual es computacionalmente liviano y fácil de procesar por software en la CPU del host.

---
### **4. Entrega confiable y control de errores (_Reliable Data Transfer_)**

- **Capa de Enlace:**  
    La entrega confiable es **opcional y dependiente del medio**:
    - En enlaces cableados de baja tasa de error de bit (como Ethernet o fibra óptica), **no se implementa confiabilidad** para no añadir sobrecarga innecesaria.
    - Se reserva casi exclusivamente para **enlaces con alta tasa de pérdida (como IEEE 802.11 Wi-Fi o enlaces satelitales)**, donde las retransmisiones locales evitan el alto costo de esperar un reenvío extremo a extremo.
- **Capa de Transporte:**  
    Protocolos como **TCP proveen una garantía formal de entrega confiable, sin pérdidas, sin duplicados y en estricto orden extremo a extremo (_End-to-End Argument_)**, abstrayendo por completo a la aplicación de la naturaleza no confiable de la red IP subyacente.

---
### **5. Control de flujo (_Flow Control_)**

- **Capa de Enlace:**  
    Sincroniza la velocidad de transmisión entre **dos interfaces adyacentes inmediatas** para evitar que un nodo sature el buffer de recepción de su vecino directo en el enlace físico (por ejemplo, mediante tramas _Pause_ de Ethernet).
- **Capa de Transporte:**  
    Controla el flujo **extremo a extremo**: el emisor TCP regula su tasa de envío para **no desbordar el búfer de recepción del proceso de la aplicación remota**, comunicando dinámicamente la ventana disponible a través del campo `rwnd` (_Receive Window_) en los segmentos TCP.

---
### **6. Control de congestión (_Congestion Control_)**

- **Capa de Enlace:**  
    **No implementa control de congestión de red**. Carece de visión global para determinar si el núcleo de Internet está saturado; únicamente actúa de forma local sobre su propio enlace físico.
- **Capa de Transporte:**  
    Es un servicio fundamental de **TCP**. Modula activamente el tamaño de la ventana de congestión (`cwnd`) a través de algoritmos como _Slow Start_, _Congestion Avoidance_ y _Fast Recovery_, con el objetivo de prevenir el colapso por saturación de los buffers de los routers en el núcleo de la red.

---
### **7. Direccionamiento y Multiplexación**

- **Capa de Enlace:**  
    Identifica interfaces físicas de red en un mismo segmento local mediante **direcciones MAC (direcciones de hardware planas de 48 bits)**.
- **Capa de Transporte:**  
    Distingue y multiplexa flujos hacia múltiples aplicaciones o procesos en ejecución dentro del mismo host mediante **números de puerto (16 bits)** asociados a _sockets_.

---
### **Cuadro Comparativo Resumen**

|Servicio / Criterio|Capa de Enlace (Capa 2)|Capa de Transporte (Capa 4)|
|:--|:--|:--|
|**Alcance**|Salto a salto (**Hop-by-hop** entre nodos adyacentes).|Extremo a extremo (**End-to-end / Process-to-process**).|
|**Dispositivos donde corre**|Hosts, routers (en c/u de sus interfaces) y switches.|Únicamente en los sistemas terminales (**Hosts**).|
|**Unidad de datos (PDU)**|**Trama (_Frame_)**.|**Segmento** (TCP) o **Datagrama** (UDP).|
|**Detección de errores**|Fuerte en hardware (**CRC / FCS**).|Ligero en software (**Checksum** de Internet).|
|**Entrega confiable**|Opcional (solo en medios ruidosos como Wi-Fi).|Totalmente garantizada en TCP (independiente del medio).|
|**Control de flujo**|Local entre dos tarjetas de red contiguas.|Extremo a extremo (protege el búfer del socket receptor).|
|**Control de congestión**|No posee.|Central en TCP (`cwnd` y algoritmos de congestión).|
|**Direccionamiento / MUX**|**Dirección MAC** (identifica interfaces en la LAN).|**Puertos** (identifican procesos / sockets en el host).|

---
## 3. Direccionamiento Ethernet:
- ¿Cómo se identifican dos máquinas en una red Ethernet?
- ¿Cómo se llaman y qué características poseen estas direcciones?
- ¿Cuál es la dirección de broadcast en la capa de enlace? ¿Qué función cumple?

---
### **1. ¿Cómo se identifican dos máquinas en una red Ethernet?**

En una red de área local Ethernet, las máquinas (más específicamente, sus interfaces o adaptadores de red / NIC) se identifican **mediante sus direcciones físicas de capa de enlace, conocidas como direcciones MAC (_Media Access Control_)**.

- **Diferencia con el direccionamiento IP:**  
    Mientras que las direcciones IP (Capa 3) identifican la ubicación lógica de un host en la interred y cambian si el equipo se conecta a otra subred, **la comunicación física local dentro del mismo segmento Ethernet requiere obligatoriamente colocar en la cabecera de la trama la dirección MAC de la interfaz de destino**.
- **Resolución:**  
    Cuando un host conoce la dirección IP local de otra máquina pero necesita enviarle una trama, utiliza el protocolo **ARP (_Address Resolution Protocol_)** para descubrir la dirección MAC asociada a esa IP en el enlace.

---
### **2. ¿Cómo se llaman y qué características poseen estas direcciones?**

Estas direcciones se denominan **direcciones MAC (_Media Access Control Address_)**, también llamadas **direcciones físicas**, **direcciones de hardware** o **direcciones IEEE 802 / MAC-48 / EUI-48**.

#### **Principales características:**

- **Longitud y formato:**  
    Tienen una longitud fija de **48 bits (6 bytes)**. Suelen representarse en **notación hexadecimal**, agrupadas en seis pares de dígitos separados por dos puntos (`02:1A:2B:3C:4D:5E`) o por guiones (`1A-2F-BB-70-09-AD`), o bien en tres bloques de cuatro dígitos (`aaaa.aa11.1111`).
- **Estructura plana (no jerárquica):**  
    A diferencia de las direcciones IP (que tienen una estructura jerárquica de red/subred/host que depende de la topología), **el espacio de direcciones MAC es plano**. La dirección pertenece a la interfaz física; si una computadora se traslada físicamente de una red a otra, conserva intacta su dirección MAC.
- **Asignación y unicidad global:**  
    Las direcciones vienen pregrabadas de fábrica en la memoria ROM/EEPROM del adaptador de red (_burned-in address_). Para asegurar que no existan dos tarjetas con la misma dirección en el mundo, el espacio es administrado por el **IEEE**:
    - **Primeros 24 bits (3 bytes):** Identificador Único de Organización (**OUI - _Organizationally Unique Identifier_**), asignado por el IEEE a cada fabricante de hardware.
    - **Últimos 24 bits (3 bytes):** Número de serie secuencial asignado por el propio fabricante a cada interfaz producida.

---
### **3. ¿Cuál es la dirección de broadcast en la capa de enlace? ¿Qué función cumple?**

#### **A. Valor de la dirección:**

La dirección de broadcast de Ethernet está formada por **48 bits en `1` consecutivos**, lo que en notación hexadecimal equivale a:  
\[\mathbf{FF:FF:FF:FF:FF:FF} \quad \text{(o } \text{ff:ff:ff:ff:ff:ff}\text{ / } \text{ffff.ffff.ffff}\text{)}\]

#### **B. Función que cumple:**

- **Difusión a todos los nodos de la LAN:**  
    Cuando una trama Ethernet lleva como MAC destino `FF:FF:FF:FF:FF:FF`, **todos los adaptadores de red conectados al dominio de broadcast local la reciben, la desencapsulan y entregan su carga útil a la capa de red**. Ningún adaptador la descarta en hardware por no coincidir con su propia MAC.
- **Distribución en switches:**  
    Al recibir una trama con MAC destino de broadcast, los switches de Capa 2 ejecutan un proceso de inundación (**flooding**), **reenviándola por todos sus puertos activos excepto por el puerto por donde ingresó**.
- **Soporte de protocolos fundamentales:**  
    Es indispensable para protocolos de descubrimiento y configuración donde el host emisor no conoce aún a su destinatario:
    - **Solicitudes ARP (_ARP Request_):** Una PC difunde un _broadcast_ preguntando _"¿Quién tiene la IP X? Respóndame a mí"_ para que el dueño de esa IP le responda de forma directa (unicast) con su MAC.
    - **Descubrimiento DHCP (_DHCP Discover_):** Un equipo que arranca sin IP emite una trama de broadcast solicitando configuración a cualquier servidor DHCP activo en el segmento.

---
## 4. Sobre los dispositivos de capa de enlace:
- Enumere dispositivos de capa de enlace y explique sus diferencias.
- ¿Qué es una colisión?
- ¿Qué dispositivos dividen dominios de broadcast?
- ¿Qué dispositivos dividen dominios de colisión?

---
### **1. Dispositivos de capa de enlace y sus diferencias**

En el ámbito de las redes locales Ethernet se distinguen los siguientes dispositivos de interconexión:

- **Bridge (Puente):**
    - **Capa en la que opera:** Capa 2 (Enlace de datos).
    - **Características:** Dispositivo típicamente de **pocos puertos (generalmente 2)** implementado por **software**.
    - **Función:** Se diseñó históricamente para interconectar dos segmentos físicos de red, pudiendo adaptar tecnologías de nivel físico distintas (por ejemplo, 10Base2 coaxial y 10BaseT de par trenzado). Inspecciona las direcciones MAC de origen y destino de cada trama para filtrar o reenviar paquetes, dividiendo así dominios de colisión.
      
- **Switch (Conmutador):**
    - **Capa en la que opera:** Capa 2 (Enlace de datos).
    - **Características:** Es esencialmente un **bridge multipuerto de alto rendimiento** donde la lógica de reenvío y conmutación se ejecuta por **hardware dedicado (chips ASIC)**. Trabaja con la misma tecnología de enlace y física en cada puerto.
    - **Función:** Realiza **micro-segmentación** (cada puerto constituye un dominio de colisión independiente y dedicado). Opera en modo **Full-Duplex (FDX)**, eliminando las colisiones en los enlaces directos punto a punto con los hosts. Aprende dinámicamente las direcciones MAC asociadas a cada puerto en su tabla de conmutación (tabla CAM) para conmutar tramas unicast únicamente al puerto de destino correspondiente y filtrar el resto.

---
#### **Dispositivos adyacentes para contextualizar las diferencias:**

- **Hub / Repetidor (Capa 1 - Física):**  
    No es un dispositivo de capa de enlace, sino un amplificador/repetidor digital a nivel de bits. Reenvía indiscriminadamente cualquier señal eléctrica recibida por un puerto hacia todos los demás puertos. **No inspecciona cabeceras MAC ni tramas; une y extiende el dominio de colisiones**.
- **Router (Capa 3 - Red):**  
    Interconecta redes lógicas distintas a nivel IP. Toma decisiones de reenvío basándose en direcciones de capa de red y tablas de ruteo. **Delimita y separa dominios de broadcast**.

---
### **2. ¿Qué es una colisión?**

- **Definición:**  
    Una **colisión** es la superposición o choque destructivo de dos o más señales electromagnéticas simultáneas transmitidas por diferentes estaciones a través de un **medio físico compartido (_shared medium_ o canal de difusión)**.
- **Causa:**  
    Ocurre en enlaces que operan en modo **Half-Duplex** (por ejemplo, redes con cable coaxial o conectadas mediante hubs) cuando dos nodos detectan el canal libre e inician la transmisión de tramas al mismo tiempo o dentro de la ventana de tiempo de propagación.
- **Consecuencia:**  
    Las señales se interfieren entre sí, alterando los voltajes y corrompiendo los bits de las tramas. Los transmisores detectan la colisión (mediante mecanismos como CSMA/CD en Ethernet cableado), abortan la transmisión, emiten una señal de refuerzo de colisión (_JAM signal_) y esperan un tiempo aleatorio (_backoff_) antes de reintentar la transmisión.

---
### **3. ¿Qué dispositivos dividen dominios de broadcast?**

- **Dispositivo principal:** **Los Routers (dispositivos de Capa 3)**.
    - **Justificación:** Un dominio de broadcast abarca el conjunto de todos los nodos que reciben una trama con dirección MAC de destino de difusión (`FF:FF:FF:FF:FF:FF`, como una consulta ARP o un DHCP Discover). Por diseño de arquitectura, **los routers no reenvían tramas de broadcast a nivel de enlace de una subred a otra**; contienen la difusión dentro de cada red local.
- **Casos especiales en Capa 2:**
    - Los **Switches que implementan VLANs (_Virtual LANs_)** dividen lógicamente un switch físico en múltiples dominios de broadcast independientes (el tráfico de broadcast de una VLAN no se propaga a las demás VLANs sin pasar por un router o función de Capa 3).

_(Los hubs, repetidores y switches tradicionales sin VLANs **no dividen** dominios de broadcast: los extienden a toda la red local conectada)._

---
### **4. ¿Qué dispositivos dividen dominios de colisión?**

- **Dispositivos que dividen dominios de colisión:**
    1. **Switches (Capa 2):** Cada puerto de un switch constituye un dominio de colisión propio y separado (_micro-segmentación_).
    2. **Bridges (Capa 2):** Separan los segmentos físicos conectados a cada uno de sus puertos en dominios de colisión independientes.
    3. **Routers (Capa 3):** Cada una de las interfaces físicas del router opera de forma aislada e independiente en la capa de enlace, separando dominios de colisión.

_(Los **hubs** y **repetidores** son los únicos que **unen y extienden** el dominio de colisiones: todos los puertos conectados a un hub pertenecen a un único e idéntico dominio de colisión)._

---
### **Cuadro Comparativo Resumen**

|Dispositivo|Capa del Modelo|¿Divide Dominios de Colisión?|¿Divide Dominios de Broadcast?|
|:--|:-:|:-:|:-:|
|**Hub / Repetidor**|Capa 1 (Física)|**No** _(lo une / extiende)_|**No**|
|**Bridge**|Capa 2 (Enlace)|**Sí**|**No**|
|**Switch**|Capa 2 (Enlace)|**Sí** _(un dominio por puerto)_|**No** _(salvo con VLANs)_|
|**Router**|Capa 3 (Red)|**Sí**|**Sí**|

---
## 5. ¿Para qué sirve el algoritmo de acceso al medio en Ethernet? ¿Es orientado a la conexión?

### **1. ¿Para qué sirve el algoritmo de acceso al medio en Ethernet?**

El algoritmo de acceso al medio en Ethernet clásico (definido bajo el estándar IEEE 802.3) es **CSMA/CD (_Carrier Sense Multiple Access with Collision Detection_ / Acceso Múltiple por Detección de Portadora con Detección de Colisiones)**.

Su propósito principal es **regular, coordinar y arbitrar el acceso al canal físico cuando múltiples estaciones o nodos comparten un mismo medio de transmisión (enlaces Half-Duplex en medios compartidos, como bus coaxial o topologías en estrella con hubs)**, minimizando la pérdida de tiempo y recursos provocada por las colisiones.

#### **Mecanismo de funcionamiento:**

El algoritmo opera bajo tres principios fundamentales:

1. **Sensado de portadora (_Carrier Sense_ - "Escuchar antes de hablar"):**  
    Una estación que tiene una trama lista para transmitir debe escuchar primero el medio físico. Si detecta que otra estación está transmitiendo señales en ese instante (medio ocupado), pospone su envío y espera hasta que el canal quede libre.
2. **Acceso múltiple (_Multiple Access_):**  
    Cualquier estación conectada al segmento compartido tiene el mismo derecho y posibilidad de transmitir cuando el canal está ocioso, sin jerarquías ni turnos asignados por un nodo central.
3. **Detección de colisiones (_Collision Detection_ - "Escuchar mientras se habla"):**  
    Debido al retardo de propagación de la señal electromagnética a lo largo del cable, dos estaciones alejadas pueden sensar el medio libre simultáneamente e iniciar su transmisión al mismo tiempo, provocando una colisión. Mientras transmite, la tarjeta de red (NIC) monitorea la señal en el medio:
    - Si detecta una superposición de señales o alteración de voltaje (colisión), **aborta de inmediato la transmisión** para no seguir gastando ancho de banda en una trama corrupta.
    - Emite una breve **señal de refuerzo (_JAM signal_)** para asegurar que todos los demás nodos en el canal adviertan la colisión.
    - Ejecuta el algoritmo de **espera aleatoria exponencial binaria (_Binary Exponential Backoff_)**, esperando un intervalo aleatorio antes de reintentar sensar el medio y retransmitir, reduciendo drásticamente la probabilidad de una nueva colisión consecutiva.

_(Nota: En las redes Ethernet modernas conmutadas mediante switches que operan en modo **Full-Duplex**, los enlaces punto a punto cuentan con canales separados para transmisión y recepción, por lo que las colisiones físicas quedan eliminadas y CSMA/CD se deshabilita)_.

---
### **2. ¿Es orientado a la conexión?**

**No, el protocolo de enlace Ethernet es estrictamente NO orientado a la conexión (_connectionless_)**.

#### **Justificación:**

- **Sin negociación previa (_No Handshaking_):**  
    La tarjeta de red (NIC) emisora no realiza ningún establecimiento de sesión, sincronización ni saludo previo con la NIC de destino antes de colocar una trama en el medio físico. Simplemente encapsula los datos con las cabeceras MAC correspondientes y transmite en cuanto el canal está disponible.
- **Sin estado de conexión:**  
    Los adaptadores de red no guardan variables de estado, números de secuencia de tramas ni información de control sobre tramas anteriores o posteriores entre sí. Cada trama se trata de forma totalmente independiente.
- **Servicio no confiable (_Unreliable_):**  
    De manera complementaria, Ethernet tampoco provee acuses de recibo: la NIC receptora no envía tramas de confirmación (ACKs) ni de error (NAKs) al emisor. Si una trama sufre una colisión residual o llega con errores en el código CRC/FCS, la interfaz receptora la descarta de manera silenciosa. Si la aplicación requiere recuperación de datos perdidos, dicha garantía debe ser suministrada por los protocolos de capas superiores (como **TCP** en la capa de transporte).

---
## 6. ¿Cuál es la finalidad del protocolo ARP?

### **1. Finalidad Principal de ARP**

La finalidad fundamental de **ARP (_Address Resolution Protocol_ / Protocolo de Resolución de Direcciones**, definido en la **RFC 826**) es **asociar, traducir y mapear dinámicamente direcciones lógicas de la capa de red (direcciones IPv4) a sus correspondientes direcciones físicas o de hardware de la capa de enlace (direcciones MAC)** dentro de una red de difusión local (_broadcast network_, como Ethernet).

Actúa como un protocolo auxiliar (_helper_) de IP, operando en la frontera entre la Capa de Enlace y la Capa de Red.

---
### **2. ¿Qué problema resuelve en la arquitectura de red?**

Para que dos nodos puedan comunicarse físicamente dentro de un segmento Ethernet, no basta con conocer la dirección IP:

1. Las aplicaciones y los protocolos de red (Capa 3) dialogan utilizando **direcciones IP** (por ejemplo, `192.168.1.10`).
2. Sin embargo, los adaptadores de red (_NICs_) y los conmutadores (_switches_) en el nivel de enlace (Capa 2) **solo entienden y transmiten tramas utilizando direcciones MAC de 48 bits**.
3. Cuando un host genera un datagrama IP y lo pasa a la capa de enlace para transmitirlo, **necesita obligatoriamente colocar en la cabecera Ethernet la dirección MAC destino**.
4. Si el host emisor desconoce cuál es la MAC asociada a esa IP, el datagrama queda retenido y la interfaz recurre a **ARP para descubrirla** antes de poder emitir la trama.

---
### **3. Funcionamiento dentro del enlace local**

El protocolo resuelve las direcciones de forma dinámica y automática sin requerir configuración manual previa:

- **ARP Request (Solicitud):**  
    El emisor envía un mensaje ARP encapsulado en una trama Ethernet con dirección **MAC destino de broadcast (`FF:FF:FF:FF:FF:FF`)** preguntando: _"¿Quién tiene la IP X? Respóndame a mí (IP Y, MAC Y)"_. Al ser broadcast, la trama llega a todos los nodos del dominio local.
- **ARP Reply (Respuesta):**  
    Únicamente el nodo que tiene configurada esa dirección IP objetivo reconoce la solicitud y responde mediante un mensaje ARP enviado en **unicast directo** a la MAC del emisor, informándole su dirección física.
- **Tabla / Caché ARP:**  
    Para evitar inundar la red con solicitudes broadcast cada vez que se envía un paquete, tanto el emisor como los hosts que escuchan guardan la tupla `(Dirección IP ↔ Dirección MAC)` en su **caché ARP local** con un temporizador de expiración (_aging timer_). En comunicaciones posteriores, el host consulta directamente su tabla sin generar tráfico ARP adicional.

---
### **4. Alcance y regla de ruteo**

- **ARP no atraviesa routers:**  
    Los routers no reenvían tramas de broadcast de capa de enlace. Por lo tanto, **ARP solo puede resolver direcciones MAC de nodos pertenecientes al mismo enlace o subred local**.
- **Destinos remotos:**  
    Si un host necesita enviar un paquete a una IP que pertenece a otra red, el host consulta su propia tabla de ruteo, determina que el destino es remoto y **utiliza ARP para obtener la dirección MAC de su router local (_Default Gateway_)**, no la del destinatario final.

---
## 7. Dado el siguiente esquema de red, responda:

![[Pasted image 20261202145438.png]]

**Diagrama de red:**
- `Estación 1`, `Estación 2` y `Estación 3` se conectan a un `Hub`.
- El `Hub` también conecta a `Servidor 1`, `Estación 4` y `Estación 5`, y se conecta a `Switch1`.
- `Switch1` conecta además a `Estación 11`, `Estación 12` y `Estación 13`, y se conecta a `Switch2`.
- `Switch2` conecta a `Estación 6` y a otro `Hub`, del cual cuelgan `Estación 7`, `Estación 10`, `Estación 9` y `Estación 8`.

- **a. Suponiendo que las tablas de los switches (tablas CAM) están llenas con la información correcta, responda quién escucha el mensaje si:**
  - i. La estación 1 envía una trama al servidor 1.
  - ii. La estación 1 envía una trama a la estación 11.
  - iii. La estación 1 envía una trama a la estación 9.
  - iv. La estación 4 envía una trama a la MAC de broadcast.
  - v. La estación 6 envía una trama a la estación 7.
  - vi. La estación 6 envía una trama a la estación 10.
- **b. ¿En qué situaciones se pueden producir colisiones?**

---
### **Estructura de la Topología**

- **Hub 1 (superior izquierdo):** Conecta a las **Estaciones 1, 2, 3, 4, 5**, al **Servidor 1** y a un puerto de **Switch1**.
- **Switch1:** Conecta al **Hub 1**, a las **Estaciones 11, 12, 13** en puertos dedicados, y mediante un enlace troncal/inter-switch a **Switch2**.
- **Switch2:** Conecta a **Switch1**, a las **Estaciones 6 y 7** en puertos dedicados, y a un puerto del **Hub 2**.
- **Hub 2 (inferior derecho):** Conecta a las **Estaciones 8, 9, 10** y a un puerto de **Switch2**.

---
### **1. Análisis de tráfico con tablas CAM completas**

#### **a. Estación 1 envía una trama a Servidor 1**

- **Quién escucha:** **Estaciones 2, 3, 4, 5, Servidor 1 y Switch1** _(todos los nodos del Hub 1)_.
- **Justificación:** El Hub 1 repite la señal por todos sus puertos físicos. Switch1 recibe la trama, consulta su tabla CAM y constata que la MAC destino (_Servidor 1_) reside en el mismo puerto por donde ingresó; por lo tanto, **Switch1 filtra (descarta) la trama**, evitando que pase hacia el resto de la red.

---
#### **b. Estación 1 envía una trama a Estación 11**

- **Quién escucha:** En el segmento de origen, **Estaciones 2, 3, 4, 5, Servidor 1 y Switch1** _(por difusión del Hub 1)_, y en el segmento de destino, **Estación 11**.
- **Justificación:** El Hub 1 difunde localmente la trama. Switch1 consulta su tabla CAM, comprueba que la MAC de la Estación 11 está en su puerto local dedicado y la **conmuta únicamente hacia la Estación 11**. Ningún otro equipo conectado a Switch1 ni a Switch2 la escucha.

---
#### **c. Estación 1 envía una trama a Estación 9**

- **Quién escucha:**
    - En el Hub 1: **Estaciones 2, 3, 4, 5, Servidor 1 y Switch1**.
    - En el enlace inter-switch: **Switch2**.
    - En el Hub 2: **Estaciones 8, 9 y 10**.
- **Justificación:** Hub 1 repite la señal. Switch1 reenvía la trama por el enlace hacia Switch2. Switch2 consulta su CAM y la conmuta únicamente hacia el puerto del Hub 2. Por último, Hub 2 repite la señal a todos sus equipos conectados (8, 9 y 10). Las estaciones 6, 7, 11, 12 y 13 quedan aisladas y no la escuchan.

---
#### **d. Estación 4 envía una trama a la MAC de broadcast (`FF:FF:FF:FF:FF:FF`)**

- **Quién escucha:** **Todos los equipos de la red** _(Estaciones 1 a 13, Servidor 1, Switch1 y Switch2)_, excepto la propia emisora (Estación 4).
- **Justificación:** Al no haber routers ni segmentación por VLANs, toda la topología conforma **un único dominio de broadcast**. Los hubs repiten la señal a todos sus puertos y los switches realizan inundación (_flooding_) por todos sus puertos activos excepto el de entrada.

---
#### **e. Estación 6 envía una trama a Estación 7**

- **Quién escucha:** **Switch2 y Estación 7**.
- **Justificación:** La Estación 6 está en un enlace punto a punto dedicado con Switch2. Switch2 recibe la trama, consulta su tabla CAM y la entrega de forma directa (unicast) exclusivamente por el puerto de la Estación 7.

---
#### **f. Estación 6 envía una trama a Estación 10**

- **Quién escucha:** **Switch2 y los nodos del Hub 2: Estaciones 8, 9 y 10**.
- **Justificación:** Switch2 recibe la trama desde la Estación 6 y la conmuta únicamente por el puerto que va hacia el Hub 2. Al ingresar al Hub 2, este repite la señal eléctrica por todos sus puertos, alcanzando a las estaciones 8, 9 y 10.

---
### **2. ¿En qué situaciones se pueden producir colisiones?**

Las colisiones solo pueden ocurrir en los segmentos que comparten un medio físico en modo **Half-Duplex (medios compartidos)**:

1. **En el segmento del Hub 1:** Si dos o más nodos de ese grupo (**Estaciones 1, 2, 3, 4, 5, Servidor 1 o el propio Switch1**) transmiten al mismo tiempo o dentro de la ventana de propagación.
2. **En el segmento del Hub 2:** Si dos o más nodos (**Estaciones 8, 9, 10 o el puerto de Switch2**) transmiten simultáneamente sobre el hub.

_(En los enlaces directos entre las estaciones y los puertos de los switches —como Estación 6, 7, 11, 12, 13 o el enlace entre Switch1 y Switch2— los puertos operan en modo **Full-Duplex**, por lo que **no existe posibilidad de colisión física**)_.

---
## 8. En la siguiente topología de red indique:

![[Pasted image 20261202145453.png]]

**Diagrama de red:**
- `Switch1` se conecta a `Switch2` y a un `HUB`.
- `Switch2` conecta a `PC_A`, `PC_B` y `PC_E`.
- El `HUB` conecta a `PC_C` y `PC_D`.

- **a. ¿Cuántos dominios de colisión hay?**
- **b. ¿Cuántos dominios de broadcast hay?**
- **c. Indique cómo se va llenando la tabla de asociaciones MAC → PORT de los switches SW1 y SW2 durante el siguiente caso:**
  - i. A envía una solicitud ARP consultando la MAC de C.
  - ii. C responde esta solicitud ARP.
  - iii. A envía una solicitud ARP consultando la MAC de B.
  - iv. B responde esta solicitud ARP.
- **d. Si la PC E y la PC D hubiesen estado realizando un `tcpdump` para escuchar todo lo que pasa por su interfaz de red, ¿cuáles de los requerimientos/respuestas anteriores hubiesen escuchado cada una?**

---
### **1. ¿Cuántos dominios de colisión hay?**

**Hay 5 dominios de colisión en total.**

#### **Justificación:**

- Los **switches** dividen dominios de colisión (cada puerto es un dominio independiente).
- Los **hubs** no dividen dominios de colisión: unen todos sus puertos en un único medio compartido.

Desglose de los 5 dominios:

1. Enlace entre **Switch2 y PC A**.
2. Enlace entre **Switch2 y PC B**.
3. Enlace entre **Switch2 y PC E**.
4. Enlace troncal/inter-switch entre **Switch2 y Switch1**.
5. Segmento del **HUB** (que agrupa al puerto de **Switch1, PC C y PC D** en un solo dominio compartido).

---
### **2. ¿Cuántos dominios de broadcast hay?**

**Hay 1 único dominio de broadcast.**

#### **Justificación:**

En la topología no existe ningún router (dispositivo de Capa 3) ni switches configurados con VLANs independientes. Por lo tanto, cualquier trama con dirección MAC de destino de difusión (`FF:FF:FF:FF:FF:FF`) se propaga e inunda a través de todos los switches y hubs alcanzando a todas las máquinas de la red.

---

### **3. Llenado de las Tablas de Conmutación (Tablas CAM) de SW1 y SW2**

#### **Nomenclatura de puertos utilizada:**

- **En Switch 1 (SW1):**
    - **`P_SW2`**: Puerto conectado hacia Switch2.
    - **`P_HUB`**: Puerto conectado hacia el HUB.
- **En Switch 2 (SW2):**
    - **`P_A`**: Puerto conectado a PC A.
    - **`P_B`**: Puerto conectado a PC B.
    - **`P_E`**: Puerto conectado a PC E.
    - **`P_SW1`**: Puerto conectado hacia Switch1.

_(Se asume que al inicio del ejercicio ambas tablas de los switches se encuentran totalmente vacías)_.

---

#### **Paso i. A envía una solicitud ARP consultando la MAC de C**

- **Trama:** Origen: `MAC_A` | Destino: `FF:FF:FF:FF:FF:FF` (Broadcast).
- **Acción en SW2:**
    - **Aprende:** Asocia la dirección de origen `MAC_A` al puerto por donde ingresó (`P_A`).
    - **Reenvío:** Al ser broadcast, hace _flooding_ (inundación) por todos sus demás puertos (`P_B`, `P_E` y `P_SW1`).
- **Acción en SW1:**
    - La trama llega por `P_SW2`.
    - **Aprende:** Asocia la dirección `MAC_A` al puerto `P_SW2`.
    - **Reenvío:** Al ser broadcast, hace _flooding_ hacia el puerto `P_HUB`.
- **En el HUB:**
    - Repite la señal por todos sus puertos físicos hacia **PC C** y **PC D**.

|Switch|MAC Aprendida|Puerto Asociado|
|:--|:-:|:-:|
|**SW1**|`MAC_A`|`P_SW2`|
|**SW2**|`MAC_A`|`P_A`|

---

#### **Paso ii. C responde esta solicitud ARP**

- **Trama:** Origen: `MAC_C` | Destino: `MAC_A` (Unicast directo).
- **En el HUB:**
    - Recibe la trama de C y, como opera en Capa 1, **la repite por todos sus puertos**: llega a **PC D** y hacia **SW1**.
- **Acción en SW1:**
    - La trama entra por el puerto `P_HUB`.
    - **Aprende:** Asocia `MAC_C` al puerto `P_HUB`.
    - **Reenvío:** Consulta su tabla buscando `MAC_A`. Como ya sabe que `MAC_A` está en `P_SW2`, **conmuta la trama únicamente por el puerto `P_SW2`** (filtrando el resto).
- **Acción en SW2:**
    - La trama entra por `P_SW1`.
    - **Aprende:** Asocia `MAC_C` al puerto `P_SW1`.
    - **Reenvío:** Consulta su tabla buscando `MAC_A`. Como sabe que `MAC_A` está en `P_A`, **conmuta la trama únicamente hacia el puerto `P_A`** (llegando a PC A). No se reenvía ni a PC B ni a PC E.

|Switch|Tabla CAM Actualizada|
|:--|:--|
|**SW1**|`MAC_A` $\rightarrow$ `P_SW2``MAC_C` $\rightarrow$ `P_HUB`|
|**SW2**|`MAC_A` $\rightarrow$ `P_A``MAC_C` $\rightarrow$ `P_SW1`|

---

#### **Paso iii. A envía una solicitud ARP consultando la MAC de B**

- **Trama:** Origen: `MAC_A` | Destino: `FF:FF:FF:FF:FF:FF` (Broadcast).
- **Acción en SW2:**
    - Refresca el temporizador (_timer_) de la entrada `MAC_A → P_A`.
    - Como es broadcast, realiza _flooding_ por `P_B`, `P_E` y `P_SW1`.
- **Acción en SW1:**
    - Recibe la trama por `P_SW2` y refresca el temporizador de `MAC_A → P_SW2`.
    - Por ser broadcast, realiza _flooding_ por `P_HUB` hacia el HUB (llegando a C y D).

|Switch|Tabla CAM Actualizada|
|:--|:--|
|**SW1**|`MAC_A` $\rightarrow$ `P_SW2``MAC_C` $\rightarrow$ `P_HUB` _(Sin entradas nuevas)_|
|**SW2**|`MAC_A` $\rightarrow$ `P_A``MAC_C` $\rightarrow$ `P_SW1` _(Sin entradas nuevas)_|

---

#### **Paso iv. B responde esta solicitud ARP**

- **Trama:** Origen: `MAC_B` | Destino: `MAC_A` (Unicast directo).
- **Acción en SW2:**
    - La trama ingresa por el puerto `P_B`.
    - **Aprende:** Asocia `MAC_B` al puerto `P_B`.
    - **Reenvío:** SW2 consulta su tabla buscando `MAC_A`. Como sabe que `MAC_A` está en el puerto local `P_A`, **conmuta la trama directamente hacia `P_A`**.
    - **Filtrado local:** Dado que tanto el emisor (B) como el receptor (A) se encuentran en puertos locales del propio SW2, **SW2 filtra la trama y NO la reenvía por el enlace inter-switch `P_SW1`**.
- **Acción en SW1:**
    - La trama **jamás llega a SW1**. Por lo tanto, **SW1 no aprende la dirección MAC de B ni realiza ninguna modificación en su tabla**.

|Switch|Tabla CAM Final|
|:--|:--|
|**SW1**|`MAC_A` $\rightarrow$ `P_SW2``MAC_C` $\rightarrow$ `P_HUB`|
|**SW2**|`MAC_A` $\rightarrow$ `P_A``MAC_C` $\rightarrow$ `P_SW1`**`MAC_B` $\rightarrow$ `P_B`**|

---

### **4. Captura con `tcpdump` en PC E y PC D**

#### **A. En PC E (Conectada a un puerto dedicado de Switch2):**

- **Paso i (ARP Request de A a C - Broadcast):** **SÍ la escucha**, porque SW2 inunda las tramas de difusión por todos sus puertos.
- **Paso ii (ARP Reply de C a A - Unicast):** **NO la escucha**, porque SW2 ya conoce el puerto de destino (`P_A`) y conmuta la trama de manera dedicada y exclusiva hacia PC A.
- **Paso iii (ARP Request de A a B - Broadcast):** **SÍ la escucha**, por difusión de broadcast.
- **Paso iv (ARP Reply de B a A - Unicast):** **NO la escucha**, porque SW2 conmuta la trama unicast únicamente hacia el puerto `P_A` de PC A.
- **Resumen PC E:** Escucha únicamente las **solicitudes broadcast (Paso i y Paso iii)**.

---

#### **B. En PC D (Conectada al HUB):**

- **Paso i (ARP Request de A a C - Broadcast):** **SÍ la escucha**, porque la difusión llega al HUB y este la repite a todos sus puertos.
- **Paso ii (ARP Reply de C a A - Unicast):** **SÍ la escucha**. Aunque la respuesta sea unicast dirigida a A, fue emitida por PC C hacia el **HUB**. Como el HUB es un repetidor de Capa 1 sin memoria ni inteligencia de filtrado, repite toda señal eléctrica que recibe por todos sus puertos físicos, alcanzando a PC D.
- **Paso iii (ARP Request de A a B - Broadcast):** **SÍ la escucha**, porque SW1 inunda el broadcast hacia el HUB y este lo repite hacia PC D.
- **Paso iv (ARP Reply de B a A - Unicast):** **NO la escucha**, porque la comunicación entre B y A se resolvió íntegramente de forma local dentro de SW2 y jamás cruzó hacia SW1 ni llegó al HUB.
- **Resumen PC D:** Escucha el **Paso i, Paso ii y Paso iii**.

---
## 9. En la siguiente topología:

![[Pasted image 20261202145508.png]]

**Diagrama de red:**
- `Router1` (IP `190.26.11.1/24`, MAC `7777:7777:7777` hacia la LAN; IP `200.100.11.1/30`, MAC `bbbb:bbbb:bbbb` hacia `Router2`) conecta, a través de `Switch1`, a `PC_A` (IP `190.26.11.24/24`, MAC `8888:8888:8888`) y `PC_B` (IP `190.26.11.25/24`, MAC `9999:9999:9999`).
- `Router2` (IP `200.100.11.2/30`, MAC `cccc:cccc:cccc` hacia `Router1`; IP `200.100.11.5/30`, MAC `eeee:eeee:eeee` hacia `Router3`).
- `Router3` (IP `200.100.11.6/30`, MAC `dddd:dddd:dddd` hacia `Router2`; IP `190.26.12.1/24`, MAC -`4444:4444:4444` hacia la LAN) conecta, a través de `Switch2`, a `PC_C` (IP `190.26.12.65/24`, MAC `5555:5555:5555`).

Suponiendo que todas las tablas ARP están vacías, tanto de PCs como de routers. Si la PC_A le hace un ping a la PC_C, indique:
- ¿En qué dominios de broadcast hay tráfico ARP? ¿Con qué direcciones de origen y destino?
- ¿En qué dominios de broadcast hay tráfico ICMP?
  - ¿Con qué direcciones de origen y destino de capa 2?
  - ¿Con qué direcciones de origen y destino de capa 3?
- ¿Cuál es la secuencia correcta en la que se suceden los anteriores?

---
### **1. Identificación de Dispositivos y Dominios de Broadcast**

Los routers (dispositivos de Capa 3) delimitan los dominios de difusión. En esta topología existen **4 dominios de broadcast independientes**:

- **Dominio 1 (LAN Izquierda - Red `190.26.11.0/24`):**  
    Conecta a `PC_A`, `PC_B`, `Switch1` y la interfaz local de `Router1` (`190.26.11.1`).
- **Dominio 2 (Enlace `Router1` $\leftrightarrow$ `Router2` - Red `200.100.11.0/30`):**  
    Enlace punto a punto Ethernet entre `Router1` (`200.100.11.1`) y `Router2` (`200.100.11.2`).
- **Dominio 3 (Enlace `Router2` $\leftrightarrow$ `Router3` - Red `200.100.11.4/30`):**  
    Enlace punto a punto Ethernet entre `Router2` (`200.100.11.5`) y `Router3` (`200.100.11.6`).
- **Dominio 4 (LAN Derecha - Red `190.26.12.0/24`):**  
    Conecta a la interfaz local de `Router3` (`190.26.12.1`), `Switch2` y `PC_C` (`190.26.12.65`).

---
### **2. ¿En qué dominios de broadcast hay tráfico ARP?**

Al estar todas las tablas ARP inicialmente vacías y tratarse de enlaces con interfaces Ethernet (todas con direcciones MAC asignadas), **hay tráfico ARP en los 4 dominios de broadcast**.

En cada dominio se produce un par **ARP Request** (emitido en broadcast para descubrir la MAC del siguiente salto) y **ARP Reply** (respondido en unicast directo):

#### **a. Dominio 1 (LAN Izquierda):**
- `PC_A` detecta que `PC_C` (`190.26.12.65`) pertenece a otra subred; por lo tanto, consulta por la MAC de su **Default Gateway (`190.26.11.1`)**:
    - **ARP Request:**
        - **Capa 2 (Ethernet):** Origen: `8888:8888:8888` | Destino: `FF:FF:FF:FF:FF:FF`
        - **Capa ARP:** Sender IP: `190.26.11.24`, Sender MAC: `8888:8888:8888` | Target IP: `190.26.11.1`, Target MAC: `0000:0000:0000`
    - **ARP Reply (de Router1 a PC_A):**
        - **Capa 2 (Ethernet):** Origen: `7777:7777:7777` | Destino: `8888:8888:8888`
        - **Capa ARP:** Sender IP: `190.26.11.1`, Sender MAC: `7777:7777:7777` | Target IP: `190.26.11.24`, Target MAC: `8888:8888:8888`

#### **b. Dominio 2 (Enlace Router1 – Router2):**
- `Router1` debe enviar el paquete hacia `Router2` (`200.100.11.2`), pero desconoce su MAC:
    - **ARP Request (Router1 $\rightarrow$ Broadcast):**
        - **Capa 2 (Ethernet):** Origen: `bbbb:bbbb:bbbb` | Destino: `FF:FF:FF:FF:FF:FF`
        - **Capa ARP:** Sender IP: `200.100.11.1`, Sender MAC: `bbbb:bbbb:bbbb` | Target IP: `200.100.11.2`, Target MAC: `0000:0000:0000`
    - **ARP Reply (Router2 $\rightarrow$ Router1):**
        - **Capa 2 (Ethernet):** Origen: `cccc:cccc:cccc` | Destino: `bbbb:bbbb:bbbb`
        - **Capa ARP:** Sender IP: `200.100.11.2`, Sender MAC: `cccc:cccc:cccc` | Target IP: `200.100.11.1`, Target MAC: `bbbb:bbbb:bbbb`

#### **c. Dominio 3 (Enlace Router2 – Router3):**
- `Router2` debe reenviar hacia `Router3` (`200.100.11.6`), pero desconoce su MAC:
    - **ARP Request (Router2 $\rightarrow$ Broadcast):**
        - **Capa 2 (Ethernet):** Origen: `eeee:eeee:eeee` | Destino: `FF:FF:FF:FF:FF:FF`
        - **Capa ARP:** Sender IP: `200.100.11.5`, Sender MAC: `eeee:eeee:eeee` | Target IP: `200.100.11.6`, Target MAC: `0000:0000:0000`
    - **ARP Reply (Router3 $\rightarrow$ Router2):**
        - **Capa 2 (Ethernet):** Origen: `dddd:dddd:dddd` | Destino: `eeee:eeee:eeee`
        - **Capa ARP:** Sender IP: `200.100.11.6`, Sender MAC: `dddd:dddd:dddd` | Target IP: `200.100.11.5`, Target MAC: `eeee:eeee:eeee`

#### **d. Dominio 4 (LAN Derecha):**
- `Router3` tiene a `PC_C` (`190.26.12.65`) en su red directamente conectada, pero desconoce su MAC:
    - **ARP Request (Router3 $\rightarrow$ Broadcast):**
        - **Capa 2 (Ethernet):** Origen: `4444:4444:4444` | Destino: `FF:FF:FF:FF:FF:FF`
        - **Capa ARP:** Sender IP: `190.26.12.1`, Sender MAC: `4444:4444:4444` | Target IP: `190.26.12.65`, Target MAC: `0000:0000:0000`
    - **ARP Reply (PC_C $\rightarrow$ Router3):**
        - **Capa 2 (Ethernet):** Origen: `5555:5555:5555` | Destino: `4444:4444:4444`
        - **Capa ARP:** Sender IP: `190.26.12.65`, Sender MAC: `5555:5555:5555` | Target IP: `190.26.12.1`, Target MAC: `4444:4444:4444`

_(Nota: En el camino de regreso del `Echo Reply`, ningún nodo necesita emitir nuevo tráfico ARP, ya que todos aprendieron y guardaron en su caché ARP las direcciones físicas de sus vecinos durante la ida)_.

---
### **3. ¿En qué dominios de broadcast hay tráfico ICMP?**

El tráfico ICMP (**Echo Request** en la ida y **Echo Reply** en la vuelta) **atraviesa de forma sucesiva los 4 dominios de broadcast**.

- **Direcciones de Capa 3 (IP):**  
    **Permanecen invariables extremo a extremo** en todo el trayecto (salvo que existiera NAT, lo cual no aplica aquí).
- **Direcciones de Capa 2 (MAC):**  
    **Cambian salto a salto en cada dominio de enlace**, adoptando las MACs de las interfaces locales del segmento que se está cruzando.

---
#### **A. Trayecto de IDA: ICMP Echo Request (PC_A $\rightarrow$ PC_C)**

- **Capa 3 (IP en todos los dominios):**  
    **IP Origen:** `190.26.11.24` | **IP Destino:** `190.26.12.65`
    
- **Capa 2 (MAC por dominio):**
    1. **Dominio 1 (PC_A $\rightarrow$ Router1):**  
        MAC Origen: `8888:8888:8888` $\rightarrow$ MAC Destino: `7777:7777:7777`
    2. **Dominio 2 (Router1 $\rightarrow$ Router2):**  
        MAC Origen: `bbbb:bbbb:bbbb` $\rightarrow$ MAC Destino: `cccc:cccc:cccc`
    3. **Dominio 3 (Router2 $\rightarrow$ Router3):**  
        MAC Origen: `eeee:eeee:eeee` $\rightarrow$ MAC Destino: `dddd:dddd:dddd`
    4. **Dominio 4 (Router3 $\rightarrow$ PC_C):**  
        MAC Origen: `4444:4444:4444` $\rightarrow$ MAC Destino: `5555:5555:5555`

---

#### **B. Trayecto de VUELTA: ICMP Echo Reply (PC_C $\rightarrow$ PC_A)**

- **Capa 3 (IP en todos los dominios):**  
    **IP Origen:** `190.26.12.65` | **IP Destino:** `190.26.11.24`
    
- **Capa 2 (MAC por dominio):**
    1. **Dominio 4 (PC_C $\rightarrow$ Router3):**  
        MAC Origen: `5555:5555:5555` $\rightarrow$ MAC Destino: `4444:4444:4444`
    2. **Dominio 3 (Router3 $\rightarrow$ Router2):**  
        MAC Origen: `dddd:dddd:dddd` $\rightarrow$ MAC Destino: `eeee:eeee:eeee`
    3. **Dominio 2 (Router2 $\rightarrow$ Router1):**  
        MAC Origen: `cccc:cccc:cccc` $\rightarrow$ MAC Destino: `bbbb:bbbb:bbbb`
    4. **Dominio 1 (Router1 $\rightarrow$ PC_A):**  
        MAC Origen: `7777:7777:7777` $\rightarrow$ MAC Destino: `8888:8888:8888`

---

### **4. Secuencia Correcta y Cronológica de Eventos**

1. `PC_A` emite **ARP Request** en Dominio 1 (broadcast) consultando por `190.26.11.1`.
2. `Router1` responde con **ARP Reply** en Dominio 1 (unicast) a `PC_A`.
3. `PC_A` envía **ICMP Echo Request** en Dominio 1 hacia `Router1`.
4. `Router1` conmuta el datagrama hacia su interfaz de salida, pero necesita la MAC de `Router2`: emite **ARP Request** en Dominio 2 (broadcast) consultando por `200.100.11.2`.
5. `Router2` responde con **ARP Reply** en Dominio 2 (unicast) a `Router1`.
6. `Router1` envía **ICMP Echo Request** en Dominio 2 hacia `Router2`.
7. `Router2` conmuta el datagrama hacia su otra interfaz, pero necesita la MAC de `Router3`: emite **ARP Request** en Dominio 3 (broadcast) consultando por `200.100.11.6`.
8. `Router3` responde con **ARP Reply** en Dominio 3 (unicast) a `Router2`.
9. `Router2` envía **ICMP Echo Request** en Dominio 3 hacia `Router3`.
10. `Router3` conmuta hacia su LAN local, pero desconoce la MAC del host destino: emite **ARP Request** en Dominio 4 (broadcast) consultando por `190.26.12.65`.
11. `PC_C` responde con **ARP Reply** en Dominio 4 (unicast) a `Router3`.
12. `Router3` entrega el **ICMP Echo Request** en Dominio 4 a `PC_C`.
13. `PC_C` genera y envía el **ICMP Echo Reply** hacia `Router3` (Dominio 4).
14. `Router3` reenvía el **ICMP Echo Reply** hacia `Router2` (Dominio 3).
15. `Router2` reenvía el **ICMP Echo Reply** hacia `Router1` (Dominio 2).
16. `Router1` entrega el **ICMP Echo Reply** a `PC_A` (Dominio 1), completando exitosamente el ping.

---
## 10. Si la PC A está en una red y se quiere comunicar con la PC B que está en otra red:
- ¿Cómo se da cuenta la PC A de esto?
- Si la tabla ARP de la PC A está vacía, ¿qué dirección MAC necesita la PC A para poder comunicarse con la PC B?
- En base a lo anterior, ¿qué dirección IP destino tiene el requerimiento ARP? ¿Es la dirección IP del default gateway o es la dirección IP de la PC B? Complete los campos:

  ```
  Trama Ethernet: (mac origen: MAC_PC_A mac destino: FF:FF:FF:FF:FF:FF)
  Solicitud ARP:  (mac origen: MAC_PC_A ip origen: IP_PC_A)
                  (mac destino: ??????? ip destino: IP_PC_B)
  ```

- En base a lo anterior, indique la información de capa 2 y 3 del ICMP ECHO REQUEST que la PC A le envía a la PC B cuando ejecuta un ping, en el segmento de LAN de la PC B.

---
### **1. ¿Cómo se da cuenta la PC A de que la PC B está en otra red?**

La PC A lo determina consultando su **tabla de ruteo local** y aplicando su propia máscara de subred:

1. Al momento de querer enviar un paquete a la dirección IP de destino (IP de PC B), la pila IP de PC A realiza una operación lógica **AND bit a bit entre la IP destino y la máscara de red configurada en su interfaz**.
2. Si el identificador de red obtenido no coincide con el identificador de su propia red local directamente conectada, la PC A concluye que **el destino es remoto (pertenece a otra subred)**.
3. Al consultar su tabla de ruteo para esa dirección remota, la entrada coincidente (habitualmente la ruta por defecto `0.0.0.0/0`) le indica que el paquete debe ser reenviado a través de su **puerta de enlace predeterminada (_Default Gateway_)**.

---
### **2. Si la tabla ARP de PC A está vacía, ¿qué dirección MAC necesita para comunicarse con PC B?**

Necesita la **dirección MAC de la interfaz del Default Gateway (su router local)**.

- **Fundamento:**  
    Las tramas Ethernet no pueden salir de su propio enlace de Capa 2 y los routers no reenvían tramas de broadcast. Por lo tanto, para hacerle llegar un paquete a un host remoto, la PC A no necesita (ni tiene forma de obtener en su LAN) la MAC de la PC B; **solo debe entregarle físicamente la trama a su router local**, quien se encargará de encaminar el paquete hacia el siguiente salto.

---
### **3. ¿Qué dirección IP destino tiene el requerimiento ARP?**

El requerimiento ARP lleva como **IP destino la dirección IP del Default Gateway**.  
_(No lleva la IP de PC B, ya que PC B no se encuentra en el dominio de broadcast local y ninguna máquina en esa red respondería por ella)_.

---
#### **Completado de campos del ARP Request emitido por PC A:**

- **Trama Ethernet (Capa 2):**
    
    - **MAC origen:** **`MAC_PC_A`** _(dirección física de la interfaz de red de PC A)_
    - **MAC destino:** **`FF:FF:FF:FF:FF:FF`** _(dirección de broadcast de capa de enlace)_
- **Solicitud ARP encapsulada:**
    
    - **MAC origen (SHA - _Sender Hardware Address_):** **`MAC_PC_A`**
    - **IP origen (SPA - _Sender Protocol Address_):** **`IP_PC_A`**
    - **MAC destino (THA - _Target Hardware Address_):** **`00:00:00:00:00:00`** _(o puesta en ceros/desconocida, dado que es el dato que se desea averiguar)_
    - **IP destino (TPA - _Target Protocol Address_):** **`IP_Default_Gateway`** _(dirección IP del router local)_

---
### **4. Información de Capa 2 y Capa 3 del ICMP ECHO REQUEST en el segmento de LAN de la PC B**

Cuando el datagrama finalmente arriba al router de la red de destino (el router que tiene directamente conectada la subred de PC B), este router encapsula el paquete en una nueva trama Ethernet para entregárselo a PC B en su propio medio local:

- **Información de Capa 3 (Encabezado IP):**
    - **IP Origen:** **`IP_PC_A`**
    - **IP Destino:** **`IP_PC_B`**  
        _(Las direcciones de Capa 3 son de extremo a extremo y **se mantienen invariables** a lo largo de todo el trayecto)_.
- **Información de Capa 2 (Trama Ethernet local):**
    - **MAC Origen:** **`MAC_Router_LAN_B`** _(dirección física de la interfaz del router conectada a la subred de PC B)_
    - **MAC Destino:** **`MAC_PC_B`** _(dirección física de la interfaz de red de PC B)_  
        _(Las direcciones de Capa 2 son de salto a salto y **cambian en cada enlace**, identificando únicamente a los nodos adyacentes del segmento local)_.