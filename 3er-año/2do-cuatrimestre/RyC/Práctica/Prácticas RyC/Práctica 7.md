# Práctica 7
# Capa de Red - Direccionamiento

## Introducción

## 1. ¿Qué servicios presta la capa de red? ¿Cuál es la PDU en esta capa? ¿Qué dispositivo es considerado sólo de la capa de red?

La función primordial de la capa de red es permitir la comunicación **extremo a extremo entre hosts (_host-to-host_)**, transportando datos desde el host emisor hasta el host receptor a través de múltiples enlaces y redes intermedias heterogéneas.

Sus servicios y funciones principales son:

- **Enrutamiento (_Routing_):**  
    Determinación de las rutas óptimas que deben seguir los paquetes a través de la topología de red desde el origen hasta el destino. Se implementa mediante algoritmos y protocolos de ruteo (estáticos o dinámicos como RIP, OSPF, BGP) que permiten construir y mantener las **tablas de ruteo**.
- **Reenvío o Despacho (_Forwarding_):**  
    Acción local que realiza un router al transferir un paquete desde una interfaz física de entrada hacia la interfaz de salida correspondiente, consultando para ello su tabla de ruteo y aplicando el principio de coincidencia de prefijo más largo (_longest prefix match_).
- **Direccionamiento Lógico Global:**  
    Asignación de un esquema de direcciones jerárquico y estructurado (**IPv4 / IPv6**) que permite identificar unívocamente a cada interfaz de red en el mundo y dividir la red en subredes lógicas.
- **Fragmentación y Reensamblado:**  
    En IPv4, si un datagrama necesita atravesar un enlace cuyo **MTU** (_Maximum Transmission Unit_) es menor que el tamaño del paquete, los routers intermedios pueden dividir el datagrama en fragmentos más pequeños para que puedan ser transmitidos por dicho enlace.
- **Control y Diagnóstico de Errores:**  
    A través de protocolos de soporte como **ICMP** (_Internet Control Message Protocol_), la capa de red notifica situaciones anómalas (puerto o destino inalcanzable, expiración del campo TTL, etc.).

> **Modelo de servicio en Internet:** La capa de red de Internet ofrece un servicio de **"Mejor Esfuerzo" (_Best-Effort_)**, lo que significa que no garantiza que los paquetes lleguen a destino, ni que lo hagan en orden, libres de duplicados o dentro de un tiempo o ancho de banda determinado.

---
### **2. ¿Cuál es la PDU en esta capa?**

- La **PDU** (_Protocol Data Unit_ / Unidad de Datos del Protocolo) de la capa de red es el **Paquete** o, más específicamente en la arquitectura TCP/IP, el **Datagrama IP**.

---
### **3. ¿Qué dispositivo es considerado sólo de la capa de red?**

- El dispositivo característico de esta capa es el **Router (Enrutador o Encaminador)**.
- **Aclaración técnica:** Aunque un router implementa internamente las capas inferiores (capa física y capa de enlace para poder recibir y transmitir las tramas en cada puerto), su función de conmutación y toma de decisiones se basa en la información de la **capa de red** (analiza la cabecera IP para decidir hacia qué próximo salto despachar el datagrama). Esto lo diferencia de:
    - Los **Hubs / Repetidores** (dispositivos de capa 1 - física).
    - Los **Switches / Puentes** (dispositivos de capa 2 - enlace de datos).

---
## 2. ¿Por qué se lo considera un protocolo de mejor esfuerzo?

El protocolo **IP (_Internet Protocol_)** se define como un protocolo de **"mejor esfuerzo" (_best-effort_)** porque la red se compromete a hacer todo lo posible por entregar los datagramas a su destino, pero **no ofrece ningún tipo de garantía estricta sobre la calidad, integridad o certeza de dicha entrega**.

---
### **1. ¿Qué implica que no dé garantías?**

En un modelo de mejor esfuerzo, la capa de red **no garantiza**:

1. **Entrega de paquetes (_No Packet Loss Guarantee_):**  
    Los datagramas pueden perderse o ser descartados en el trayecto si los routers intermedios sufren congestión y desbordan sus colas (_buffer overflow_), o si expira el campo TTL (_Time-To-Live_).
2. **Entrega en orden (_No In-Order Delivery_):**  
    Dado que cada datagrama se enruta de manera independiente (red de datagramas) y puede transitar por rutas físicas distintas, los paquetes pueden llegar al receptor desordenados.
3. **Ausencia de duplicados:**  
    Un mismo paquete puede duplicarse en la red y llegar más de una vez al destino.
4. **Integridad del contenido de datos (_Payload_):**  
    En IPv4, el campo _Checksum_ de la cabecera IP **solo protege el encabezado IP** (para verificar direcciones, flags y opciones), pero **no comprueba los datos transportados**. Si un bit de la carga útil se corrompe en el enlace, IP no lo detecta ni lo corrige.
5. **Tiempos de entrega ni ancho de banda (_No QoS / Latency Guarantees_):**  
    No asegura un retardo (_delay_) máximo, ni un nivel de variación de retardo (_jitter_), ni un ancho de banda mínimo reservado para la comunicación.

---
### **2. ¿Por qué se diseñó de esta manera?**

El principio de diseño fundamental de la arquitectura de Internet se basa en el **Principio Extremo a Extremo (_End-to-End Argument_)**:

- **Simplicidad y escalabilidad en el núcleo (_Core_):** Al no exigir que los routers mantengan estado por flujo, ni que retransmitan paquetes o sincronicen acuses de recibo, los conmutadores de paquetes pueden ser extremadamente simples, rápidos y económicos.
- **Interconexión de redes heterogéneas:** Permite interconectar tecnologías de enlace totalmente dispares (Ethernet, Wi-Fi, enlaces satelitales, fibra óptica) sin requerir que todas soporten mecanismos complejos de reserva de recursos o control de errores homogéneos.

---
### **3. Consecuencias para las capas superiores**

Debido a que IP delega la complejidad a los extremos de la red:

- Si una aplicación necesita una comunicación **confiable y ordenada** (como HTTP, transferencia de archivos o correo electrónico), debe apoyarse en protocolos de la capa de transporte que implementen control de errores y recuperación, como **TCP**.
- Si una aplicación prioriza la **velocidad o el tiempo real** y tolera pérdidas ocasionales (como VoIP o streaming en vivo), puede apoyarse en protocolos livianos como **UDP**.

---
## 3. ¿Cuántas redes clase A, B y C hay? ¿Cuántos hosts como máximo pueden tener cada una?

En el esquema de direccionamiento con clases (_Classful Addressing_, RFC 790), las direcciones IPv4 de 32 bits se estructuraban dividiendo los bits entre identificador de red (**NetID**) e identificador de anfitrión (**HostID**), identificando la clase según el patrón de bits iniciales del primer octeto:

---
### **1. Clase A**

- **Formato y rango:**
    - El primer octeto comienza siempre con el bit **`0`** (`0xxxxxxx`), abarcando el rango de primer octeto **`1` a `126`** (rango total `0.0.0.0` a `127.255.255.255`).
    - **NetID:** 1 octeto (8 bits).
    - **HostID:** 3 octetos (24 bits).
- **Cantidad de redes:**
    - Con 7 bits variables en el NetID: $2^7 = \mathbf{128\text{ redes}}$.
    - _(Nota: Comercialmente utilizables son **126 redes**, ya que la red `0.0.0.0/8` se reserva para direccionamiento local/por defecto y la red `127.0.0.0/8` para funciones de loopback local)_.
- **Cantidad máxima de hosts por red:**
    - Espacio total: $2^{24} = 16.777.216$ direcciones.
    - **Hosts útiles asignables:**  
        $\mathbf{2^{24} - 2 = 16.777.214\text{ hosts por red}}$
        _(Se descuentan 2 direcciones: la dirección de red con todos los bits de host en 0 y la de broadcast con todos los bits de host en 1)_.

---
### **2. Clase B**

- **Formato y rango:**
    - Los dos primeros bits están fijos en **`10`** (`10xxxxxx`), abarcando en el primer octeto de **`128` a `191`** (`128.0.0.0` a `191.255.255.255`).
    - **NetID:** 2 octetos (16 bits).
    - **HostID:** 2 octetos (16 bits).
- **Cantidad de redes:**
    - Con 14 bits variables restantes en la parte de red:  
        $\mathbf{2^{14} = 16.384\text{ redes}}$
- **Cantidad máxima de hosts por red:**
    - Espacio total: $2^{16} = 65.536$ direcciones.
    - **Hosts útiles asignables:**  
        $\mathbf{2^{16} - 2 = 65.534\text{ hosts por red}}$

---
### **3. Clase C**

- **Formato y rango:**
    - Los tres primeros bits están fijos en **`110`** (`110xxxxx`), abarcando en el primer octeto de **`192` a `223`** (`192.0.0.0` a `223.255.255.255`).
    - **NetID:** 3 octetos (24 bits).
    - **HostID:** 1 octeto (8 bits).
- **Cantidad de redes:**
    - Con 21 bits variables restantes en la parte de red:  
        $\mathbf{2^{21} = 2.097.152\text{ redes}}$
- **Cantidad máxima de hosts por red:**
    - Espacio total: $2^8 = 256$ direcciones.
    - **Hosts útiles asignables:**  
        $\mathbf{2^8 - 2 = 254\text{ hosts por red}}$

---
### **Cuadro Comparativo Resumen**

| Clase | Bits iniciales | Rango primer octeto |  Máscara por defecto  |        Cantidad de redes         | Cantidad máxima de hosts útiles |
| :---: | :------------: | :-----------------: | :-------------------: | :------------------------------: | :-----------------------------: |
| **A** |      `0`       |       1 – 126       |   `255.0.0.0` (/8)    | **$2^7 = 128$** _(126 útiles)_ | **$2^{24} - 2 = 16.777.214$** |
| **B** |      `10`      |      128 – 191      |  `255.255.0.0` (/16)  |     **$2^{14} = 16.384$**      |   **$2^{16} - 2 = 65.534$**   |
| **C** |     `110`      |      192 – 223      | `255.255.255.0` (/24) |    **$2^{21} = 2.097.152$**    |      **$2^8 - 2 = 254$**      |

---
## 4. ¿Qué son las subredes? ¿Por qué es importante siempre especificar la máscara de subred asociada?

### **1. ¿Qué son las subredes?**

Una **subred (_subnet_)** es una **división o partición lógica de una red IP**. Se obtiene tomando bits prestados de la porción de anfitrión (_HostID_) para asignarlos a la identificación de red, estructurando la jerarquía de direccionamiento en tres niveles: **Red, Subred y Host**.

Las principales motivaciones y características de las subredes son:

- **Uso eficiente de direcciones IP:** Permite que organizaciones que disponen de un bloque de red grande puedan segmentarlo en múltiples redes físicas más pequeñas, reduciendo notablemente el desperdicio de direcciones inherente al viejo esquema por clases.
- **Delimitación de dominios de difusión (_Broadcast Domains_):** Cada subred constituye un dominio de broadcast independiente. Al estar separadas entre sí por routers, se evita que el tráfico masivo de difusión local (por ejemplo, consultas ARP) sature toda la infraestructura.
- **Organización, gestión y seguridad:** Facilita la administración departamental o geográfica y permite aplicar políticas de seguridad y listas de control de acceso (_ACLs_) entre los distintos segmentos de la red.

---
### **2. ¿Por qué es importante siempre especificar la máscara de subred asociada?**

Una dirección IPv4 de 32 bits (por ejemplo, `192.0.10.77` o `172.16.4.21`) es únicamente un número binario que, por sí solo, **no contiene ninguna marca interna que indique dónde termina la identificación de la red y dónde comienzan los bits del host**.

Especificar siempre la máscara de subred (sea en formato decimal con puntos, como `255.255.255.192`, o en longitud de prefijo CIDR, como `/26`) resulta indispensable por las siguientes razones:

1. **Fin del esquema con clases (_Classless / CIDR_):**  
    Bajo el modelo clásico (_Classful_), la máscara venía implícita en el valor del primer octeto (Clase A `/8`, Clase B `/16`, Clase C `/24`). Con la introducción de **CIDR** y **VLSM**, los límites de clase se eliminaron por completo y los prefijos de red son de longitud variable, por lo que **es imposible interpretar una dirección IP sin su máscara explícita**.
2. **Cálculo de la dirección de subred y de broadcast:**  
    Todo dispositivo ejecuta una operación lógica **AND bit a bit** entre la dirección IP y la máscara de red para extraer la dirección de subred a la que pertenece:
    - Colocando en `0` todos los bits de la porción de host se obtiene la **dirección de red/subred**.
    - Colocando en `1` todos los bits de la porción de host se obtiene la **dirección de broadcast**.
    - De esa delimitación surge el rango exacto de IPs asignables a equipos y la cantidad máxima de hosts soportados.
3. **Determinación de entrega local vs. entrega remota (Toma de decisiones de ruteo):**  
    Cuando un host emisor desea despachar un paquete, aplica la máscara a su propia IP y a la IP de destino:
    - Si ambas pertenecen a la **misma subred**, sabe que el destino es local y realiza una **entrega directa** utilizando ARP para resolver la MAC en el enlace.
    - Si pertenecen a **subredes diferentes**, sabe que no puede comunicarse directamente a nivel de enlace y despacha el paquete de forma indirecta hacia la dirección de su **puerta de enlace predeterminada (_Default Gateway_)** para que sea encaminado por los routers.

---
## 5. ¿Cuál es la finalidad del campo Protocol en la cabecera IP? ¿A qué campos de la capa de transporte se asemeja en su funcionalidad?

### **1. Finalidad del campo _Protocol_ en la cabecera IP**

El campo **`Protocol`** (de 8 bits / 1 byte) en la cabecera del datagrama IPv4 cumple la función de **demultiplexación hacia la capa superior** cuando el paquete llega a su host de destino final.

- **Identificación del protocolo encapsulado:** Indica a cuál protocolo de nivel superior debe entregarse la carga útil (_payload_) transportada por el datagrama.
- **Valores característicos registrados por la IANA:**
    - **`6`** -> **TCP**
    - **`17`** -> **UDP**
    - **`1`** -> **ICMP**
    - **`2`** -> **IGMP**
    - **`4`** -> **IP-in-IP** (encapsulación)

Sin este identificador en la cabecera IP, el módulo de red del receptor sabría que el paquete llegó al host correcto, pero no sabría a qué entidad de software procesadora (la pila TCP, la pila UDP o el manejador de ICMP) entregarle los datos.

---
### **2. ¿A qué campos de la capa de transporte se asemeja en su funcionalidad?**

Se asemeja directamente a los **Números de Puerto** —específicamente al **Puerto Destino (_Destination Port_)**— presentes en las cabeceras de **TCP** y **UDP**:

- **Analogía funcional de demultiplexación:**
    - El **campo `Protocol`** en IP es el mecanismo que vincula la **Capa de Red con la Capa de Transporte**, determinando a qué _protocolo de transporte_ se le entrega el paquete.
    - Los **puertos destino** en TCP/UDP son el mecanismo que vincula la **Capa de Transporte con la Capa de Aplicación**, determinando a qué _proceso o socket de aplicación_ específico se le entrega el segmento o datagrama.

Ambos campos actúan como identificadores de despacho que permiten que múltiples entidades de la capa superior compartan un mismo canal o protocolo de la capa inferior sin interferencias.

---
## División en subredes

## 6. Para cada una de las siguientes direcciones IP (`172.16.58.223/26`, `163.10.5.49/27`, `128.10.1.0/23`, `10.1.0.0/24`, `8.40.11.179/12`) determine:
- **a. ¿De qué clase de red es la dirección dada (Clase A, B o C)?**
- **b. ¿Cuál es la dirección de subred?**
- **c. ¿Cuál es la cantidad máxima de hosts que pueden estar en esa subred?**
- **d. ¿Cuál es la dirección de broadcast de esa subred?**
- **e. ¿Cuál es el rango de direcciones IP válidas dentro de la subred?**

### **1. Reglas y Fórmulas Generales de Cálculo**

- **Clase tradicional:** Se determina a partir del valor del **primer octeto**:
    - **Clase A:** 1 a 126.
    - **Clase B:** 128 a 191.
    - **Clase C:** 192 a 223.
- **Bits de host ($h$):**  
    $h = 32 - \text{prefijo CIDR}$
- **Cantidad de hosts útiles:**  
    $\text{Hosts útiles} = 2^h - 2$ _(Se descuentan 2 direcciones: la de subred, con todos los bits de host en 0, y la de broadcast, con todos los bits de host en 1)_.
- **Dirección de subred:** Operación lógica `AND` bit a bit entre la dirección IP y la máscara de red.
- **Dirección de broadcast:** Dirección de subred con todos los bits de la porción de host puestos en `1`.
- **Rango útil:** Desde `(Dirección de subred + 1)` hasta `(Dirección de broadcast - 1)`.

---
### **2. Resolución Detallada por Dirección**

#### **1) `172.16.58.223/26`**

- **a. Clase:** **Clase B** (el primer octeto es 172, dentro de 128–191).
- **b. Dirección de subred:**
    - Máscara `/26` = `255.255.255.192` (quedan $h = 32 - 26 = 6$ bits de host).
    - Salto de bloque en el 4º octeto: $2^6 = 64$.
    - En el 4º octeto, `223` cae en el rango (ya que $64 \times 3 = 192$).
    - **Subred:** **`172.16.58.192/26`**
- **c. Cantidad máxima de hosts:**  
    $2^6 - 2 = 64 - 2 = \mathbf{62\text{ hosts útiles}}$
- **d. Dirección de broadcast:** **`172.16.58.255`** ($192 + 63$).
- **e. Rango de direcciones útiles:** **`172.16.58.193` a `172.16.58.254`**

---

#### **2) `163.10.5.49/27`**

- **a. Clase:** **Clase B** (el primer octeto es 163, dentro de 128–191).
- **b. Dirección de subred:**
    - Máscara `/27` = `255.255.255.224` (quedan $h = 32 - 27 = 5$ bits de host).
    - Salto de bloque en el 4º octeto: $2^5 = 32$.
    - En el 4º octeto, `49` cae en el rango (ya que $32 \times 1 = 32$).
    - **Subred:** **`163.10.5.32/27`**
- **c. Cantidad máxima de hosts:**  
    $2^5 - 2 = 32 - 2 = \mathbf{30\text{ hosts útiles}}$
- **d. Dirección de broadcast:** **`163.10.5.63`** ($32 + 31$).
- **e. Rango de direcciones útiles:** **`163.10.5.33` a `163.10.5.62`**

---
#### **3) `128.10.1.0/23`**

- **a. Clase:** **Clase B** (el primer octeto es 128, dentro de 128–191).
- **b. Dirección de subred:**
    - Máscara `/23` = `255.255.254.0` (quedan $h = 32 - 23 = 9$ bits de host).
    - La máscara afecta al 3º octeto (`254`), con salto de bloque: $256 - 254 = 2$ (múltiplos de 2 en el 3º octeto: 0, 2, 4...).
    - En el 3º octeto, `1` pertenece al bloque que inicia en `0` (rango del 3º octeto de 0 a 1).
    - **Subred:** **`128.10.0.0/23`**
- **c. Cantidad máxima de hosts:**  
    $2^9 - 2 = 512 - 2 = \mathbf{510\text{ hosts útiles}}$
- **d. Dirección de broadcast:** **`128.10.1.255`**
- **e. Rango de direcciones útiles:** **`128.10.0.1` a `128.10.1.254`**

---

#### **4) `10.1.0.0/24`**

- **a. Clase:** **Clase A** (el primer octeto es 10, dentro de 1–126).
- **b. Dirección de subred:**
    - Máscara `/24` = `255.255.255.0` (quedan $h = 32 - 24 = 8$ bits de host).
    - Los primeros tres octetos quedan fijos y el 4º octeto es puramente de host (`0`).
    - **Subred:** **`10.1.0.0/24`**
- **c. Cantidad máxima de hosts:**  
    $2^8 - 2 = 256 - 2 = \mathbf{254\text{ hosts útiles}}$
- **d. Dirección de broadcast:** **`10.1.0.255`**
- **e. Rango de direcciones útiles:** **`10.1.0.1` a `10.1.0.254`**

---

#### **5) `8.40.11.179/12`**

- **a. Clase:** **Clase A** (el primer octeto es 8, dentro de 1–126).
- **b. Dirección de subred:**
    - Máscara `/12` = `255.240.0.0` (quedan $h = 32 - 12 = 20$ bits de host).
    - La máscara afecta al 2º octeto (`240`), con salto de bloque: $256 - 240 = 16$ (múltiplos de 16: 0, 16, 32, 48...).
    - En el 2º octeto, `40` cae en el rango. Los octetos 3 y 4 corresponden a bits de host puestos en 0.
    - **Subred:** **`8.32.0.0/12`**
- **c. Cantidad máxima de hosts:**  
    $2^{20} - 2 = 1.048.576 - 2 = \mathbf{1.048.574\text{ hosts útiles}}$
- **d. Dirección de broadcast:** **`8.47.255.255`**
- **e. Rango de direcciones útiles:** **`8.32.0.1` a `8.47.255.254`**

---

### **3. Tabla Resumen Comparativa**

|Dirección IP dada|Clase|Dirección de Subred|Máscara Decimal|Hosts Útiles|Dirección de Broadcast|Rango de IPs Útiles|
|:--|:-:|:--|:--|:-:|:--|:--|
|**`172.16.58.223/26`**|**B**|**`172.16.58.192`**|`255.255.255.192`|**62**|**`172.16.58.255`**|`172.16.58.193` – `172.16.58.254`|
|**`163.10.5.49/27`**|**B**|**`163.10.5.32`**|`255.255.255.224`|**30**|**`163.10.5.63`**|`163.10.5.33` – `163.10.5.62`|
|**`128.10.1.0/23`**|**B**|**`128.10.0.0`**|`255.255.254.0`|**510**|**`128.10.1.255`**|`128.10.0.1` – `128.10.1.254`|
|**`10.1.0.0/24`**|**A**|**`10.1.0.0`**|`255.255.255.0`|**254**|**`10.1.0.255`**|`10.1.0.1` – `10.1.0.254`|
|**`8.40.11.179/12`**|**A**|**`8.32.0.0`**|`255.240.0.0`|**1.048.574**|**`8.47.255.255`**|`8.32.0.1` – `8.47.255.254`|

---
## 7. Su organización cuenta con la dirección `128.50.10.0`. Indique:
- **a. ¿Es una dirección de red o de host?**
- **b. Clase a la que pertenece y máscara de clase.**
- **c. Cantidad de hosts posibles.**
- **d. Se necesitan crear, al menos, 513 subredes. Indique:**
  - i. Máscara necesaria.
  - ii. Cantidad de redes asignables.
  - iii. Cantidad de hosts por subred.
  - iv. Dirección de la subred 710.
  - v. Dirección de broadcast de la subred 710.

### **a. ¿Es una dirección de red o de host?**

Es una **dirección de host**.

- **Justificación:** Si se considera la dirección bajo el esquema clásico por clases (sin una máscara explícita que indique subnetting previo), pertenece a la **Clase B**. En una red Clase B, los primeros 16 bits corresponden a la identificación de red (**NetID**) y los últimos 16 bits a los anfitriones (**HostID**). Como el tercer octeto contiene el valor `10` (no todos ceros en la porción de host), se trata de la IP de un host dentro de la red principal `128.50.0.0`. _(Solo podría ser dirección de subred si ya estuviera definida una máscara igual o mayor a `/24`)_.

---
### **b. Clase a la que pertenece y máscara de clase**

- **Clase:** **Clase B**  
    _(El primer octeto es `128`, dentro del rango reglamentario de 128 a 191 cuyo patrón binario comienza con `10`)_.
- **Máscara por defecto de clase:** **`255.255.0.0`** (prefijo **`/16`**).

---
### **c. Cantidad de hosts posibles (en la red original sin subnetear)**

En una red Clase B original se tienen **16 bits para hosts**:

- **Total de direcciones:** $2^{16} = 65.536$.
- **Cantidad de hosts posibles (útiles):**  
    $\mathbf{2^{16} - 2 = 65.534\text{ hosts}}$

---
### **d. Subnetting para al menos 513 subredes**

Tomando la red base `128.50.0.0/16`:
#### **i. Máscara necesaria**

Para determinar la cantidad de bits de subred ($b_s$) a tomar prestados del campo de host:

- Con 9 bits: $2^9 = 512$ subredes (no alcanza, faltaría 1).
- Con **10 bits**: $2^{10} = 1024$ subredes (cubre holgadamente el requisito de 513).

Sumando esos 10 bits a la máscara de clase (`/16`): $\text{Prefijo CIDR} = 16 + 10 = \mathbf{/26}$

- **En binario:** `11111111.11111111.11111111.11000000`
- **En notación decimal punteada:** **`255.255.255.192`**

---
#### **ii. Cantidad de redes asignables**

Con los 10 bits tomados para subred: $\mathbf{2^{10} = 1024\text{ subredes asignables}}$  
_(Bajo el estándar actual RFC 1878 / CIDR, todas las subredes son plenamente utilizables, incluidas la subred cero y la última)_.

---
#### **iii. Cantidad de hosts por subred**

De los 32 bits totales de la dirección IP, al utilizar 26 para red/subred, quedan: $b_h = 32 - 26 = 6\text{ bits para hosts}$

- **Cantidad de hosts útiles por subred:**  
    $\mathbf{2^6 - 2 = 64 - 2 = 62\text{ hosts por subred}}$

---
#### **iv. Dirección de la subred 710**

Siguiendo el procedimiento estándar para calcular la _n-ésima_ subred:

1. Al número de subred deseada se le resta 1:  
    $710 - 1 = \mathbf{709}$
2. Se convierte 709 a binario en los **10 bits de subred**:  
    $709_{10} = \mathbf{1011000101_2}$
3. Se distribuyen estos 10 bits en la estructura de la dirección:
    - **Primeros 2 octetos (Red):** `128.50.`
    - **3º octeto:** Los primeros 8 bits de subred $\rightarrow \mathbf{10110001_2} = 128 + 32 + 16 + 1 = \mathbf{177}$.
    - **4º octeto:** Los 2 bits restantes de subred seguidos de los 6 bits de host en `0`:  
        $\mathbf{01}\underbrace{000000}_{\text{host}} = 01000000_2 = \mathbf{64}$.

- **Dirección de la subred 710:** **`128.50.177.64/26`**

---
#### **v. Dirección de broadcast de la subred 710**

Para hallar el broadcast de la subred, se colocan en **`1`** todos los 6 bits de la porción de host:

- **4º octeto:** $\mathbf{01}\underbrace{111111}_{\text{host}} = 64 + 63 = \mathbf{127}$.
- **Dirección de broadcast de la subred 710:** **`128.50.177.127`**

_(Rango de hosts útiles asignables en esa subred: `128.50.177.65` a `128.50.177.126`)_.

---
## 8. Si usted estuviese a cargo de la administración del bloque IP `195.200.45.0/24`
- **a. ¿Qué máscara utilizaría si necesita definir al menos 9 subredes?**
- **b. Indique la dirección de subred de las primeras 9 subredes.**
- **c. Seleccione una e indique dirección de broadcast y rango de direcciones asignables en esa subred.**

### **a. ¿Qué máscara utilizaría si necesita definir al menos 9 subredes?**

Para determinar la cantidad de bits de subred ($b_s$) a tomar prestados de la porción de host:

- Con 3 bits: $2^3 = 8$ subredes (no alcanza, faltaría 1).
- Con **4 bits**: $2^4 = 16$ subredes (permite cubrir el requerimiento de al menos 9 subredes).

Sumando estos 4 bits al prefijo de red original (`/24`): $\text{Prefijo CIDR} = 24 + 4 = \mathbf{/28}$

- **En notación decimal punteada:**  
    Los primeros 3 octetos son todos 1s (`255.255.255.`) y el 4º octeto toma 4 bits en 1:  
    $11110000_2 = 128 + 64 + 32 + 16 = \mathbf{240}$.  
    **Máscara de subred:** **`255.255.255.240`**

---
### **b. Dirección de subred de las primeras 9 subredes**

Con una máscara **/28**, quedan $32 - 28 = 4$ bits para host, lo que determina un tamaño de bloque o salto en el 4º octeto de: $2^4 = \mathbf{16}$

Las subredes avanzan en múltiplos de 16 en el último octeto:

1. **Subred 1:** **`195.200.45.0/28`**
2. **Subred 2:** **`195.200.45.16/28`**
3. **Subred 3:** **`195.200.45.32/28`**
4. **Subred 4:** **`195.200.45.48/28`**
5. **Subred 5:** **`195.200.45.64/28`**
6. **Subred 6:** **`195.200.45.80/28`**
7. **Subred 7:** **`195.200.45.96/28`**
8. **Subred 8:** **`195.200.45.112/28`**
9. **Subred 9:** **`195.200.45.128/28`**

_(Nota: En total se generan 16 subredes, llegando hasta `195.200.45.240/28`)_.

---
### **c. Selección de una subred, broadcast y rango asignable**

Tomando como ejemplo la **Subred 3 (`195.200.45.32/28`)**:

- **Dirección de subred seleccionada:** **`195.200.45.32`**
- **Dirección de broadcast:**  
    Se obtiene poniendo en 1 todos los bits de host (sumando $16 - 1 = 15$ a la dirección de red):  
    $32 + 15 = \mathbf{47} \quad \longrightarrow \quad \mathbf{195.200.45.47}$
- **Rango de direcciones IP asignables (útiles):**  
    Desde la primera dirección posterior a la de red hasta la anterior a la de broadcast:  
    **`195.200.45.33` a `195.200.45.46`**  
    _(Admite $2^4 - 2 = \mathbf{14\text{ hosts útiles}}$)_.

---
## 9. Dado el siguiente gráfico:

![[Pasted image 20261201185929.png]]

**Diagrama de red:**
- **Internet** se conecta mediante un enlace (`191.26.145.0/24`) a la interfaz `eth2` del `Router B` (IP `191.26.145.20`), frente a la IP `191.26.145.1` del lado de Internet.
- `Router B` conecta, por `eth0` (`172.26.22.1`), a la red `172.26.22.0/30` hacia el `Router A` (`eth1`: `172.26.22.3`).
- `Router B` conecta, por `eth1` (`172.17.10.14`), a la red `172.17.10.0/28` hacia el `Router C` (`eth1`: `172.17.10.17`).
- `Router A` conecta por `eth0` (`192.168.5.1`) a la red `192.168.5.0/24` (switch con hosts).
- `Router C` conecta por `eth0` (`10.0.10.1`) a la red `10.0.10.0/24` (switch con hosts).

- **a. Verifique si es correcta la asignación de direcciones IP y, en caso de no serlo, modifique la misma para que lo sea.**
- **b. ¿Cuántos bits se tomaron para hacer subredes en la red `10.0.10.0/24`? ¿Cuántas subredes se podrían generar?**
- **c. Para cada una de las redes utilizadas indique si son públicas o privadas.**

### **a. Verificación de la asignación de direcciones IP**

Al analizar cada uno de los enlaces y redes de la topología:

1. **Red WAN hacia Internet (`191.26.145.0/24`):**
    - **Internet:** `191.26.145.1` (Válida).
    - **Router B (eth2):** `191.26.145.20` (Válida, dentro del rango `191.26.145.1` a `191.26.145.254`).
    - **Estado:** **Correcto**.
      
2. **LAN de Router A (`192.168.5.0/24`):**
    - **Router A (eth0):** `192.168.5.1` (Válida, dentro del rango `192.168.5.1` a `192.168.5.254`).
    - **Estado:** **Correcto**.
      
3. **LAN de Router C (`10.0.10.0/24`):**
    - **Router C (eth0):** `10.0.10.1` (Válida, dentro del rango `10.0.10.1` a `10.0.10.254`).
    - **Estado:** **Correcto**.
      
4. **Enlace punto a punto Router B <-> Router A (`172.26.22.0/30`):**
    - Máscara **/30** (bloque de 4 direcciones: $2^2 = 4$):
        - Dirección de subred: `172.26.22.0`
        - Rango de IPs útiles: **`172.26.22.1` y `172.26.22.2`**
        - Dirección de broadcast: `172.26.22.3`
    - **Router B (eth0):** `172.26.22.1` -> Válida.
    - **Router A (eth1):** figura configurada con **`172.26.22.3`** -> **INCORRECTA**.
        - **Error:** Se asignó la **dirección de broadcast** de la subred, la cual no puede asignarse a ninguna interfaz de host ni router.
        - **Modificación propuesta:** Asignar **`172.26.22.2`** a `Router A (eth1)`.
          
5. **Enlace punto a punto Router B <-> Router C (`172.17.10.0/28`):**
    - Máscara **/28** (bloque de 16 direcciones: $2^4 = 16$):
        - Dirección de subred: `172.17.10.0`
        - Rango de IPs útiles: **`172.17.10.1` a `172.17.10.14`**
        - Dirección de broadcast: `172.17.10.15`
    - **Router B (eth1):** `172.17.10.14` -> Válida (última IP útil).
    - **Router C (eth1):** figura configurada con **`172.17.10.17`** -> **INCORRECTA**.
        - **Error:** La IP `172.17.10.17` pertenece a la **siguiente subred** (`172.17.10.16/28`), por lo que está fuera del espacio de direccionamiento de este enlace y no habría conectividad directa a nivel de enlace entre B y C.
        - **Modificación propuesta:** Asignar una IP libre dentro del rango útil de la subred, por ejemplo **`172.17.10.2`** (o `172.17.10.1`) a `Router C (eth1)`.
    - Además, se desperdician hosts usando la máscara `/28`. Se podría usar la red `172.26.22.4/30` (o cualquier otro bloque de red libre pero con máscara `/30`).

---
### **b. Subredes en la red `10.0.10.0/24`**

- **Clase original:** La dirección pertenece originalmente a la **Clase A** (`10.0.0.0/8`), cuya máscara por defecto es `/8` (8 bits de red y 24 bits de host).
- **Bits tomados para subred:**  
    Al utilizar la máscara `/24`, se tomaron prestados de la porción de host: $24 - 8 = \mathbf{16\text{ bits de subred}}$
- **Cantidad de subredes que se pueden generar:**  
    Con 16 bits de subred se pueden generar: $2^{16} = \mathbf{65.536\text{ subredes}}$ _(Cada una de estas subredes alberga $2^8 - 2 = 254$ hosts útiles)_.

---
### **c. Clasificación de las redes en Públicas o Privadas (RFC 1918)**

Recordando los rangos privados definidos en la **RFC 1918**:

- `10.0.0.0` a `10.255.255.255` (`10.0.0.0/8`)
- `172.16.0.0` a `172.31.255.255` (`172.16.0.0/12`)
- `192.168.0.0` a `192.168.255.255` (`192.168.0.0/16`)

|Red en la Topología|Clasificación|Justificación|
|:--|:-:|:--|
|**`191.26.145.0/24`**|**Pública**|No pertenece a ninguno de los bloques reservados de la RFC 1918. Es una red enrutable globalmente en Internet.|
|**`172.26.22.0/30`**|**Privada**|Cae dentro del bloque privado `172.16.0.0/12` (específicamente en el rango `172.26.x.x`).|
|**`172.17.10.0/28`**|**Privada**|Cae dentro del bloque privado `172.16.0.0/12` (específicamente en el rango `172.17.x.x`).|
|**`192.168.5.0/24`**|**Privada**|Cae dentro del bloque privado `192.168.0.0/16`.|
|**`10.0.10.0/24`**|**Privada**|Cae dentro del bloque privado `10.0.0.0/8`.|

---
## CIDR

## 10. ¿Qué es CIDR (Class Interdomain routing)? ¿Por qué resulta útil?

### **1. ¿Qué es CIDR?**

**CIDR** (_Classless Inter-Domain Routing_ / Enrutamiento Entre Dominios sin Clases), estandarizado en 1993 a través de las RFC 1517, 1518 y 1519 (sucediendo a la RFC 1338), es una estrategia arquitectónica que **eliminó el concepto rígido de clases tradicionales de direcciones IPv4 (Clase A, B y C)**.

- **Direccionamiento sin clases (_Classless_):**  
    Bajo el esquema tradicional (_Classful_), la máscara de red venía fijada de forma implícita por los primeros bits del primer octeto (`/8` para Clase A, `/16` para Clase B y `/24` para Clase C). Con CIDR, los límites entre la porción de red y la de host se volvieron totalmente arbitrarios y flexibles: **toda dirección IP debe acompañarse explícitamente de una máscara de subred o longitud de prefijo** (notación `/X`).
- **Asignación contigua y jerárquica:**  
    Permitió a la IANA y a los Registros Regionales de Internet (RIRs como LACNIC, ARIN, RIPE, APNIC y AfriNIC) asignar bloques contiguos de direcciones IP según la necesidad real de los proveedores de servicios de Internet (ISPs) y regiones geográficas, sin ceñirse a tamaños fijos de 256 o 65.536 direcciones.

---
### **2. ¿Por qué resulta útil?**

La adopción de CIDR fue fundamental a principios de la década de 1990 para solucionar dos problemas críticos que amenazaban la viabilidad y continuidad de Internet:

#### **a. Freno al crecimiento desmedido de las tablas de ruteo (_Supernetting_ / Agregación de prefijos)**
- **El problema:** En el esquema con clases, cada red asignada (especialmente el auge de redes Clase C) requería una entrada independiente en las tablas de ruteo de los routers del _core_ de Internet que ejecutan BGP. Esto generaba un crecimiento exponencial de las tablas que estaba desbordando la capacidad de memoria y procesamiento del hardware disponible.
- **La solución con CIDR:** Permite la **sumarización o agregación de rutas (_Supernetting_)**. Un router puede tomar múltiples bloques de red contiguos y publicarlos hacia el exterior como una **única entrada de superred resumida** con un prefijo más corto.
    - _Ejemplo:_ En lugar de anunciar individualmente cuatro redes Clase C contiguas (`192.168.0.0/24`, `192.168.1.0/24`, `192.168.2.0/24` y `192.168.3.0/24`), mediante CIDR se pueden resumir y anunciar como una sola ruta agregada: **`192.168.0.0/22`**.

#### **b. Prevención del agotamiento prematuro de direcciones IPv4**
- **El problema:** Las organizaciones cuyos requerimientos superaban los 254 hosts de una Clase C solicitaban un bloque Clase B completo (65.534 hosts útiles), desperdiciando miles de direcciones libres no utilizadas y agotando rápidamente el espacio de Clase B.
- **La solución con CIDR:** Permite asignar bloques de tamaño exacto a la necesidad real (por ejemplo, otorgar un bloque `/22` de 1022 hosts o un `/20` de 4094 hosts), optimizando y extendiendo la vida útil del espacio de direccionamiento IPv4.

---
## 11. ¿Cómo publicaría un router las siguientes redes si se aplica CIDR?
- **a. `198.10.1.0/24`**
- **b. `198.10.0.0/24`**
- **c. `198.10.3.0/24`**
- **d. `198.10.2.0/24`**

### 198.10.0.0/22

### **1. Análisis y Ordenamiento de las Redes**

Para sumarizar o agregar rutas contiguas en una única entrada de **superred (_supernet_)** mediante CIDR, primero se ordenan de menor a mayor según su dirección de red:

1. `198.10.0.0/24`
2. `198.10.1.0/24`
3. `198.10.2.0/24`
4. `198.10.3.0/24`

Las cuatro redes comparten de manera idéntica los primeros dos octetos (`198.10.`), por lo que la variación reside en el **tercer octeto**.

---
### **2. Descomposición Binaria del Tercer Octeto**

Al convertir a binario los valores del tercer octeto (0, 1, 2 y 3) junto a sus longitudes de prefijo originales (`/24`):

```
Red               1º octeto   2º octeto       3º octeto       4º octeto
198.10.0.0/24  -> 11000110 .  00001010 . |000000|00 . 00000000
198.10.1.0/24  -> 11000110 .  00001010 . |000000|01 . 00000000
198.10.2.0/24  -> 11000110 .  00001010 . |000000|10 . 00000000
198.10.3.0/24  -> 11000110 .  00001010 . |000000|11 . 00000000
                                          ^^^^^^
                                       6 bits comunes
```

---
### **3. Cálculo de la Máscara y Prefijo de la Superred**

1. **Bits comunes en el prefijo:**
    - **1º octeto:** 8 bits en común (`198`).
    - **2º octeto:** 8 bits en común (`10`).
    - **3º octeto:** Los primeros **6 bits** son idénticos (`000000`).
    - **Total de bits comunes:** $8 + 8 + 6 = \mathbf{22\text{ bits}}$.
2. **Bits variables:**
    - Los últimos 2 bits del 3º octeto toman todas las combinaciones posibles desde `00` hasta `11` ($2^2 = 4$ redes contiguas completas).
3. **Máscara de subred resultante:**
    - **Formato binario:**  
        `11111111 . 11111111 . 11111100 . 00000000`
    - **Formato decimal punteado:**  
        `255.255.252.0`  
        _(ya que $11111100_2 = 128 + 64 + 32 + 16 + 8 + 4 = 252$)_.

---
### **4. Verificación de Condiciones para la Agregación**

- **Contigüidad:** Abarcan el bloque ininterrumpido desde `198.10.0.0` hasta `198.10.3.255`.
- **Potencia de 2:** La cantidad de redes es 4 ($2^2$).
- **Límite de bloque natural:** La primera red inicia en `0`, que es un múltiplo exacto del tamaño de bloque ($2^{24-22} = 4$) en el tercer octeto.

---
### **Respuesta Final**

El router publicará esas cuatro redes como una **única ruta agregada**:

$\mathbf{198.10.0.0/22}$ _(o con máscara decimal: **`198.10.0.0` con máscara `255.255.252.0`**)_.

> **Beneficio:** Esta agregación reduce en un 75% las entradas en las tablas de ruteo de los routers vecinos (reemplaza cuatro anuncios de red Clase C independientes por una sola entrada de superred).

---
## 12. Listar las redes involucradas en los siguientes bloques CIDR:
- `200.56.168.0/21`
- `195.24.0.0/13`
- `195.24/13`

### **1. Bloque `200.56.168.0/21`**

- **Clase original de la IP base:** **Clase C** (el primer octeto es `200`, cuyo prefijo natural es `/24`).  
    El objetivo del ejercicio es determinar **cuáles redes Clase C (`/24`) están agrupadas o sumarizadas dentro de esta superred `/21`**.

#### **Cálculo:**

1. **Diferencia de bits:**  
    $24 - 21 = \mathbf{3\text{ bits}}$ Por lo tanto, este bloque agrupa $2^3 = \mathbf{8\text{ redes Clase C}}$ contiguas.
2. **Octeto afectado:**  
    La máscara `/21` abarca 16 bits completos en los dos primeros octetos (`200.56.`), afectando al **tercer octeto** con $21 - 16 = 5$ bits de red y dejando $8 - 5 = 3$ bits variables.
3. **Salto de bloque en el tercer octeto:**  
    $2^3 = \mathbf{8}$ El tercer octeto comienza en `168` (notar que $168 = 8 \times 21$, límite natural de bloque) y se extiende hasta $168 + 8 - 1 = 175$.

#### **Redes Clase C (`/24`) involucradas:**

1. **`200.56.168.0/24`**
2. **`200.56.169.0/24`**
3. **`200.56.170.0/24`**
4. **`200.56.171.0/24`**
5. **`200.56.172.0/24`**
6. **`200.56.173.0/24`**
7. **`200.56.174.0/24`**
8. **`200.56.175.0/24`**

_(Rango total de direcciones que cubre el bloque: desde `200.56.168.0` hasta `200.56.175.255`, equivalente a 2048 direcciones IP totales / 2046 hosts útiles)_.

---
### **2. Bloque `195.24.0.0/13`**

- **Clase original de la IP base:**
    - En términos estrictos de direccionamiento con clases, `195.x.x.x` es de **Clase C** (`/24`).
    - Si se analiza la agregación respecto de redes **Clase C (`/24`)**:
        - Bits variables entre `/13` y `/24`: $24 - 13 = 11$ bits.
        - Agrupa $2^{11} = \mathbf{2048\text{ redes Clase C}}$ (desde `195.24.0.0/24` hasta `195.31.255.0/24`).
    - Si se analiza respecto del límite en el **segundo octeto** (frontera de **Clase B `/16`**):
        - Bits variables entre `/13` y `/16`: $16 - 13 = \mathbf{3\text{ bits}}$ en el segundo octeto.
        - Agrupa $2^3 = \mathbf{8\text{ bloques equivalentes a Clase B (/16)}}$ contiguos.

#### **Cálculo en el segundo octeto:**

- La máscara `/13` abarca 8 bits en el primer octeto (`195.`) y **5 bits en el segundo octeto**.
- Bits variables en el segundo octeto: $8 - 5 = 3$ bits $\rightarrow$ salto de bloque: $2^3 = \mathbf{8}$.
- El segundo octeto inicia en `24` (múltiplo de 8) y abarca hasta $24 + 8 - 1 = \mathbf{31}$.

#### **Redes involucradas (desglosadas a nivel `/16`):**

1. **`195.24.0.0/16`**
2. **`195.25.0.0/16`**
3. **`195.26.0.0/16`**
4. **`195.27.0.0/16`**
5. **`195.28.0.0/16`**
6. **`195.29.0.0/16`**
7. **`195.30.0.0/16`**
8. **`195.31.0.0/16`**

_(Rango total de direcciones que cubre el bloque: desde `195.24.0.0` hasta `195.31.255.255`, equivalente a $2^{19} = 524.288$ direcciones IP)_.

---
### **3. Bloque `195.24/13`**

- **Notación compacta CIDR:**  
    En las especificaciones originales de CIDR (RFC 1519) y en la configuración de tablas de ruteo de diversos routers, es habitual omitir los octetos finales que están completamente en cero cuando están fuera de la longitud del prefijo.
- **Equivalencia:**  
    La expresión **`195.24/13` es exactamente idéntica a `195.24.0.0/13`**.
    - Como el prefijo es `/13`, solo los primeros 13 bits son significativos para identificar la red (los 8 bits del primer octeto `195` y los primeros 5 bits del segundo octeto `24`), completándose los 19 bits restantes con ceros binarios.
- **Redes involucradas:**  
    Involucra exactamente las mismas **8 redes `/16`** (o 2048 redes `/24`) que el bloque anterior:  
    **Desde `195.24.0.0` hasta `195.31.255.255`**.

---
## 13. El bloque CIDR `128.0.0.0/2` o `128/2`, ¿Equivale a listar todas las direcciones de red de clase B? ¿Cuál sería el bloque CIDR que agrupa todas las redes de clase A?

### **1. ¿El bloque `128.0.0.0/2` (o `128/2`) equivale a listar todas las direcciones de red de clase B?**

**Sí, equivale exactamente a agrupar todo el espacio de direcciones de la Clase B.**

#### **Demostración y Justificación:**

1. **Regla de clase B en binario:**  
    Bajo el direccionamiento con clases clásico (RFC 790), una dirección IP pertenece a la **Clase B** si y solo si sus **dos primeros bits más significativos son estrictamente `10`**: $\mathbf{10}xxxxxx\text{ }.\text{ }xxxxxxxx\text{ }.\text{ }xxxxxxxx\text{ }.\text{ }xxxxxxxx$
2. **Definición del prefijo CIDR `/2`:**  
    Un prefijo **/2** fija exactamente los **primeros 2 bits** de la dirección IP de 32 bits y deja libres los 30 bits restantes para tomar cualquier combinación posible de ceros y unos:
    - Dirección base: `128.0.0.0` $\rightarrow \mathbf{10}000000.00000000.00000000.00000000$.
    - Al aplicar la máscara `/2` (`11000000.00000000.00000000.00000000` = `192.0.0.0`), se fija el prefijo binario en **`10`**.
3. **Rango de direcciones cubierto por `128.0.0.0/2`:**
    - **Primera dirección posible** (30 bits libres en `0`):  
        $\mathbf{10}000000.00000000.00000000.00000000 = \mathbf{128.0.0.0}$
    - **Última dirección posible** (30 bits libres en `1`):  
        $\mathbf{10}111111.11111111.11111111.11111111 = \mathbf{191.255.255.255}$
4. **Conclusión:**  
    El rango abarcado es exactamente desde **`128.0.0.0` hasta `191.255.255.255`**, que coincide de forma unívoca con el rango completo de la Clase B.

---
### **2. ¿Cuál sería el bloque CIDR que agrupa todas las redes de clase A?**

El bloque CIDR que agrupa a todas las redes de Clase A es:

$\mathbf{0.0.0.0/1}\quad \text{(o de forma compacta, }\mathbf{0/1}\text{)}$

#### **Justificación:**

1. **Regla de clase A en binario:**  
    Una dirección pertenece a la **Clase A** si y solo si su **primer bit más significativo es un `0`**: $\mathbf{0}xxxxxxx\text{ }.\text{ }xxxxxxxx\text{ }.\text{ }xxxxxxxx\text{ }.\text{ }xxxxxxxx$
2. **Definición del prefijo CIDR `/1`:**  
    Un prefijo **/1** fija únicamente el **primer bit** de la dirección IP en `0` y deja libres los 31 bits restantes:
    - **Primera dirección:**  
        $\mathbf{0}0000000.00000000.00000000.00000000 = \mathbf{0.0.0.0}$
    - **Última dirección:**  
        $\mathbf{0}1111111.11111111.11111111.11111111 = \mathbf{127.255.255.255}$
3. **Conclusión:**  
    El bloque **`0.0.0.0/1`** cubre el rango continuo desde **`0.0.0.0` hasta `127.255.255.255`**, abarcando la totalidad del espacio reservado para la Clase A.

---

### **Cuadro Comparativo: Representación CIDR de las Clases Tradicionales**

|Clase|Patrón de bits iniciales|Rango en decimal|Bloque CIDR equivalente|Máscara Decimal|
|:-:|:-:|:-:|:-:|:-:|
|**A**|**`0...`**|`0.0.0.0` – `127.255.255.255`|**`0.0.0.0/1`** _(o `0/1`)_|`128.0.0.0`|
|**B**|**`10...`**|`128.0.0.0` – `191.255.255.255`|**`128.0.0.0/2`** _(o `128/2`)_|`192.0.0.0`|
|**C**|**`110...`**|`192.0.0.0` – `223.255.255.255`|**`192.0.0.0/3`** _(o `192/3`)_|`224.0.0.0`|
|**D** _(Multicast)_|**`1110...`**|`224.0.0.0` – `239.255.255.255`|**`224.0.0.0/4`** _(o `224/4`)_|`240.0.0.0`|
|**E** _(Reservada)_|**`1111...`**|`240.0.0.0` – `255.255.255.255`|**`240.0.0.0/4`** _(o `240/4`)_|`240.0.0.0`|

---
## VLSM

## 14. ¿Qué es y para qué se usa VLSM?

### **1. ¿Qué es VLSM?**

**VLSM** (_Variable-Length Subnet Masking_ / Máscara de Subred de Longitud Variable, definido formalmente en las RFC 1009 y RFC 1878) es una técnica de diseño y división de redes que permite **aplicar máscaras de subred de diferente longitud a distintas subredes derivadas de un mismo bloque de direcciones IP**.

- **Diferencia con el Subnetting tradicional (de máscara fija / FLSM):**  
    En el subnetting clásico o fijo, una vez elegida la cantidad de bits a tomar prestados de la porción de host, **todas las subredes creadas deben utilizar exactamente la misma máscara**. Por lo tanto, todas las subredes quedan forzadas a tener el mismo tamaño y la misma capacidad máxima de hosts.
- **Mecanismo jerárquico de VLSM:**  
    VLSM concibe el subnetting como un proceso recursivo o en cascada: **una subred previamente creada puede volverse a subnetear en subredes aún más pequeñas**. De esta manera, coexisten dentro de la misma organización prefijos con diferentes longitudes (por ejemplo, subredes `/25`, `/26`, `/27` y `/30`).

---
### **2. ¿Para qué se usa VLSM?**

VLSM surgió como una de las herramientas fundamentales para mitigar el agotamiento del espacio de direcciones IPv4 y resolver limitaciones críticas del diseño de redes:

#### **a. Minimizar el desperdicio de direcciones IP (Uso eficiente del espacio de direccionamiento)**

En topologías reales, las necesidades de hosts entre los distintos segmentos de red son muy dispares (por ejemplo, una LAN departamental grande con 120 hosts conviviendo con enlaces punto a punto entre routers que solo conectan 2 interfaces).

- Si se usara subnetting fijo dimensionado para la subred más grande (por ejemplo, redes `/25` de 126 hosts útiles), un enlace entre dos routers desperdiciaría 124 direcciones IP.
- Con VLSM, a la LAN grande se le asigna un prefijo `/25` (126 hosts útiles), a segmentos medianos un `/27` (30 hosts) y a los enlaces punto a punto se les asigna una máscara **/30** (exactamente 2 hosts útiles), **adaptando el tamaño de cada subred al requerimiento real de la topología**.

#### **b. Permitir la implementación de topologías complejas con bloques IP limitados**

Cuando una organización dispone de un bloque de direcciones acotado (como una única red Clase C `/24` de 254 hosts) y necesita cubrir múltiples segmentos de diferentes tamaños, el subnetting fijo muchas veces no alcanza matemáticamente (al fijar la máscara en el tamaño de la red mayor, la cantidad de subredes resultantes es insuficiente para todos los segmentos). VLSM hace posible la cobertura completa de todos los segmentos mediante divisiones sucesivas a partir de ese único bloque.

#### **c. Facilitar la sumarización jerárquica de rutas (_Route Summarization_)**

Al estructurar las subredes en bloques continuos de diferente granularidad, los routers pueden agrupar múltiples subredes de una misma rama y anunciarlas hacia el exterior mediante una única ruta agregada, reduciendo la carga y el tamaño de las tablas de ruteo.

---
## 15. Describa, con sus palabras, el mecanismo para dividir subredes utilizando VLSM.

El diseño de direccionamiento mediante **VLSM (_Variable-Length Subnet Masking_)** se basa en un principio jerárquico recursivo: en lugar de forzar a todas las subredes a compartir una máscara fija, **se realizan divisiones sucesivas sobre los bloques remanentes en subredes progresivamente más pequeñas a medida que cambian los requerimientos.**

El procedimiento estructurado paso a paso es el siguiente:

---
### **1. Relevamiento y dimensionamiento de requerimientos**

- Se confecciona una lista completa de **todos los segmentos de red** que componen la topología:
    - Redes LAN (equipos de usuarios, servidores, impresoras).
    - Enlaces de interconexión entre routers (enlaces punto a punto que solo necesitan 2 direcciones útiles).
    - _(Opcional)_ Un porcentaje o margen de crecimiento proyectado si la consigna lo estipula.

---
### **2. Ordenamiento decreciente por cantidad de hosts (Paso Crítico)**

- Se ordenan todos los segmentos de red **estrictamente de mayor a menor según la cantidad de hosts que necesita cada uno.**
- **¿Por qué este orden es indispensable?**  
    Las subredes grandes exigen alineaciones en bloques de potencia de 2 mayores (en límites numéricos específicos, como múltiplos de 128, 64 o 32 en el octeto correspondiente). Si se asignaran primero las redes pequeñas, se fragmentaría el espacio de direcciones y se bloquearían los límites de bloque requeridos por las redes grandes, provocando solapamiento de direcciones o desperdicio insalvable.

---
### **3. Cálculo de bits de host y determinación de la máscara para cada segmento**

Para cada segmento (empezando por el más grande):

1. **Calcular los bits de host ($b_h$):**  
    Se busca el menor valor entero $b_h$ que satisfaga la desigualdad: $2^{b_h} - 2 \ge \text{Hosts requeridos}$ _(Se descuentan 2 unidades para reservar la dirección de subred y la de broadcast)._
2. **Obtener la máscara de subred (longitud de prefijo CIDR):**  
    $\text{Prefijo} = 32 - b_h$
3. **Calcular el salto de bloque (_Step_):**  
    El tamaño del bloque asignado es de $2^{b_h}$ direcciones totales.

---
### **4. Asignación y subdivisión sucesiva (_Árbol de Subredes_)**

Partiendo del bloque de red original asignado a la organización:

1. **Asignación:** Se toma el bloque disponible actual y se le aplica la máscara calculada para el segmento en curso. Se toma la **primera subred válida** y se le asigna a dicho segmento.
2. **Definición de IPs:** Se establecen su dirección de subred, su primera IP útil, su última IP útil y su dirección de broadcast.
3. **División del remanente:** La siguiente subred contigua disponible (la mitad restante del bloque no utilizada) se convierte en el nuevo bloque base a utilizar en la siguiente iteración.
4. **Repetición:** Se toma el siguiente segmento en la lista ordenada (con menor cantidad de hosts) y se **subdivide nuevamente el bloque remanente** con una máscara más específica (mayor cantidad de bits de red).

---
### **5. Atención de enlaces punto a punto y registro de bloques libres**

- Al llegar al final de la lista para los enlaces entre routers, se aplican máscaras **`/30`** (prefijo `255.255.255.252`), las cuales dejan $b_h = 2$ bits de host (exactamente $2^2 - 2 = 2$ hosts útiles por enlace), evitando el desperdicio de direcciones.
- Todas las subredes o bloques que no hayan sido consumidos al finalizar el proceso se documentan como **bloques libres**, los cuales quedan disponibles de forma limpia y contigua para futuras ampliaciones de la organización.

---
## 16. Suponga que trabaja en una organización que tiene la red que se ve en el gráfico y debe armar el direccionamiento para la misma, minimizando el desperdicio de direcciones IP. Dicha organización posee la red `205.10.192.0/19`, que es la que usted deberá utilizar.

![[Pasted image 20261201185949.png]]

**Diagrama de red:**
- Dos routers conectados entre sí; el segundo se conecta a `Internet` a través de un tercer router (IP `190.200.10.1`).
- Del primer router salen tres redes: **Red A** (128 hosts), **Red B** (20 hosts) y **Red C** (1530 hosts).
- Del segundo router sale la **Red D** (7 hosts).

- **a. ¿Es posible asignar las subredes correspondientes a la topología utilizando subnetting sin VLSM? Indique la cantidad de hosts que se desperdicia en cada subred.**
- **b. Asigne direcciones a todas las redes de la topología. Tome siempre en cada paso la primera dirección de red posible.**
- **c. Para mantener el orden y el inventario de direcciones disponibles, haga un listado de todas las direcciones libres que le quedaron, agrupándolas utilizando CIDR.**
- **d. Asigne direcciones IP a todas las interfaces de la topología que sea posible.**
  
### **Relevamiento de la Topología**

A partir del esquema del ejercicio:

- **Redes LAN:**
    1. **Red C:** **1530 hosts**
    2. **Red A:** **128 hosts**
    3. **Red B:** **20 hosts**
    4. **Red D:** **7 hosts**
- **Enlaces WAN (Punto a Punto entre Routers):** 5. **Enlace R1 <-> R2:** **2 hosts** 6. **Enlace R2 <-> R3:** **2 hosts** _(el enlace hacia Internet en `190.200.10.1` ya posee su direccionamiento externo provisto por el ISP)_.
- **Bloque base asignado:** **`205.10.192.0/19`** (total de direcciones: $2^{32-19} = 2^{13} = 8192$ IPs, desde `205.10.192.0` hasta `205.10.223.255`).
    

---
### **a. ¿Es posible asignar las subredes utilizando subnetting sin VLSM (máscara fija / FLSM)? Desperdicio**

**Respuesta: Sí, es matemáticamente posible, pero genera un desperdicio masivo de direcciones.**

#### **Demostración:**

1. En subnetting de máscara fija, **todas las subredes deben dimensionarse para satisfacer la red más grande**, que es la **Red C (1530 hosts)**: $2^{b_h} - 2 \ge 1530 \implies b_h = 11 \text{ bits de host} \quad (2^{11} - 2 = 2046 \text{ hosts útiles})$
2. **Máscara fija requerida:**  
    $\text{Prefijo} = 32 - 11 = \mathbf{/21} \quad (\text{máscara } 255.255.248.0)$
3. **Cantidad de subredes generadas:**  
    Partiendo de `/19` y aplicando `/21`, se toman $21 - 19 = 2$ bits de subred: $2^2 = \mathbf{4\text{ subredes totales de 2046 hosts útiles}}$
4. **Análisis de factibilidad y desperdicio:**  
    Como la topología requiere **6 redes internas** (4 LANs + 2 enlaces WAN) y una máscara `/21` **solo genera 4 subredes en total**, **NO es posible cubrir toda la topología con subnetting fijo si se deben direccionar todos los segmentos**. Faltarían al menos 2 subredes.  
    _(Aun si solo se asignaran las 4 subredes posibles, el desperdicio por segmento sería exorbitante)_:
    - **Red C (1530 hosts):** Desperdicia $2046 - 1530 = \mathbf{516\text{ IPs útiles}}$
    - **Red A (128 hosts):** Desperdicia $2046 - 128 = \mathbf{1918\text{ IPs útiles}}$
    - **Red B (20 hosts):** Desperdicia $2046 - 20 = \mathbf{2026\text{ IPs útiles}}$
    - **Red D (7 hosts):** Desperdicia $2046 - 7 = \mathbf{2039\text{ IPs útiles}}$
    - **Enlaces WAN (2 hosts c/u):** Desperdiciarían $2046 - 2 = \mathbf{2044\text{ IPs útiles}}$ cada uno.

---
### **b. Asignación de direcciones mediante VLSM (tomando la primera dirección de red posible)**

Ordenamos los requerimientos **de mayor a menor**:

1. **Red C (1530 hosts):** Requiere $b_h = 11$ bits ($2^{11}-2 = 2046$). Máscara: **`/21`** (salto de 8 en el 3º octeto).
2. **Red A (128 hosts):** Requiere $b_h = 8$ bits ($2^8-2 = 254$). Máscara: **`/24`** (salto de 1 en el 3º octeto).
3. **Red B (20 hosts):** Requiere $b_h = 5$ bits ($2^5-2 = 30$). Máscara: **`/27`** (salto de 32 en el 4º octeto).
4. **Red D (7 hosts):** Requiere $b_h = 4$ bits ($2^4-2 = 14$). Máscara: **`/28`** (salto de 16 en el 4º octeto).
5. **Enlace R1–R2 (2 hosts):** Requiere $b_h = 2$ bits ($2^2-2 = 2$). Máscara: **`/30`** (salto de 4 en el 4º octeto).
6. **Enlace R2–R3 (2 hosts):** Requiere $b_h = 2$ bits ($2^2-2 = 2$). Máscara: **`/30`** (salto de 4 en el 4º octeto).

---
#### **Paso a paso de asignación:**

- **1. Asignación a Red C (1530 hosts - `/21`):**
    - Bloque base disponible: `205.10.192.0/19`.
    - Se divide en subredes `/21` (saltos de 8 en el 3º octeto: `192`, `200`, `208`, `216`).
    - **Asignada:** **`205.10.192.0/21`** (rango `205.10.192.0` – `205.10.199.255`).
    - _Siguiente bloque disponible:_ **`205.10.200.0/21`**.
      
- **2. Asignación a Red A (128 hosts - `/24`):**
    - Se toma el bloque `205.10.200.0/21` y se divide en `/24` (saltos de 1 en el 3º octeto).
    - **Asignada:** **`205.10.200.0/24`** (rango `205.10.200.0` – `205.10.200.255`).
    - _Siguiente bloque disponible:_ **`205.10.201.0/24`**.
      
- **3. Asignación a Red B (20 hosts - `/27`):**
    - Se toma el bloque `205.10.201.0/24` y se divide en `/27` (saltos de 32 en el 4º octeto).
    - **Asignada:** **`205.10.201.0/27`** (rango `205.10.201.0` – `205.10.201.31`).
    - _Siguiente bloque disponible:_ **`205.10.201.32/27`**.
      
- **4. Asignación a Red D (7 hosts - `/28`):**
    - Se toma el bloque `205.10.201.32/27` y se divide en `/28` (saltos de 16 en el 4º octeto).
    - **Asignada:** **`205.10.201.32/28`** (rango `205.10.201.32` – `205.10.201.47`).
    - _Siguiente bloque disponible:_ **`205.10.201.48/28`**.
      
- **5. Asignación a Enlace R1–R2 (2 hosts - `/30`):**
    - Se toma el bloque `205.10.201.48/28` y se divide en `/30` (saltos de 4 en el 4º octeto).
    - **Asignada:** **`205.10.201.48/30`** (rango `205.10.201.48` – `205.10.201.51`).
    - _Siguiente bloque disponible:_ **`205.10.201.52/30`**.
      
- **6. Asignación a Enlace R2–R3 (2 hosts - `/30`):**
    - Tomamos el siguiente bloque `/30` contiguo.
    - **Asignada:** **`205.10.201.52/30`** (rango `205.10.201.52` – `205.10.201.55`).
    - _Siguiente dirección libre:_ **`205.10.201.56`**.

---
### **Tabla Resumen de Asignación de Redes (VLSM)**

| Segmento          | Requerimiento | Dirección de Red    | Máscara CIDR | Máscara Decimal   | Rango Útil de IPs                 | Broadcast        |
| :---------------- | :-----------: | :------------------ | :----------: | :---------------- | :-------------------------------- | :--------------- |
| **Red C**         |  1530 hosts   | **`205.10.192.0`**  |   **/21**    | `255.255.248.0`   | `205.10.192.1` – `205.10.199.254` | `205.10.199.255` |
| **Red A**         |   128 hosts   | **`205.10.200.0`**  |   **/24**    | `255.255.255.0`   | `205.10.200.1` – `205.10.200.254` | `205.10.200.255` |
| **Red B**         |   20 hosts    | **`205.10.201.0`**  |   **/27**    | `255.255.255.224` | `205.10.201.1` – `205.10.201.30`  | `205.10.201.31`  |
| **Red D**         |    7 hosts    | **`205.10.201.32`** |   **/28**    | `255.255.255.240` | `205.10.201.33` – `205.10.201.46` | `205.10.201.47`  |
| **Pto-Pto R1–R2** |    2 hosts    | **`205.10.201.48`** |   **/30**    | `255.255.255.252` | `205.10.201.49` – `205.10.201.50` | `205.10.201.51`  |
| **Pto-Pto R2–R3** |    2 hosts    | **`205.10.201.52`** |   **/30**    | `255.255.255.252` | `205.10.201.53` – `205.10.201.54` | `205.10.201.55`  |

---
### **c. Listado de direcciones libres agrupadas utilizando CIDR**

Reconstruyendo los bloques que quedaron sin asignar dentro del espacio `205.10.192.0/19`:

1. **Remanente en el bloque `/28` (`205.10.201.48/28`):**
    - Se usaron `205.10.201.48/30` y `205.10.201.52/30`.
    - Quedan libres:
        - **`205.10.201.56/30`** (4 IPs)
        - **`205.10.201.60/30`** (4 IPs)  
            _(Agrupables en: **`205.10.201.56/29`**)_.
2. **Remanente en el bloque `/27` (`205.10.201.32/27`):**
    - Quedó libre la segunda mitad de 16 direcciones:
        - **`205.10.201.48` fue usada en parte; sumando el `/29` anterior, la superred remanente limpia es `205.10.201.56/29`**.
3. **Remanente en el bloque `/26` (`205.10.201.0/26`):**
    - Se usó `205.10.201.0/27` y parte de `205.10.201.32/27`. Queda libre el bloque superior:
        - **`205.10.201.64/26`** (64 IPs: de `.64` a `.127`).
4. **Remanente en el bloque `/25` (`205.10.201.0/25`):**
    - Queda libre la mitad superior de 128 direcciones del bloque `205.10.201.0/24`:
        - **`205.10.201.128/25`** (128 IPs: de `.128` a `.255`).
5. **Remanente en el bloque `/21` (`205.10.200.0/21`):**
    - Se usaron los octetos 200 y 201. Quedan libres los octetos 202, 203, 204, 205, 206 y 207:
        - **`205.10.202.0/23`** (octetos 202 y 203 $\rightarrow$ 512 IPs).
        - **`205.10.204.0/22`** (octetos 204, 205, 206 y 207 $\rightarrow$ 1024 IPs).
6. **Remanente en el bloque general `/19` (`205.10.192.0/19`):**
    - Se usaron `192` a `199` (Red C) y `200` a `207` (Redes A, B, D y WANs).
    - Queda completamente libre la mitad superior del `/19`:
        - **`205.10.208.0/20`** (octetos 208 al 223 $\rightarrow$ 4096 IPs).

---
### **d. Asignación de direcciones IP a las interfaces de la topología**

Siguiendo el criterio habitual de asignar la **primera IP útil al gateway (interfaz del router)** y las siguientes a los hosts:

- **Router 1 (izquierdo):**
    - Interfaz LAN Red A: **`205.10.200.1/24`**
    - Interfaz LAN Red B: **`205.10.201.1/27`**
    - Interfaz LAN Red C: **`205.10.192.1/21`**
    - Interfaz WAN (hacia Router 2): **`205.10.201.49/30`**
      
- **Router 2 (central):**
    - Interfaz WAN (hacia Router 1): **`205.10.201.50/30`**
    - Interfaz LAN Red D: **`205.10.201.33/28`**
    - Interfaz WAN (hacia Router 3): **`205.10.201.53/30`**
      
- **Router 3 (borde/derecho):**
    - Interfaz WAN (hacia Router 2): **`205.10.201.54/30`**
    - Interfaz WAN (hacia Internet): IP asignada en el enlace del ISP (en la misma subred que `190.200.10.1`).

---
## 17. Utilizando la siguiente topología y el bloque asignado, arme el plan de direccionamiento IPv4 teniendo en cuenta las siguientes restricciones:

![[Pasted image 20261201190006.png]]

**Diagrama de red:**
- **Red A:** host `n10` conectado a un switch `n6`, que se conecta al router `n1`.
- **Red X:** switch `n9` conectado a los hosts `n11` y `n12`, que se conecta al router `n2`.
- **Red Y:** host `n13` conectado al switch `n7`, que se conecta al router `n4`.
- **Red B:** switch `n8` conectado a los hosts `n14`, `n15` y `n16`, que se conecta al router `n4`.
- Los routers `n1`, `n2`, `n3` y `n4` están interconectados entre sí (`n1`-`n2`, `n1`-`n3`, `n1`-`n4`, `n2`-`n4`, `n3`-`n4`).

- **a. Utilizar el bloque IPv4 `200.100.8.0/22`.**
- **b. La red A tiene 125 hosts y se espera un crecimiento máximo de 20 hosts.** -> 145
- **c. La red X tiene 63 hosts.**
- **d. La red B cuenta con 60 hosts.**
- **e. La red Y tiene 46 hosts y se espera un crecimiento máximo de 18 hosts.** -> 64
- **f. En cada red, se debe desperdiciar la menor cantidad de direcciones IP posibles. En este sentido, las redes utilizadas para conectar los routers deberán utilizar segmentos de red /30 de modo de desperdiciar la menor cantidad posible de direcciones IP.**

### Red A: 200.10.8.0/24

### Red Y: 200.10.9.0/25
### Red X: 200.10.9.128/25

### Red B: 200.10.10.0/26

### Red n1 <-> n2: 200.10.10.64/30
### Red n1 <-> n4: 200.10.10.68/30
### Red n1 <-> n3: 200.10.10.72/30
### Red n2 <-> n4: 200.10.10.76/30
### Red n3 <-> n4: 200.10.10.80/30


---
## 18. Asigne direcciones IP en los equipos de la topología según el plan anterior.

---
## ICMP y Configuraciones IP

## 19. Describa qué es y para qué sirve el protocolo ICMP.
- **a. Analice cómo funciona el comando `ping`.**
  - i. Indique el tipo y código ICMP que usa el ping.
  - ii. Indique el tipo y código ICMP que usa la respuesta de un ping.
- **b. Analice cómo funcionan comandos como `traceroute`/`tracert` de Linux/Windows y cómo manipulan el campo TTL de los paquetes IP.**
- **c. Indique la cantidad de saltos realizados desde su computadora hasta el sitio `www.nasa.gov`. Analice:**
  - i. Cómo hacer para que no muestre el nombre del dominio asociado a la IP de cada salto.
  - ii. La razón de la aparición de `*` en parte o toda la respuesta de un salto.
- **d. Verifique el recorrido hacia los servidores de nombre del dominio `unlp.edu.ar`. En base al recorrido realizado, ¿podría confirmar cuál de ellos toma un camino distinto?**

### **1. ¿Qué es y para qué sirve el protocolo ICMP?**

**ICMP (*Internet Control Message Protocol* / Protocolo de Mensajes de Control de Internet)** es un protocolo fundamental que forma parte integral de la **Capa de Red** (protocolo IP número 1).

* **Propósito:**  
  A diferencia de TCP o UDP, **no está diseñado para transportar datos de usuario**. Su finalidad es proveer mecanismos de **comunicación y diagnóstico de errores operacionales y condiciones anómalas** entre routers y hosts en la red IP.
* **Encapsulamiento:**  
  Los mensajes ICMP viajan encapsulados directamente dentro de datagramas IP estándar.
* **Mensajes característicos:**  
  * *Echo Request / Echo Reply* (utilizados por `ping` para pruebas de conectividad y latencia).
  * *Destination Unreachable* (red, host, protocolo o puerto inalcanzable).
  * *Time Exceeded* (tiempo de vida TTL expirado en tránsito).
  * *Redirect* (notificación enviada por un router a un host informándole un mejor próximo salto local).

---
### **2. a. Funcionamiento del comando `ping`**

El comando **`ping`** es la herramienta estándar para verificar **conectividad bidireccional a nivel de capa de red** entre dos hosts y medir el tiempo de ida y vuelta (**RTT**: *Round Trip Time*).

* **Mecanismo:**  
  El host emisor genera un paquete IP con un mensaje ICMP de solicitud de eco (*Echo Request*) dirigido a la IP destino. Al recibirlo, el receptor responde de inmediato devolviendo un mensaje ICMP de respuesta de eco (*Echo Reply*). El emisor calcula la diferencia de tiempo entre el envío y la recepción para determinar el RTT, porcentaje de paquetes perdidos y variaciones.

#### **i. Tipo y código ICMP del `ping` (Solicitud / Echo Request):**
* **Tipo:** **`8`**
* **Código:** **`0`**

#### **ii. Tipo y código ICMP de la respuesta (Echo Reply):**
* **Tipo:** **`0`**
* **Código:** **`0`**

*(En IPv6 se utilizan respectivamente Tipo 128 Código 0 para Request y Tipo 129 Código 0 para Reply)*.

---
### **3. b. Funcionamiento de `traceroute` (Linux) y `tracert` (Windows) y manipulación del TTL**

Ambas herramientas permiten descubrir la **secuencia de routers intermediarios (saltos / *hops*)** que atraviesa un paquete desde el origen hasta el destino, valiéndose del campo **TTL (*Time-To-Live*)** de la cabecera IP y de las respuestas ICMP de los routers.

#### **Principio de funcionamiento y manipulación del TTL:**
1. **Salto 1 (`TTL = 1`):**  
   El host emisor envía un grupo de sondas (generalmente 3 paquetes para promediar latencias) con el campo **`TTL = 1`**. El primer router en el camino decrementa el TTL a 0; al llegar a cero, descarta el paquete y devuelve al emisor un mensaje **ICMP *Time Exceeded* (Tipo 11, Código 0)**. La dirección IP origen de ese mensaje ICMP revela la identidad del primer salto.
2. **Incremento sucesivo (`TTL = 2, 3, ...`):**  
   El emisor repite el proceso enviando sondas con **`TTL = 2`**, permitiendo que superen el primer router y mueran en el segundo; luego con **`TTL = 3`**, y así sucesivamente hasta alcanzar el destino final.
3. **Diferencias de implementación entre sistemas operativos:**
   * **Linux (`traceroute`):** Por defecto despacha datagramas **UDP dirigidos a un rango de puertos altos e inhabituales** (por ejemplo, puertos 33434 en adelante). Cuando el paquete finalmente alcanza el host de destino con TTL suficiente, el destino no descarta por TTL sino que, al no tener ningún servicio escuchando en ese puerto UDP, devuelve un mensaje **ICMP *Destination Unreachable (Port Unreachable - Tipo 3, Código 3)***, lo que le indica a `traceroute` que la traza ha finalizado. *(Nota: con la opción `-I` puede forzarse a usar paquetes ICMP Echo)*.
   * **Windows (`tracert`):** Despacha directamente paquetes **ICMP *Echo Request* (Tipo 8)** con TTL creciente. Cuando el paquete llega al destino, este responde con un **ICMP *Echo Reply* (Tipo 0)**, concluyendo la traza.

---
### **4. c. Traza hacia `www.nasa.gov` y análisis de opciones**

*(Al ejecutar `traceroute www.nasa.gov`, la cantidad típica de saltos desde Argentina suele oscilar entre **12 y 18 saltos**, atravesando la red del ISP local, enlaces submarinos internacionales y la red CDN proveedora como Akamai o Cloudflare)*.

#### **i. ¿Cómo hacer para que no muestre el nombre del dominio asociado a la IP de cada salto?**
Por defecto, la herramienta realiza una resolución DNS inversa (*Reverse DNS lookup*) para cada IP descubierta en cada salto, lo cual añade demoras considerables a la traza.
* **En Linux:** Se utiliza el parámetro **`-n`** (modo numérico):
  ```bash
  traceroute -n www.nasa.gov
  ```
* **En Windows:** Se utiliza el parámetro **`-d`**:
  ```cmd
  tracert -d www.nasa.gov
  ```

#### **ii. La razón de la aparición de asteriscos (`*`) en la respuesta:**
La presencia de asteriscos (`* * *`) indica un **tiempo de espera agotado (*timeout*)** para esa sonda en particular. Esto sucede por diversas razones técnicas:
1. **Filtrado por Firewall / ACLs:** El router intermedio o el firewall perimetral tiene reglas que bloquean el tráfico UDP/ICMP entrante o prohíben la emisión de mensajes ICMP de respuesta hacia redes externas por motivos de seguridad.
2. **Limitación de tasa (*ICMP Rate Limiting*):** Para proteger la CPU del router contra ataques de denegación de servicio (DoS), muchos routers limitan la cantidad de paquetes ICMP de error que pueden generar por segundo; las solicitudes que exceden esa tasa son descartadas silenciosamente.
3. **Pérdida real de paquetes o congestión:** Congestión momentánea en el enlace que provocó el descarte del paquete de ida o de la respuesta ICMP de vuelta.
4. **Rutas asimétricas:** El paquete de ida viajó por una ruta pero la respuesta ICMP tomó un camino de retorno distinto que sufrió filtrado o pérdida.

---
### **5. d. Recorrido hacia los servidores de nombre de `unlp.edu.ar`**

Al consultar los servidores NS delegados para el dominio `unlp.edu.ar` mediante DNS (por ejemplo, con `dig NS unlp.edu.ar`):
* **Servidor primario local:** suele estar alojado dentro de la infraestructura física del CePI / LINTI de la UNLP (por ejemplo, `ns.unlp.edu.ar` / `secundario.unlp.edu.ar`, en bloques de la red académica local `163.10.x.x`).
* **Servidores secundarios externos / offsite:** para garantizar alta disponibilidad ante contingencias locales, la UNLP cuenta con servidores DNS secundarios delegados fuera del campus (por ejemplo, alojados en **RETINA / RIBA** en Buenos Aires o en redes asociadas).

#### **Conclusión de la traza:**
Al realizar un `traceroute` comparativo:
* Las trazas hacia los servidores locales de la UNLP ingresan directamente por el enlace del ISP hacia el Autonomous System (AS) de la UNLP (pasan por pocos saltos locales).
* El servidor secundario externo (por ejemplo, `ns1.retina.ar` u homólogos) toma un **camino completamente distinto**, derivando a través de los puntos de intercambio de tráfico de CABASE o enlaces inter-proveedores de RETINA en CABA, sin ingresar jamás a la red física de La Plata.

---
## 20. ¿Para que se usa el bloque `127.0.0.0/8`? ¿Qué PC responde a los siguientes comandos?
- **a. `ping 127.0.0.1`**
- **b. `ping 127.0.54.43`**

### **1. ¿Para qué se usa el bloque `127.0.0.0/8`?**

El bloque completo **`127.0.0.0/8`** (que abarca desde `127.0.0.0` hasta `127.255.255.255`) está reservado según el estándar de Internet (RFC 1122, RFC 5735 y RFC 6890) como el **espacio de direcciones de bucle local (_Loopback_)**.

Sus principales usos y propósitos son:

- **Comunicación entre procesos locales (IPC mediante red):**  
    Permite que aplicaciones cliente y servidor que residen en la misma máquina física o virtual se comuniquen entre sí utilizando la pila de protocolos TCP/IP (por ejemplo, un servidor web comunicándose con su base de datos local o un cliente consultando a un DNS local en `127.0.0.1#53`).
- **Prueba y diagnóstico de la pila TCP/IP:**  
    Permite verificar que el software de la pila de red, los sockets y los controladores del sistema operativo estén correctamente instalados y operando, sin depender del estado ni del funcionamiento de ninguna tarjeta de red física (_NIC_) ni de cables conectados.
- **Aislamiento del tráfico de red físico:**  
    Todo datagrama IP enviado a cualquier dirección dentro del prefijo `127.0.0.0/8` es interceptado directamente por el kernel del sistema operativo y enrutado internamente hacia la interfaz virtual de loopback (`lo`). **Ningún paquete dirigido a este bloque sale jamás hacia los enlaces físicos**, ni ningún router en Internet o en una red local los encaminará hacia afuera.

_(En IPv6, la función equivalente de loopback se redujo a una única dirección: `::1/128`)_.

---
### **2. ¿Qué PC responde a los comandos?**

#### **a. `ping 127.0.0.1`**

- **Responde:** **La propia máquina local** (el mismo host desde donde se ejecuta el comando).
- **Justificación:**  
    `127.0.0.1` es la dirección de loopback asignada por defecto a la interfaz lógica `lo` (_localhost_) en prácticamente todos los sistemas operativos. El paquete ICMP _Echo Request_ baja por la pila de red hasta la interfaz virtual interna, que genera inmediatamente un _Echo Reply_ de regreso al proceso local sin tocar el hardware de red.

---
#### **b. `ping 127.0.54.43`**

- **Responde:** **La misma máquina local** (el propio host que emite el ping).
- **Justificación:**  
    La reserva de loopback según las RFCs **no aplica únicamente a la IP `127.0.0.1`**, sino a **la totalidad de la red Clase A `127.0.0.0/8`** (es decir, a más de 16 millones de direcciones IP).  
    En los sistemas operativos modernos (como GNU/Linux), cualquier dirección IP cuyo primer octeto sea `127` es reconocida como perteneciente a la red de loopback local. Por lo tanto, el kernel procesa el datagrama como destinado a sí mismo y genera la respuesta localmente.

---
## 21. Investigue para qué sirven los comandos `ifconfig` y `route`. ¿Qué comandos podría utilizar en su reemplazo? Inicie una topología con CORE, cree una máquina y utilice en ella los comandos anteriores para practicar sus diferentes opciones, mínimamente:
- Configurar y quitar una dirección IP en una interfaz.
- Ver la tabla de ruteo de la máquina.
