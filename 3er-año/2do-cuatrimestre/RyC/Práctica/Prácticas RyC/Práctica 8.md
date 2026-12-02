# Práctica 8
# Capa de Red: Fragmentación - Ruteo

## Recomendación
Al final de la práctica se encuentra un ejercicio para ser realizado en la herramienta CORE. Si bien el ejercicio no agrega conceptos nuevos a los vistos previamente, recomendamos su resolución para que puedan configurar, probar y analizar todo lo aprendido en una simulación de una red.

---
## Fragmentación

## 1. Se tiene la siguiente red con los MTUs indicados en la misma. Si desde pc1 se envía un paquete IP a pc2 con un tamaño total de 1500 bytes (cabecera IP más payload) con el campo `Identification = 20543`, responder:

![[Pasted image 20261202114649.png]]

**Diagrama de red:**
- `pc1` (`10.0.0.20/24`, MTU = 1500B) se conecta a `R1` (`eth0: 10.0.0.1/24`).
- `R1` (`eth1: 10.0.1.2/24`) se conecta a `R2` (`eth0: 10.0.1.1/24`) mediante un enlace con **MTU = 600B**.
- `R2` (`eth1: 10.0.2.1/24`) se conecta a `pc2` (`10.0.2.20/24`, MTU = 1500B).

- Indicar IPs origen y destino y campos correspondientes a la fragmentación cuando el paquete sale de pc1.
- ¿Qué sucede cuando el paquete debe ser reenviado por el router R1?
- Indicar cómo quedarían los paquetes fragmentados para ser enviados por el enlace entre R1 y R2.
- ¿Dónde se unen nuevamente los fragmentos? ¿Qué sucede si un fragmento no llega?
- Si un fragmento tiene que ser reenviado por un enlace con un MTU menor al tamaño del fragmento, ¿qué hará el router con ese fragmento?

### **Topología y Parámetros del Enlace**

- **`pc1` (emisor):** IP `10.0.0.20/24`.
- **`pc2` (receptor):** IP `10.0.2.20/24`.
- **Enlace `pc1` $\leftrightarrow$ `R1`:** MTU = **1500 bytes**.
- **Enlace `R1` $\leftrightarrow$ `R2`:** MTU = **600 bytes**.
- **Enlace `R2` $\leftrightarrow$ `pc2`:** MTU = **1500 bytes**.
- **Cabecera IP estándar:** **20 bytes** (sin opciones).
- **Carga útil (_payload_) enviada por `pc1`:** $1500 - 20 = \mathbf{1480\text{ bytes}}$.

---
### **a. Paquete original al salir de `pc1`**

Dado que el MTU del enlace local entre `pc1` y `R1` es de 1500 bytes, el datagrama cabe íntegramente sin necesidad de fragmentarse en el origen:

- **IP Origen:** **`10.0.0.20`**
- **IP Destino:** **`10.0.2.20`**
- **Total Length:** **1500 bytes**
- **Identification:** **`20543`**
- **DF (_Don't Fragment_):** **`0`** (permite que la red lo fragmente si es necesario)
- **MF (_More Fragments_):** **`0`** (es el paquete completo, no hay fragmentos posteriores)
- **Fragment Offset:** **`0`** (los datos inician en la posición 0)

---
### **b. ¿Qué sucede cuando el paquete debe ser reenviado por el router `R1`?**

1. `R1` recibe el datagrama de 1500 bytes por su interfaz `eth0` y consulta su tabla de ruteo para determinar que el próximo salto hacia `10.0.2.20` es a través de su interfaz de salida `eth1`.
2. Al verificar los parámetros de `eth1`, detecta que el **MTU del enlace hacia `R2` es de 600 bytes**, el cual es inferior al tamaño del paquete entrante (1500 bytes).
3. `R1` inspecciona el bit **DF**: como `DF = 0`, el router procede a **dividir el datagrama en múltiples fragmentos más pequeños** que respeten el límite de 600 bytes antes de transmitirlos por dicho enlace. _(Si `DF` hubiese estado en 1, `R1` descartaría el paquete y enviaría a `pc1` un mensaje ICMP _Destination Unreachable - Fragmentation Needed and DF set_)_.

---
### **c. Paquetes fragmentados para el enlace entre `R1` y `R2`**

#### **Reglas de fragmentación:**

1. **Límite de datos por fragmento:** Con un MTU de 600 bytes y reservando 20 bytes para la cabecera IP de cada fragmento, el espacio máximo disponible para datos sería $600 - 20 = 580\text{ bytes}$.
2. **Restricción de múltiplo de 8 bytes:** El estándar IP exige que la porción de datos de todo fragmento intermedio sea **estrictamente múltiplo de 8 bytes**, ya que el campo _Fragment Offset_ mide la posición en bloques de 8 bytes.
    - $580 / 8 = 72,5$
    - Redondeando hacia abajo al múltiplo más cercano: $72 \times 8 = \mathbf{576\text{ bytes de datos como máximo por fragmento}}$.

Para fragmentar los **1480 bytes de carga útil**:

- **Fragmento 1:** transporta **576 bytes** (bytes 0 a 575). Restan $1480 - 576 = 904$ bytes.
- **Fragmento 2:** transporta **576 bytes** (bytes 576 a 1151). Restan $904 - 576 = 328$ bytes.
- **Fragmento 3:** transporta los **328 bytes restantes** (bytes 1152 a 1479). Como $328 + 20 = 348 \le 600$, entra completo en el tercer fragmento.

---
#### **Estructura detallada de los 3 fragmentos:**

| Campo en Cabecera IP |               Fragmento 1               |               Fragmento 2               |               Fragmento 3               |
| :------------------- | :-------------------------------------: | :-------------------------------------: | :-------------------------------------: |
| **IP Origen**        |               `10.0.0.20`               |               `10.0.0.20`               |               `10.0.0.20`               |
| **IP Destino**       |               `10.0.2.20`               |               `10.0.2.20`               |               `10.0.2.20`               |
| **Identification**   |                 `20543`                 |                 `20543`                 |                 `20543`                 |
| **Total Length**     | **596 bytes** (20 cabecera + 576 datos) | **596 bytes** (20 cabecera + 576 datos) | **348 bytes** (20 cabecera + 328 datos) |
| **Flag DF**          |                   `0`                   |                   `0`                   |                   `0`                   |
| **Flag MF**          |      **`1`** (hay más fragmentos)       |      **`1`** (hay más fragmentos)       |       **`0`** (último fragmento)        |
| **Fragment Offset**  |            **`0`** ($0 / 8$)            |          **`72`** ($576 / 8$)           |         **`144`** ($1152 / 8$)          |

---
### **d. ¿Dónde se unen nuevamente los fragmentos? ¿Qué sucede si un fragmento no llega?**

- **¿Dónde se unen?**  
    Los fragmentos **se reensamblan únicamente en el host de destino final (`pc2`)**.  
    Los routers intermediarios (como `R2`) no unen los fragmentos; se limitan a enrutarlos y conmutarlos de forma independiente. Esto se debe a dos motivos fundamentales de diseño:
    1. Los routers deben ser dispositivos rápidos y no mantener buffers ni estados de reensamblado que consuman memoria y CPU.
    2. En una red de datagramas, distintos fragmentos de un mismo paquete podrían tomar rutas topológicas diferentes y nunca coincidir en el mismo router intermedio.
- **¿Qué sucede si un fragmento no llega?**
    - El host receptor (`pc2`) inicia un temporizador de reensamblado en cuanto recibe el primer fragmento de un datagrama.
    - Si el temporizador expira antes de que se reciban todos los fragmentos correspondientes a ese `Identification`, **el datagrama completo es descartado** y la memoria asignada se libera.
    - Opcionalmente, `pc2` genera un mensaje **ICMP _Time Exceeded_ (Tipo 11, Código 1 - Fragment Reassembly Time Exceeded)** notificando al host emisor original (`pc1`). IP no retransmite fragmentos individuales; la capa de transporte (si utiliza un protocolo confiable como TCP) deberá retransmitir el segmento completo.

---
### **e. Si un fragmento tiene que ser reenviado por un enlace con un MTU menor al tamaño del fragmento, ¿qué hará el router con ese fragmento?**

El router **volverá a fragmentar ese fragmento** en fragmentos aún más pequeños (proceso conocido como **fragmentación recursiva o sucesiva**):

- Cada nuevo subfragmento mantendrá el mismo valor en el campo **`Identification`**.
- Se recalcula el **`Total Length`** para que quepa dentro del nuevo MTU respetando los múltiplos de 8 bytes de payload.
- Se recalcula el campo **`Fragment Offset`** sumándole el desplazamiento relativo que ocupan los datos dentro del datagrama original.
- El bit **`MF`** se preservará en `1` para todos los nuevos fragmentos, excepto para el último subfragmento derivado de un fragmento que originalmente tenía `MF = 0`.

---
## Ruteo

## 2. ¿Qué es el ruteo? ¿Por qué es necesario?

### **1. ¿Qué es el ruteo (_Routing_)?**

El **ruteo** (o enrutamiento) es el **proceso del plano de control mediante el cual se determinan las rutas que seguirán los paquetes desde el origen hasta el destino y se construye la tabla de ruteo (_Routing Information Base_ / RIB)**. A través de esta tabla, cada dispositivo define cuál es la **interfaz de salida** y el **próximo salto (_next-hop_)** adecuado para cada red de destino.

En la cátedra se enfatiza la distinción conceptual entre **Ruteo** y **Forwarding (Despacho)**:

- **Ruteo (_Plano de Control_):** Es la lógica de toma de decisiones y aprendizaje de caminos (ya sea de manera manual/estática o automática mediante protocolos de ruteo como OSPF, RIP o BGP). Es ejecutado tanto por routers como por hosts (los hosts construyen tablas sencillas para saber si entregar localmente o a su _default gateway_).
- **Forwarding / Despacho (_Plano de Datos_):** Es la acción de transferir físicamente un paquete desde una interfaz de entrada hacia la interfaz de salida correspondiente dentro del router, consultando la tabla construida por el ruteo. Es una función exclusiva de los routers.

---
### **2. ¿Por qué es necesario el ruteo?**

El ruteo es indispensable en redes de conmutación de paquetes por varias razones estructurales:
1. **Interconexión de redes no directamente conectadas (_Multi-hop_):**  
    En una inter-red (como Internet o una WAN corporativa), los hosts no disponen de enlaces físicos directos hacia todos los demás hosts del mundo. El ruteo permite que un paquete atraviese múltiples nodos intermedios (routers) hasta alcanzar su destino final.
2. **Decisiones de reenvío salto a salto (_Hop-by-Hop_):**  
    Bajo el modelo IP, los paquetes se despachan de forma independiente (red de datagramas). Ningún nodo necesita conocer todo el camino físico completo de antemano; gracias al ruteo, a cada router le basta con saber **a qué vecino (_next-hop_) entregarle el paquete** para que este avance correctamente hacia el destino.
3. **Escalabilidad y delimitación de tráfico:**  
    Sin ruteo a nivel de capa de red, los equipos deberían comunicarse mediante inundación (_flooding_) o difusión (_broadcast_) a nivel de enlace (Capa 2), lo que saturaría de inmediato cualquier enlace y colapsaría la red global. Las tablas de ruteo permiten direccionar el tráfico únicamente por las ramas necesarias.
4. **Selección del camino óptimo y tolerancia a fallos:**  
    En topologías malladas donde existen múltiples caminos alternativos entre dos puntos, los algoritmos de ruteo seleccionan el mejor trayecto (según métricas como cantidad de saltos, retardo o ancho de banda) y permiten **reencaminar el tráfico dinámicamente** si un enlace o router se cae, garantizando la continuidad del servicio.

---
## 3. En las redes IP el ruteo puede configurarse en forma estática o en forma dinámica. Indique ventajas y desventajas de cada método.

En las redes IP, la construcción y el mantenimiento de la tabla de ruteo (RIB / _Routing Information Base_) puede realizarse de manera manual (**ruteo estático**) o de manera automatizada mediante protocolos de enrutamiento (**ruteo dinámico**).

---
### **1. Ruteo Estático**

Las rutas hacia cada red de destino son cargadas manualmente por el administrador en la tabla de ruteo de cada host o router.

- **Ventajas:**
    - **Sin sobrecarga de procesamiento ni memoria:** Los routers no deben ejecutar algoritmos complejos (como Dijkstra o Bellman-Ford) ni mantener bases de datos de topología.
    - **Sin consumo de ancho de banda:** No se transmiten mensajes periódicos de actualización ni paquetes de control entre routers a través de los enlaces.
    - **Mayor control y predictibilidad:** El administrador decide de forma exacta y determinística por qué enlace viaja cada flujo de tráfico.
    - **Seguridad:** Al no haber intercambio de mensajes de ruteo, no existe riesgo de inyección maliciosa de rutas falsas ni problemas de incompatibilidad entre versiones de protocolos de distintos fabricantes.
    - **Simplicidad en redes pequeñas:** Es directo y fácil de implementar en topologías lineales simples o en enlaces terminales (_stub networks_).
      
- **Desventajas:**
    - **No escalable:** A medida que la red crece en cantidad de routers y subredes, la cantidad de rutas a ingresar y mantener se vuelve inmanejable.
    - **No tolerante a fallos (sin adaptación automática):** Si un enlace o router intermedio se cae, las rutas estáticas asociadas continúan activas o provocan que el tráfico se descarte en un agujero negro (_blackhole_), requiriendo la intervención manual del administrador para reconfigurar el camino alternativo.
    - **Propenso a errores humanos:** Una configuración incorrecta de un próximo salto o máscara puede provocar bucles de ruteo (_routing loops_) o pérdida total de conectividad.
    - **Alto costo de mantenimiento:** Cualquier cambio en la topología (agregar, modificar o retirar una subred) exige reconfigurar manualmente todos los routers afectados.

---
### **2. Ruteo Dinámico**

Los routers ejecutan protocolos de enrutamiento (por ejemplo, RIP, OSPF, EIGRP o BGP) mediante los cuales descubren vecinos, intercambian información del estado de la red y calculan de forma autónoma los mejores caminos hacia cada destino.

- **Ventajas:**
    - **Alta adaptabilidad y tolerancia a fallos:** Ante la caída de un enlace o nodo, los routers detectan el cambio, recalculan la topología y convergen automáticamente hacia caminos alternativos sin intervención humana.
    - **Altamente escalable:** Permite expandir la red incorporando nuevas subredes y routers; la información se propaga automáticamente hacia el resto de la red.
    - **Selección del camino óptimo:** Selecciona las mejores rutas basándose en métricas objetivas (ancho de banda, retardo, costo o cantidad de saltos) según el algoritmo implementado.
    - **Facilidad de administración en redes medianas y grandes:** El administrador solo configura los parámetros iniciales del protocolo y las redes a publicar en cada equipo.
      
- **Desventajas:**
    - **Consumo de recursos de hardware:** Requiere mayor capacidad de CPU y memoria en los routers para procesar los algoritmos de encaminamiento y almacenar el estado de los enlaces.
    - **Uso de ancho de banda en los enlaces:** El intercambio continuo de paquetes de control (mensajes _Hello_, actualizaciones periódicas o anuncios de estado de enlace LSA) consume parte de la capacidad del enlace.
    - **Mayor complejidad de diagnóstico (_Debugging_):** Identificar problemas de convergencia, bucles transitorios o asimetrías de rutas resulta más complejo que en un entorno estático.
    - **Riesgos de seguridad:** Si los protocolos no se configuran con autenticación (MD5, SHA), un atacante podría inyectar rutas falsas para desviar, interceptar o denegar el tráfico.

---
### **Cuadro Comparativo Resumen**

|Criterio|Ruteo Estático|Ruteo Dinámico|
|:--|:--|:--|
|**Configuración**|Manual ruta por ruta.|Inicial del protocolo; el aprendizaje de rutas es automático.|
|**Adaptación ante fallas**|Nula (requiere intervención manual).|Automática y dinámica (convergencia).|
|**Uso de CPU / Memoria**|Prácticamente nulo.|Moderado a alto según el protocolo y tamaño de la red.|
|**Tráfico de control en enlaces**|Inexistente.|Periódico / por eventos (consume ancho de banda).|
|**Escalabilidad**|Muy baja (adecuado para redes pequeñas/stub).|Muy alta (adecuado para redes medianas, grandes e Internet).|
|**Determinismo / Control**|Total.|Depende de las métricas y reglas del protocolo.|

---
## 4. Una máquina conectada a una red pero no a Internet, ¿tiene tabla de ruteo?

**Sí, absolutamente toda máquina (host o PC) que implemente la pila de protocolos TCP/IP y esté conectada a una red posee una tabla de ruteo local, independientemente de si tiene o no acceso a Internet.**

---
### **Justificación y Funcionamiento:**

1. **El ruteo es una función de la Capa de Red presente en todos los nodos:**  
    La toma de decisiones de despacho a nivel IP es ejecutada tanto por **routers** como por **hosts**. La diferencia radica en que los routers tienen la función de reenvío habilitada (_`ip_forward = 1`_) para reenviar paquetes ajenos entre distintas interfaces, mientras que un host solo despacha los paquetes generados por sus propias aplicaciones locales (_`ip_forward = 0`_).
    
2. **¿Para qué necesita la tabla de ruteo si no tiene Internet?**  
    Cada vez que una aplicación local desea emitir un datagrama IP, el módulo IP del sistema operativo **debe consultar obligatoriamente su tabla de ruteo local** para determinar qué hacer con el paquete:
    - **Discriminar entre tráfico local y remoto:** Mediante su tabla de ruteo (y las máscaras asociadas), el host determina si la dirección IP de destino pertenece a su **misma subred local**. Si es local, realiza una entrega directa resolviendo la dirección MAC vecina vía ARP y enviándolo por su interfaz física.
    - **Comunicación con otras subredes internas (Intranet):** Si la organización cuenta con múltiples subredes internas interconectadas por routers propios (sin salida a Internet), el host necesita entradas en su tabla que indiquen la IP del router local (_gateway_) para alcanzar esos otros segmentos internos.
    - **Tráfico de bucle local (_Loopback_):** La tabla de ruteo siempre contiene las entradas correspondientes a la interfaz de loopback (`127.0.0.0/8` o `lo`) para gestionar la comunicación interna entre procesos del propio equipo.
      
3. **¿Cómo se ve la tabla en una máquina sin Internet?**  
    En un host sin salida a Internet, la tabla de ruteo típicamente contiene:
    - Una entrada para su **red local directamente conectada** (donde el _gateway_ figura como `0.0.0.0` o `*`, indicando entrega directa a través de su interfaz de red física como `eth0`).
    - Entradas para **rutas estáticas internas** si necesita comunicarse con otras subredes privadas.
    - Rutas de **loopback** y **broadcast local**.
    - **Ausencia de Default Gateway (o gateway no funcional):** La única diferencia respecto a una máquina con Internet es que **no dispondrá de una ruta por defecto (`0.0.0.0/0`)** hacia un router con salida global, o si la tiene configurada, apuntará a un gateway que no tiene salida hacia el exterior.

---
## 5. Observando el siguiente gráfico y la tabla de ruteo del router D, responder:

![[Pasted image 20261202121346.png]]

**Diagrama de red:**
- `ISP-1` (`eth0: .2`) e `ISP-2` (`eth0: .2`) se conectan a `Internet`.
- `Rtr-A` (`eth1`) se conecta a `ISP-1` mediante la red `120.0.0.0/30`.
- `Rtr-C` (`eth0: .18`) se conecta a `ISP-2` mediante la red `130.0.10.0/30`.
- `Rtr-A` conecta la **Red A** (`205.10.0.128/25`) por `eth0` a través de `Hub-1`.
- `Rtr-A` (`eth4`) y `Rtr-C` (`eth3: .1`) comparten la red `10.0.0.16/30`.
- `Rtr-A` (`eth2: .17`) y `Rtr-D` (`eth5: .9`) comparten la red `10.0.0.0/30`.
- `Rtr-A` (`eth3: .13`) y `Rtr-B` (`eth3: .14`) comparten la red `10.0.0.12/30`.
- `Rtr-C` (`eth2`) conecta la **Red C** (`163.10.5.64/27`) a través de `Swt-4`.
- `Rtr-C` (`eth1: .10`) y `Rtr-D` (`eth3: .6`) comparten la red `10.0.0.8/30`.
- `Rtr-B` (`eth1: .5`) y `Rtr-D` (`eth1: .2`) comparten la red `10.0.0.4/30`.
- `Rtr-B` conecta la **Red B** (`205.20.0.192/26`) por `eth0` a través de `Swt-1`, y la **Red E** (`205.20.0.128/26`) por `eth2` a través de `Hub-1`.
- `Rtr-D` conecta la **Red D** (`153.10.20.128/27`) por `eth3` a través de `Swt-5`.

**Tabla de ruteo de Rtr-D:**

| Red Destino   | Mask | Next-Hop    | Iface |
| ------------- | ---- | ----------- | ----- |
| 153.10.20.128 | /27  | -           | eth1  |
| 10.0.0.4      | /30  | -           | eth0  |
| 10.0.0.0      | /30  | -           | eth5  |
| 10.0.0.12     | /30  | 10.0.0.5/30 | eth0  |
| 10.0.0.16     | /30  | 10.0.0.10   | eth3  |
| 205.10.128.0  | /25  | 10.0.0.2    | eth5  |
| 205.20.0.128  | /26  | 10.0.0.5    | eth0  |
| 205.20.0.193  | /26  | 10.0.0.1    | eth5  |
| 163.10.5.64   | /27  | 10.0.0.10   | eth3  |

- **a. ¿Está correcta esa tabla de ruteo? En caso de no estarlo, indicar el o los errores encontrados. Escribir la tabla correctamente (no es necesario agregar las redes que conectan contra los ISPs).**
- **b. Con la tabla de ruteo del punto anterior, Red D, ¿tiene salida a Internet? ¿Por qué? ¿Cómo lo solucionaría? Suponga que los demás routers están correctamente configurados, con salida a Internet y que Rtr-D debe salir a Internet por Rtr-C.**
- **c. Teniendo en cuenta lo aplicado en el punto anterior, si Rtr-C tuviese la siguiente entrada en su tabla de ruteo, ¿qué sucedería si desde una PC en Red D se quiere acceder un servidor con IP `163.10.5.15`?**

| Red Destino | Mask | Next-Hop | Iface |
| ----------- | ---- | -------- | ----- |
| 163.10.5.0  | /24  | 10.0.0.9 | eth1  |

- **d. ¿Es posible aplicar sumarización en la tabla del router Rtr-D? ¿Por qué? ¿Qué debería suceder para poder aplicarla?**
- **e. La sumarización aplicada en el punto anterior, ¿se podría aplicar en Rtr-B? ¿Por qué?**
- **f. Escriba la tabla de ruteo de Rtr-B teniendo en cuenta lo siguiente:**
  - Debe llegarse a todas las redes del gráfico.
  - Debe salir a Internet por Rtr-A.
  - Debe pasar por Rtr-D para llegar a Red D.
  - Sumarizar si es posible.
- **g. Si Rtr-C pierde conectividad contra ISP-2, ¿es posible restablecer el acceso a Internet sin esperar a que vuelva la conectividad entre esos dispositivos?**

### **a. ¿Está correcta esa tabla de ruteo? Errores y tabla corregida**

**Respuesta:** **No, la tabla de ruteo de `Rtr-D` contiene varios errores.**

#### **Errores encontrados en la tabla provista:**

1. **Falta una red directamente conectada:**  
    La interfaz `eth3` de `Rtr-D` está conectada al enlace punto a punto con `Rtr-C` (`10.0.0.8/30`). **Esa red conectada directamente no figura en la tabla** (debe tener `Next-Hop: -` e interfaz `eth3`).
2. **Sintaxis incorrecta en el Next-Hop de `10.0.0.12/30`:**  
    Figura configurado con `10.0.0.5/30`. **Un próximo salto es una dirección IP de host de un vecino, jamás lleva máscara de red** (debe ser simplemente `10.0.0.5`).
3. **Error en la dirección de red de Red A:**  
    Figura como `205.10.128.0/25`, pero según la topología la Red A es **`205.10.0.128/25`**.
4. **Error en la dirección de red y próximo salto de Red B:**
    - Figura como red destino `205.20.0.193/26`. Una dirección de red no puede tener un `1` en el último bit de host (es una IP de host). La dirección de red correcta es **`205.20.0.192/26`**.
    - Además, figura con `Next-Hop: 10.0.0.1` e `Iface: eth5` (hacia `Rtr-A`). Aunque físicamente se podría llegar vía `Rtr-A`, el camino directo hacia `Rtr-B` (donde reside la Red B) es a través de `10.0.0.5` por la interfaz `eth0`.
5. **Falta la red del enlace `10.0.0.16/30` o está mal encaminada:**  
    Figura con `Next-Hop: 10.0.0.10` por `eth3` (hacia `Rtr-C`). Para llegar a ese enlace entre `Rtr-A` y `Rtr-C` se puede ir vía `Rtr-C` (`10.0.0.10` por `eth3`) o vía `Rtr-A` (`10.0.0.1` por `eth5`).

---
#### **Tabla de Ruteo de `Rtr-D` Corregida:**

_(No se incluyen las redes punto a punto contra los ISPs por indicación de la consigna)_:

|Red Destino|Máscara|Next-Hop|Interfaz|Tipo de Conexión / Destino|
|:--|:-:|:-:|:-:|:--|
|**`153.10.20.128`**|**/27**|**-**|**`eth1`**|Directamente conectada (Red D)|
|**`10.0.0.0`**|**/30**|**-**|**`eth5`**|Directamente conectada (Enlace Rtr-D–Rtr-A)|
|**`10.0.0.4`**|**/30**|**-**|**`eth0`**|Directamente conectada (Enlace Rtr-D–Rtr-B)|
|**`10.0.0.8`**|**/30**|**-**|**`eth3`**|Directamente conectada (Enlace Rtr-D–Rtr-C)|
|**`205.10.0.128`**|**/25**|**`10.0.0.1`**|**`eth5`**|Red A (vía Rtr-A)|
|**`205.20.0.192`**|**/26**|**`10.0.0.5`**|**`eth0`**|Red B (vía Rtr-B)|
|**`205.20.0.128`**|**/26**|**`10.0.0.5`**|**`eth0`**|Red E (vía Rtr-B)|
|**`163.10.5.64`**|**/27**|**`10.0.0.10`**|**`eth3`**|Red C (vía Rtr-C)|
|**`10.0.0.12`**|**/30**|**`10.0.0.5`**|**`eth0`**|Enlace Rtr-A–Rtr-B (o vía Rtr-A: `10.0.0.1` por `eth5`)|
|**`10.0.0.16`**|**/30**|**`10.0.0.10`**|**`eth3`**|Enlace Rtr-A–Rtr-C (o vía Rtr-A: `10.0.0.1` por `eth5`)|

---
### **b. Conectividad a Internet de Red D y Solución**

- **¿Tiene salida a Internet?**  
    **No, no tiene salida a Internet.**
- **¿Por qué?**  
    En la tabla de ruteo de `Rtr-D` **no existe una ruta por defecto (_Default Gateway_ / `0.0.0.0/0`)**. Cuando un host de la Red D intente comunicarse con una dirección pública en Internet (por ejemplo `8.8.8.8`), `Rtr-D` comparará la IP destino contra su tabla, no encontrará coincidencia y descartará el datagrama (devolviendo un mensaje ICMP _Destination Network Unreachable_).
- **¿Cómo lo solucionaría?**  
    Agregando una entrada de ruta por defecto que apunte a `Rtr-C` a través del enlace de la interfaz `eth3`:
    
    ```
    Red Destino: 0.0.0.0    Máscara: /0    Next-Hop: 10.0.0.10    Interfaz: eth3
    ```
    

---
### **c. Análisis de Bucle de Ruteo hacia `163.10.5.15`**

Si `Rtr-C` tiene configurada la entrada:

```
Red Destino: 163.10.5.0    Máscara: /24    Next-Hop: 10.0.0.9    Interfaz: eth1
```

_(donde `10.0.0.9` es la interfaz `eth3` de `Rtr-D`)_:

- **¿Qué sucede al enviar un paquete a `163.10.5.15`?**  
    Se produce un **bucle de ruteo (_Routing Loop_)** entre `Rtr-D` y `Rtr-C`:
    1. La IP destino es `163.10.5.15`.
    2. En `Rtr-D`: La subred local de Red C configurada es `163.10.5.64/27` (rango útil `.65` a `.94`). Como `.15` no entra en `/27`, `Rtr-D` aplica la regla de coincidencia más específica y cae en la **ruta por defecto `0.0.0.0/0`**, enviando el paquete a `Rtr-C` (`10.0.0.10` por `eth3`).
    3. En `Rtr-C`: Al recibir el paquete para `163.10.5.15`, consulta su tabla. La entrada `/24` (`163.10.5.0/24`) abarca desde `.0` hasta `.255`, por lo que hace _match_. La tabla le indica que debe enviarlo a `10.0.0.9` (`Rtr-D`) por `eth1`.
    4. **Resultado:** `Rtr-D` y `Rtr-C` se reenvían el paquete mutuamente de forma indefinida hasta que el campo **TTL del paquete IP llega a 0**. En ese momento, el router que lo decrementa a cero descarta el datagrama y envía al emisor un mensaje **ICMP _Time Exceeded_ (Tipo 11, Código 0)**.

---
### **d. Sumarización en la tabla de `Rtr-D`**

- **¿Es posible aplicar sumarización en `Rtr-D` tal como está?**  
    **No.**
- **¿Por qué?**  
    Las únicas redes que comparten una raíz común y el mismo Next-Hop/interfaz en `Rtr-D` son la **Red B (`205.20.0.192/26`)** y la **Red E (`205.20.0.128/26`)**, ambas alcanzables vía `Rtr-B` (`10.0.0.5` por `eth0`). Sin embargo:
    - `205.20.0.128/26` en binario en el 4º octeto es: `10 000000`
    - `205.20.0.192/26` en binario en el 4º octeto es: `11 000000`
    - Si se sumarizaran en un prefijo **/25** (`205.20.0.128/25`), este bloque abarcaría desde `205.20.0.128` hasta `205.20.0.255`, lo cual es matemáticamente contiguo.
- **¿Qué debería suceder para poder aplicarla?**  
    Debe cumplirse que:
    1. Ambas redes compartan el **mismo Next-Hop y la misma interfaz de salida** (condición que sí cumplen: `10.0.0.5` por `eth0`).
    2. Que no existan otras subredes intermedias asignadas en otra parte de la topología que queden absorbidas incorrectamente por el prefijo sumarizado.  
        _(Al sumarizar `Red B` y `Red E`, se reemplazan esas dos entradas por: **`205.20.0.128/25` vía `10.0.0.5` por `eth0`**)_.

---
### **e. ¿Se podría aplicar esa sumarización en `Rtr-B`?**

**No, no se puede aplicar en `Rtr-B`.**

- **Justificación:**  
    Tanto la Red B (`eth0`) como la Red E (`eth2`) están **directamente conectadas a interfaces físicas distintas del propio router `Rtr-B`**.  
    Un router jamás puede sumarizar redes que tiene conectadas en interfaces locales diferentes porque necesita discriminar con precisión por cuál de sus puertos físicos debe entregar cada trama local a nivel de enlace de datos.

---
### **f. Tabla de Ruteo de `Rtr-B`**

Requisitos pedidos:

- Llegar a todas las redes.
- Salida a Internet por `Rtr-A`.
- Pasar por `Rtr-D` para llegar a Red D.
- Sumarizar si es posible.

|Red Destino|Máscara|Next-Hop|Interfaz|Justificación / Criterio|
|:--|:-:|:-:|:-:|:--|
|**`205.20.0.192`**|**/26**|**-**|**`eth0`**|Directamente conectada (Red B)|
|**`205.20.0.128`**|**/26**|**-**|**`eth2`**|Directamente conectada (Red E)|
|**`10.0.0.4`**|**/30**|**-**|**`eth1`**|Directamente conectada (Enlace Rtr-B–Rtr-D)|
|**`10.0.0.12`**|**/30**|**-**|**`eth3`**|Directamente conectada (Enlace Rtr-B–Rtr-A)|
|**`153.10.20.128`**|**/27**|**`10.0.0.6`**|**`eth1`**|Red D (especificado: pasar por Rtr-D)|
|**`10.0.0.0`**|**/30**|**`10.0.0.6`**|**`eth1`**|Enlace Rtr-D–Rtr-A (vía Rtr-D)|
|**`10.0.0.8`**|**/30**|**`10.0.0.6`**|**`eth1`**|Enlace Rtr-D–Rtr-C (vía Rtr-D)|
|**`205.10.0.128`**|**/25**|**`10.0.0.13`**|**`eth3`**|Red A (vía Rtr-A)|
|**`163.10.5.64`**|**/27**|**`10.0.0.13`**|**`eth3`**|Red C (o vía Rtr-D)|
|**`10.0.0.16`**|**/30**|**`10.0.0.13`**|**`eth3`**|Enlace Rtr-A–Rtr-C (vía Rtr-A)|
|**`0.0.0.0`**|**/0**|**`10.0.0.13`**|**`eth3`**|Default Gateway hacia Internet por Rtr-A|

_(Nota: en `Rtr-B` muchas de las redes alcanzables vía `Rtr-A` quedan cubiertas directamente por la ruta por defecto `0.0.0.0/0`, simplificando la tabla)_.

---

### **g. Restablecimiento del acceso a Internet si `Rtr-C` pierde conectividad con `ISP-2`**

**Sí, es totalmente posible.**

- **¿Cómo se logra?**  
    Como la topología cuenta con dos salidas a Internet (**`ISP-1`** conectado a `Rtr-A` e **`ISP-2`** conectado a `Rtr-C`), si el enlace entre `Rtr-C` e `ISP-2` se cae, se puede reconfigurar la **ruta por defecto en `Rtr-C`** para desviar el tráfico hacia `Rtr-A`:
    - Ya sea a través del enlace directo con `Rtr-A` (`10.0.0.16/30` por `eth3`, apuntando al Next-Hop `10.0.0.17`).
    - O a través de `Rtr-D` (`10.0.0.8/30` por `eth1`, apuntando al Next-Hop `10.0.0.9`).  
        De este modo, todo el tráfico hacia Internet de `Rtr-C` y sus redes dependientes saldrá a través de `Rtr-A` hacia `ISP-1` de manera transparente.

---
## 6. Evalúe para cada caso si el mensaje llegará a destino, saltos que tomará y tipo de respuesta recibida en el emisor.

![[Pasted image 20261202121602.png]]

**Diagrama de red:**
- **router1** (verde): `eth0: 10.0.0.1/24` (hacia `router2`), `eth1: 10.0.3.2/24` (hacia `router3`), `eth2: 10.0.4.1/24` (hacia `n5`, con `pc-a` en `10.0.4.20/24`).
- **router2** (magenta): `eth0: 10.0.0.2/24` (hacia `router1`), `eth1: 10.0.1.1/24` (hacia `router4`), `eth2: 10.0.5.1/24` (hacia `n7`, con `pc-b` en `10.0.5.20/24`).
- **router3** (marrón): `eth0: 10.0.2.2/24` (hacia `router4`), `eth1: 10.0.3.1/24` (hacia `router1`), `eth2: 10.0.7.1/24` (hacia `n6`, con `pc-c` en `10.0.7.20/24`).
- **router4** (celeste): `eth0: 10.0.1.2/24` (hacia `router2`), `eth1: 10.0.2.1/24` (hacia `router3`), `eth2: 10.0.6.1/24` (hacia `n8`, con `pc-d` en `10.0.6.20/24`).

**Tabla de ruteo router1:**

| Destination | Gateway | Genmask | Iface |
|---|---|---|---|
| 10.0.0.0 | 0.0.0.0 | 255.255.255.0 | eth0 |
| 10.0.3.0 | 0.0.0.0 | 255.255.255.0 | eth1 |
| 10.0.4.0 | 0.0.0.0 | 255.255.255.0 | eth2 |
| 10.0.0.0 | 10.0.3.1 | 255.0.0.0 | eth1 |
| 0.0.0.0 | 10.0.0.2 | 0.0.0.0 | eth0 |

**Tabla de ruteo router2:**

| Destination | Gateway | Genmask | Iface |
|---|---|---|---|
| 10.0.0.0 | 0.0.0.0 | 255.255.255.0 | eth0 |
| 10.0.1.0 | 0.0.0.0 | 255.255.255.0 | eth1 |
| 10.0.5.0 | 0.0.0.0 | 255.255.255.0 | eth2 |
| 0.0.0.0 | 10.0.0.1 | 0.0.0.0 | eth0 |

**Tabla de ruteo router3:**

| Destination | Gateway | Genmask | Iface |
|---|---|---|---|
| 10.0.2.0 | 0.0.0.0 | 255.255.255.0 | eth0 |
| 10.0.3.0 | 0.0.0.0 | 255.255.255.0 | eth1 |
| 10.0.7.0 | 0.0.0.0 | 255.255.255.0 | eth2 |
| 0.0.0.0 | 10.0.2.1 | 0.0.0.0 | eth0 |

**Tabla de ruteo router4:**

| Destination | Gateway | Genmask | Iface |
|---|---|---|---|
| 10.0.1.0 | 0.0.0.0 | 255.255.255.0 | eth0 |
| 10.0.2.0 | 0.0.0.0 | 255.255.255.0 | eth1 |
| 10.0.6.0 | 0.0.0.0 | 255.255.255.0 | eth2 |
| 10.0.0.0 | 10.0.1.1 | 255.0.0.0 | eth0 |

- Un mensaje ICMP enviado por PC-B a PC-C.
- Un mensaje ICMP enviado por PC-C a PC-B.
- Un mensaje ICMP enviado por PC-C a `8.8.8.8`.
- Un mensaje ICMP enviado por PC-B a `8.8.8.8`.

### **1. Topología y Tablas de Ruteo del Escenario**

A partir de la figura del ejercicio:

- **Hosts:**
    - **PC-A:** `10.0.4.20/24` (Default Gateway: `Router 1` en `10.0.4.1`).
    - **PC-B:** `10.0.5.20/24` (Default Gateway: `Router 2` en `10.0.5.1`).
    - **PC-C:** `10.0.7.20/24` (Default Gateway: `Router 3` en `10.0.7.1`).
    - **PC-D:** `10.0.6.20/24` (Default Gateway: `Router 4` en `10.0.6.1`).
- **Tablas de ruteo configuradas en los routers:**
    - **`router1` (verde):**
        - `10.0.0.0/24` $\rightarrow$ `0.0.0.0` por `eth0`
        - `10.0.3.0/24` $\rightarrow$ `0.0.0.0` por `eth1`
        - `10.0.4.0/24` $\rightarrow$ `0.0.0.0` por `eth2`
        - `10.0.1.0/24` $\rightarrow$ `10.0.3.1` por `eth1`
        - `0.0.0.0/0` $\rightarrow$ `10.0.0.2` por `eth0` (hacia `router2`)
    - **`router2` (magenta):**
        - `10.0.0.0/24` $\rightarrow$ `0.0.0.0` por `eth0`
        - `10.0.1.0/24` $\rightarrow$ `0.0.0.0` por `eth1`
        - `10.0.5.0/24` $\rightarrow$ `0.0.0.0` por `eth2`
        - `0.0.0.0/0` $\rightarrow$ `10.0.0.1` por `eth0` (hacia `router1`)
    - **`router3` (marrón):**
        - `10.0.2.0/24` $\rightarrow$ `0.0.0.0` por `eth0`
        - `10.0.3.0/24` $\rightarrow$ `0.0.0.0` por `eth1`
        - `10.0.7.0/24` $\rightarrow$ `0.0.0.0` por `eth2`
        - `0.0.0.0/0` $\rightarrow$ `10.0.2.1` por `eth0` (hacia `router4`)
    - **`router4` (azul):**
        - `10.0.1.0/24` $\rightarrow$ `0.0.0.0` por `eth0`
        - `10.0.2.0/24` $\rightarrow$ `0.0.0.0` por `eth1`
        - `10.0.6.0/24` $\rightarrow$ `0.0.0.0` por `eth2`
        - `10.0.0.0/8` $\rightarrow$ `10.0.1.1` por `eth0` (hacia `router2`) _(¡sin ruta default `0.0.0.0/0`!)_

---
### **2. Análisis Caso por Caso**

---
#### **Caso 1: Un mensaje ICMP enviado por PC-B a PC-C**

- **Emisor:** `PC-B` (`10.0.5.20`).
- **Destino:** `PC-C` (`10.0.7.20`).

1. **En PC-B:** `10.0.7.20` es remota $\rightarrow$ la envía a su default gateway `router2` (`10.0.5.1`).
2. **En Router 2:** Busca en su tabla la IP `10.0.7.20`. No coincide con `10.0.0.0/24`, `10.0.1.0/24` ni `10.0.5.0/24`. Cae en la ruta por defecto **`0.0.0.0/0`** y se reenvía a `10.0.0.1` (`router1`) por `eth0`.
3. **En Router 1:** Busca en su tabla la IP `10.0.7.20`. No coincide con ninguna de sus redes locales ni con `10.0.1.0/24`. Cae en su ruta por defecto **`0.0.0.0/0`**, que apunta a `10.0.0.2` (`router2`) por `eth0`.
4. **Bucle de ruteo (_Routing Loop_):**  
    `router1` y `router2` se reenvían el paquete mutuamente a través del enlace `eth0` de forma indefinida, decrementando el campo TTL en cada salto hasta que el **TTL llega a 0**.

- **¿Llegará a destino?** **No llega a destino.**
- **Saltos que tomará:** `PC-B` $\rightarrow$ `Router 2` $\rightarrow$ `Router 1` $\rightarrow$ `Router 2` $\rightarrow$ `Router 1` ... _(bucle infinito entre Router 1 y Router 2 hasta agotar TTL)_.
- **Tipo de respuesta recibida en el emisor (PC-B):**  
    Mensaje **ICMP _Time Exceeded_ (Tipo 11, Código 0 - TTL expired in transit)** generado por el router donde el TTL se decrementó a 0.

---
#### **Caso 2: Un mensaje ICMP enviado por PC-C a PC-B**

- **Emisor:** `PC-C` (`10.0.7.20`).
- **Destino:** `PC-B` (`10.0.5.20`).

1. **Trayecto de ida (ICMP _Echo Request_):**
    
    - **PC-C:** Envía el paquete a su gateway `router3` (`10.0.7.1`).
    - **Router 3:** Para `10.0.5.20`, cae en la ruta por defecto **`0.0.0.0/0`** hacia `10.0.2.1` (`router4`) por `eth0`.
    - **Router 4:** Para `10.0.5.20`, no coincide con sus enlaces `/24`, pero sí hace match con la entrada sumarizada **`10.0.0.0/8`** (`255.0.0.0`), enviándolo a `10.0.1.1` (`router2`) por `eth0`.
    - **Router 2:** La red `10.0.5.0/24` está **directamente conectada** en `eth2`. El router entrega el paquete a **`PC-B`**.
    - _El mensaje de solicitud (Echo Request) **SÍ llega físicamente a destino (PC-B)**._
2. **Trayecto de vuelta (ICMP _Echo Reply_ de PC-B a PC-C):**
    
    - PC-B genera la respuesta con destino `10.0.7.20` y se la envía a su gateway `router2`.
    - Como vimos en el **Caso 1**, el tráfico desde `router2` hacia `10.0.7.20` entra en un **bucle de ruteo entre Router 2 y Router 1**, consumiendo su TTL y descartándose.

- **¿Llegará a destino?**
    - El paquete de ida (**Echo Request**) **sí llega a destino (PC-B)**.
    - Sin embargo, la comunicación bidireccional no se completa porque la respuesta (**Echo Reply**) se pierde en el bucle entre `Router 1` y `Router 2`.
- **Saltos que tomará el mensaje (ida):** `PC-C` $\rightarrow$ `Router 3` $\rightarrow$ `Router 4` $\rightarrow$ `Router 2` $\rightarrow$ `PC-B`.
- **Tipo de respuesta recibida en el emisor (PC-C):**  
    Al no regresar el Echo Reply, PC-C experimenta un **Tiempo de espera agotado (_Request timed out_)**.

---
#### **Caso 3: Un mensaje ICMP enviado por PC-C a 8.8.8.8**

- **Emisor:** `PC-C` (`10.0.7.20`).
- **Destino:** `8.8.8.8` (Internet).

1. **En PC-C:** Destino remoto $\rightarrow$ envía a `router3` (`10.0.7.1`).
2. **En Router 3:** `8.8.8.8` no coincide con redes locales $\rightarrow$ cae en **`0.0.0.0/0`** y se envía al next-hop `10.0.2.1` (`router4`) por `eth0`.
3. **En Router 4:** Busca `8.8.8.8` en su tabla:
    - No coincide con `10.0.1.0/24`, `10.0.2.0/24` ni `10.0.6.0/24`.
    - No coincide con `10.0.0.0/8` (el primer octeto es 8, no 10).
    - **`router4` no tiene configurada ninguna ruta por defecto (`0.0.0.0/0`)**.
4. **Descarte:** Al no tener ruta para la red destino, `router4` **descarta el datagrama**.

- **¿Llegará a destino?** **No llega a destino.**
- **Saltos que tomará:** `PC-C` $\rightarrow$ `Router 3` $\rightarrow$ `Router 4` _(descartado en Router 4)_.
- **Tipo de respuesta recibida en el emisor (PC-C):**  
    Mensaje **ICMP _Destination Network Unreachable_ (Tipo 3, Código 0)** emitido por `Router 4` (`10.0.2.1`).

---
#### **Caso 4: Un mensaje ICMP enviado por PC-B a 8.8.8.8**

- **Emisor:** `PC-B` (`10.0.5.20`).
- **Destino:** `8.8.8.8` (Internet).

1. **En PC-B:** Destino remoto $\rightarrow$ envía a `router2` (`10.0.5.1`).
2. **En Router 2:** Para `8.8.8.8`, no hay coincidencia local $\rightarrow$ cae en su ruta por defecto **`0.0.0.0/0`**, enviándolo a `10.0.0.1` (`router1`) por `eth0`.
3. **En Router 1:** Para `8.8.8.8`, no hay coincidencia local $\rightarrow$ cae en su ruta por defecto **`0.0.0.0/0`**, enviándolo a `10.0.0.2` (`router2`) por `eth0`.
4. **Bucle de ruteo (_Routing Loop_):**  
    Al igual que en el Caso 1, el paquete rebota indefinidamente entre `router1` y `router2` por `eth0` hasta que el **TTL llega a 0**.

- **¿Llegará a destino?** **No llega a destino.**
- **Saltos que tomará:** `PC-B` $\rightarrow$ `Router 2` $\rightarrow$ `Router 1` $\rightarrow$ `Router 2` ... _(bucle infinito entre Router 2 y Router 1)_.
- **Tipo de respuesta recibida en el emisor (PC-B):**  
    Mensaje **ICMP _Time Exceeded_ (Tipo 11, Código 0 - TTL expired in transit)** generado por el router donde el TTL expire.

---
### **3. Tabla Resumen Comparativa**

|Caso|¿Llega a Destino?|Camino / Saltos|Tipo de Respuesta en el Emisor|
|:--|:-:|:--|:--|
|**PC-B a PC-C**|**No**|`PC-B` $\rightarrow$ `R2` $\rightarrow$ `R1` $\leftrightarrow$ `R2` _(Bucle)_|**ICMP Tipo 11 Código 0** _(Time Exceeded - TTL expired)_|
|**PC-C a PC-B**|**Parcial (Ida Sí, Vuelta No)**|**Ida:** `PC-C` $\rightarrow$ `R3` $\rightarrow$ `R4` $\rightarrow$ `R2` $\rightarrow$ `PC-B`**Vuelta:** `PC-B` $\rightarrow$ `R2` $\leftrightarrow$ `R1` _(Bucle)_|**Timeout** _(Request timed out)_ en PC-C|
|**PC-C a 8.8.8.8**|**No**|`PC-C` $\rightarrow$ `R3` $\rightarrow$ `R4` _(Descarte)_|**ICMP Tipo 3 Código 0** _(Destination Network Unreachable)_|
|**PC-B a 8.8.8.8**|**No**|`PC-B` $\rightarrow$ `R2` $\leftrightarrow$ `R1` _(Bucle)_|**ICMP Tipo 11 Código 0** _(Time Exceeded - TTL expired)_|

---
## DHCP y NAT

## 7. Con la máquina virtual con acceso a Internet realice las siguientes observaciones respecto de la autoconfiguración IP vía DHCP:
- **a. Inicie una captura de tráfico Wireshark utilizando el filtro `bootp` para visualizar únicamente tráfico de DHCP.**
- **b. En una terminal de root, ejecute el comando `$ sudo /sbin/dhclient eth0` y analice el intercambio de paquetes capturado.**
- **c. Analice la información registrada en el archivo `/var/lib/dhcp/dhclient.leases`, ¿cuál parece su función?**
- **d. Ejecute el siguiente comando para eliminar información temporal asignada por el servidor DHCP.**
  ```
  $ rm /var/lib/dhcp/dhclient.leases
  ```
- **e. En una terminal de root, vuelva a ejecutar el comando `$ sudo /sbin/dhclient eth0` y analice el intercambio de paquetes capturado nuevamente. ¿A qué se debió la diferencia con lo observado en el punto "b"?**
- **f. Tanto en "b" como en "e", ¿qué información es brindada al host que realiza la petición DHCP, además de la dirección IP que tiene que utilizar?**

### **a. Filtro de captura en Wireshark (`bootp`)**

- **Razón del filtro:**  
    DHCP (_Dynamic Host Configuration Protocol_, RFC 2131) fue diseñado como una extensión y evolución compatible hacia atrás del protocolo **BOOTP** (_Bootstrap Protocol_, RFC 951).
- Por este motivo histórico en la pila de red:
    - Utiliza los mismos puertos de transporte UDP: **puerto 67 (servidor)** y **puerto 68 (cliente)**.
    - La estructura del datagrama conserva el formato de cabecera de BOOTP.
- En Wireshark, el filtro de visualización tradicional para capturar todo el tráfico DHCP es **`bootp`** (o en versiones más modernas, indistintamente `dhcp`).

---
### **b. Ejecución de `dhclient eth0` con concesión previa**

Al ejecutar `dhclient` en una máquina que **ya había obtenido una IP anteriormente y conserva su archivo de leases**:

- **Intercambio capturado:**  
    Se observa un intercambio abreviado de **2 paquetes**:
    1. **DHCP Request:** El cliente no inicia buscando servidores desde cero, sino que envía un `Request` solicitando confirmar y renovar la dirección IP que tenía asignada previamente (almacenada en su caché local).
    2. **DHCP ACK:** El servidor DHCP valida que la dirección IP solicitada sigue libre y disponible dentro de su pool para ese cliente y responde afirmativamente confirmando la concesión.

---
### **c. Función del archivo `/var/lib/dhcp/dhclient.leases`**

- **Función:**  
    Es la **base de datos local de concesiones (_leases_) del cliente DHCP** en sistemas GNU/Linux.
- **Contenido registrado:**  
    Allí el demonio `dhclient` almacena de forma persistente el historial de todas las configuraciones asignadas por los servidores DHCP:
    - Dirección IP asignada (`fixed-address`).
    - Máscara de subred (`subnet-mask`).
    - Puerta de enlace por defecto (`routers`).
    - Servidores DNS (`domain-name-servers`).
    - Dominio local (`domain-name`).
    - Identificador del servidor DHCP (`dhcp-server-identifier`).
    - Tiempos y vigencia de la concesión: fecha y hora de inicio, momento de renovación (**T1 / `renew`**), momento de re-enlace (**T2 / `rebind`**) y fecha de expiración definitiva (**`expire`**).
- **Utilidad:**  
    Permite al cliente acelerar el proceso de configuración en reinicios o reactivaciones de interfaz solicitando directamente la última IP válida conocida sin necesidad de inundar la red local con un proceso de descubrimiento completo.

---
### **d. y e. Eliminación del archivo de leases y nueva ejecución**

Tras eliminar `/var/lib/dhcp/dhclient.leases` con `rm` y volver a ejecutar `$ sudo /sbin/dhclient eth0`:

#### **Intercambio de paquetes capturado:**

Se observa el **ciclo completo de 4 pasos (DORA)**:

1. **DHCP Discover:** El cliente (en estado _INIT_, sin dirección IP previa conocida) emite un paquete en **broadcast** (`IP Origen: 0.0.0.0`, `IP Destino: 255.255.255.255`) consultando qué servidores DHCP existen en el segmento local.
2. **DHCP Offer:** Uno o más servidores DHCP disponibles responden ofreciendo una dirección IP libre de su pool de direcciones y los parámetros básicos de red.
3. **DHCP Request:** El cliente selecciona una de las ofertas recibidas y transmite un `Request` en broadcast notificando formalmente al servidor elegido que acepta su oferta (y avisando indirectamente a otros posibles servidores que pueden liberar las suyas).
4. **DHCP ACK:** El servidor seleccionado confirma la transacción, formaliza el arrendamiento en su base de datos y envía los parámetros definitivos.

#### **¿A qué se debió la diferencia con el punto "b"?**

- En el punto **b**, el cliente disponía del archivo de leases, por lo que conocía su IP anterior e intentó directamente **renovarla o revalidarla (Request $\rightarrow$ ACK)**.
- En el punto **e**, al borrarse el archivo `/var/lib/dhcp/dhclient.leases`, el cliente perdió todo registro de configuraciones anteriores. Al encontrarse en estado inicial limpio, **se vio forzado a ejecutar el ciclo completo de descubrimiento de 4 vías (Discover $\rightarrow$ Offer $\rightarrow$ Request $\rightarrow$ ACK)**.

---
### **f. Parámetros brindados al host además de la dirección IP**

Mediante el campo de **Opciones de DHCP (_DHCP Options_)** que viaja dentro de los mensajes `DHCP Offer` y `DHCP ACK`, el servidor entrega al host toda la información requerida para que este se integre plenamente a la red y navegue en Internet:

1. **Máscara de subred (_Subnet Mask - Opción 1_):** Define la longitud del prefijo de red para que el host identifique qué destinos son locales y cuáles remotos.
2. **Puerta de enlace predeterminada (_Router / Default Gateway - Opción 3_):** Dirección IP del router local por el cual el host debe enviar el tráfico dirigido a otras subredes o a Internet.
3. **Servidores de nombres de dominio (_Domain Name Server - Opción 6_):** Lista de direcciones IP de los servidores DNS a los que el host enviará sus consultas de resolución de nombres.
4. **Tiempo de concesión (_IP Address Lease Time - Opción 51_):** Duración en segundos durante la cual el host tiene derecho a utilizar esa dirección IP antes de renovarla.
5. **Nombre de dominio local (_Domain Name - Opción 15_):** Sufijo de dominio para búsquedas automáticas no calificadas.
6. **Identificador del servidor (_DHCP Server Identifier - Opción 54_):** Dirección IP del servidor DHCP que otorgó la concesión.
7. **Parámetros adicionales opcionales:** Tamaño de MTU de la interfaz (Opción 26), servidores NTP de sincronización horaria (Opción 42), entre otros.

---
## 8. ¿Qué es NAT y para qué sirve? De un ejemplo de su uso y analice cómo funcionaría en ese entorno. *Ayuda: analizar el servicio de Internet hogareño en el cual varios dispositivos usan Internet simultáneamente.*

---
### **1. ¿Qué es NAT?**

**NAT (_Network Address Translation_ / Traslación de Direcciones de Red)** es un mecanismo estandarizado (RFC 1631 y RFC 3022) que opera principalmente en los routers de borde y permite **trasladar o mapear direcciones de un espacio de direccionamiento privado (no enrutable en Internet) a direcciones de un espacio público enrutable globalmente, y viceversa.**

En la práctica habitual, cuando múltiples hosts deben compartir una o pocas IPs públicas, se emplea una variante de NAT denominada **NAPT (_Network Address Port Translation_)** o **PAT (_Port Address Translation_)**, conocida también como **IP Masquerading** o **NAT Overload.** En este esquema, el router no solo reescribe las direcciones IP en la cabecera del datagrama (Capa 3), sino que además inspecciona y reescribe los **puertos de la capa de transporte (Capa 4 - TCP/UDP)** o identificadores de ICMP para distinguir y multiplexar los flujos de tráfico de cada equipo local.

---
### **2. ¿Para qué sirve?**

- **Solución temporal ante el agotamiento de direcciones IPv4:** Permite que redes enteras compuestas por decenas, cientos o miles de máquinas naveguen en Internet utilizando una única dirección IP pública registrada (o un pool muy reducido de ellas), mitigando la escasez crítica del espacio IPv4.
- **Reutilización del espacio de direccionamiento privado (RFC 1918):** Permite a cualquier organización o usuario armar sus subredes internas utilizando bloques privados (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) sin requerir autorización de la IANA/RIRs ni preocuparse por la unicidad global de esas IPs dentro de la LAN.
- **Seguridad y ocultamiento de topología:** Oculta la estructura interna de la red local frente al exterior. Desde la perspectiva de Internet, todo el tráfico parece originarse en la interfaz externa del router; ningún host externo puede iniciar directamente una conexión hacia una IP privada interna a menos que se configure una regla explícita de desvío de puertos (_Port Forwarding_).
- **Flexibilidad administrativa:** Si la organización cambia de proveedor de Internet (ISP) y se modifica la IP pública asignada, no es necesario reconfigurar las direcciones IP privadas de los equipos internos; solo cambia la configuración externa del router NAT.

---
### **3. Ejemplo de uso: Servicio de Internet Hogareño**

#### **Escenario:**

- Un usuario contrata un servicio hogareño de Internet (fibra, cablemódem o DSL).
- El módem/router provisto por el ISP recibe en su interfaz WAN **una única dirección IP pública** (por ejemplo, `200.45.10.25`), asignada típicamente vía DHCP o PPPoE.
- En el lado interno (interfaz LAN / Wi-Fi), el router crea una red privada (por ejemplo, `192.168.1.0/24`) y actúa como servidor DHCP local asignando IPs privadas a los dispositivos del hogar:
    - **PC de escritorio:** `192.168.1.10`
    - **Teléfono móvil:** `192.168.1.20`
    - **Smart TV:** `192.168.1.30`
    - **Router LAN (Gateway):** `192.168.1.1`

---
#### **Análisis del funcionamiento paso a paso (NAPT / Overload):**

Supongamos que tanto la **PC** como el **Teléfono móvil** deciden conectarse simultáneamente a servidores web externos:

```
[PC: 192.168.1.10] ----\
                        +--> [ Router NAT ] ====( Internet )====> Servidores Web
[Celular: 192.168.1.20]-/   WAN: 200.45.10.25
```

1. **Generación del tráfico saliente en los hosts locales:**
    - La **PC** abre un navegador para consultar un sitio web (`142.250.190.46:80`). Su sistema operativo asigna el socket local `192.168.1.10:51000`.
    - El **Teléfono móvil** abre una aplicación conectándose a otro servidor (`157.240.22.35:443`). Su sistema operativo asigna casualmente el mismo número de puerto efímero: `192.168.1.20:51000`.
    - Ambos paquetes viajan por la red local hacia el default gateway (`192.168.1.1`).
      
2. **Procesamiento y traducción en el Router NAT:**
    - Al recibir los datagramas salientes dirigidos a Internet, el router detecta que las IPs origen son privadas y no pueden transitar por la red pública.
    - El router **modifica la cabecera IP**, sustituyendo la dirección IP origen privada por su propia **IP pública WAN (`200.45.10.25`)**.
    - Como ambos hosts usaron el puerto `51000`, el router **modifica la cabecera TCP** y asigna un puerto externo libre a cada flujo para evitar colisiones.
    - Registra cada correspondencia en su **Tabla de Estados de NAT (_NAT Translation Table_)** e inicia un temporizador de actividad (_timer_):

| Dirección y Puerto Interno (LAN) | Dirección y Puerto Externo Traducido (WAN) | Destino Remoto (Internet) | Protocolo |
| :------------------------------- | :----------------------------------------- | :------------------------ | :-------: |
| `192.168.1.10:51000`             | `200.45.10.25:40001`                       | `142.250.190.46:80`       |    TCP    |
| `192.168.1.20:51000`             | `200.45.10.25:40002`                       | `157.240.22.35:443`       |    TCP    |
- Recalcula los checksums de IP y TCP y despacha los datagramas hacia Internet.
1. **Respuesta desde los servidores remotos:**
    - El servidor `142.250.190.46` responde enviando el paquete a `200.45.10.25:40001`.
    - El servidor `157.240.22.35` responde enviando el paquete a `200.45.10.25:40002`.
      
2. **Traducción inversa y entrega local:**
    - Cuando el router recibe los paquetes entrantes en su interfaz WAN, inspecciona el **puerto de destino**:
        - El paquete con destino al puerto `40001` coincide con la entrada de la PC $\rightarrow$ el router reescribe la IP y puerto destino a `192.168.1.10:51000` y lo envía por la interfaz LAN hacia la PC.
        - El paquete con destino al puerto `40002` coincide con la entrada del celular $\rightarrow$ reescribe la IP y puerto destino a `192.168.1.20:51000` y lo entrega al celular vía Wi-Fi.
    - Cada dispositivo recibe la respuesta de forma transparente, sin advertir que en el medio sus direcciones y puertos fueron reescritos.

---
## 9. ¿Qué especifica la RFC 1918 y cómo se relaciona con NAT?

---
### **1. ¿Qué especifica la RFC 1918?**

La **RFC 1918** (_"Address Allocation for Private Internets"_ / Asignación de Direcciones para Redes Privadas de Internet) estandariza la reserva formal de un conjunto de bloques de direcciones IPv4 para ser utilizados **exclusivamente dentro de redes privadas (intranets, entornos corporativos o redes hogareñas)** sin necesidad de coordinar ni registrar su uso ante la IANA o los Registros Regionales de Internet (RIRs).

#### **A. Bloques y rangos de direcciones privadas reservados:**

La RFC 1918 define tres bloques continuos de direccionamiento privado:

| Bloque / Clase Original              | Rango de Direcciones IP           |    Notación CIDR     | Cantidad de Direcciones |
| :----------------------------------- | :-------------------------------- | :------------------: | :---------------------: |
| **Bloque de 24 bits (1 Clase A)**    | `10.0.0.0` a `10.255.255.255`     |   **`10.0.0.0/8`**   | $2^{24} = 16.777.216$ |
| **Bloque de 20 bits (16 Clases B)**  | `172.16.0.0` a `172.31.255.255`   | **`172.16.0.0/12`**  | $2^{20} = 1.048.576$  |
| **Bloque de 16 bits (256 Clases C)** | `192.168.0.0` a `192.168.255.255` | **`192.168.0.0/16`** |   $2^{16} = 65.536$   |

#### **B. Regla fundamental de enrutamiento:**

- **No son enrutables globalmente en Internet:** Las direcciones comprendidas en estos rangos **no tienen unicidad global**. Millones de organizaciones y hogares en todo el mundo utilizan en sus redes internas exactamente el mismo rango (como `192.168.1.0/24`).
- Por estándar y configuración estricta, **los routers que forman la infraestructura pública de Internet descartan de forma inmediata cualquier datagrama que tenga como dirección IP origen o destino una dirección de la RFC 1918**, y estas redes nunca son anunciadas a través de protocolos de ruteo externo como BGP.

---
### **2. ¿Cómo se relaciona la RFC 1918 con NAT?**

La RFC 1918 y NAT forman una **solución simbiótica fundamental** que permitió extender la viabilidad del protocolo IPv4 ante el agotamiento de direcciones:

1. **NAT es el habilitador de conectividad hacia Internet para las IPs RFC 1918:**  
    Un host configurado con una dirección de la RFC 1918 puede comunicarse perfectamente dentro de su propia subred o con otras subredes privadas locales, pero **no podría comunicarse directamente con servidores en Internet**, ya que las respuestas jamás sabrían cómo regresar a él y los routers intermediarios descartarían el tráfico.  
    **NAT resuelve esta limitación:** se ubica en el router de borde (gateway) y, cada vez que un paquete con dirección privada sale hacia Internet, traduce esa IP privada por una dirección IP pública registrada y enrutable.
    
2. **Reutilización masiva del espacio de direccionamiento:**  
    Al desacoplar el direccionamiento interno del direccionamiento público global, la combinación de la RFC 1918 y NAT permite que redes completas con cientos o miles de equipos naveguen simultáneamente consumiendo **una única dirección IP pública registrada** (mediante NAPT / PAT / IP Masquerading).
    
3. **Aislamiento y seguridad por diseño:**  
    Dado que los paquetes con direcciones RFC 1918 no circulan por la red pública, las máquinas internas quedan naturalmente **ocultas e inaccesibles desde el exterior**, impidiendo que usuarios o atacantes en Internet inicien conexiones directas contra los hosts internos a menos que el router NAT configure reglas explícitas de reenvío de puertos (_Port Forwarding_).

---
## 10. En la red de su casa o trabajo verifique la dirección IP de su computadora y luego acceda a `www.cualesmiip.com`. ¿Qué observa? ¿Puede explicar qué sucede?

---
### **1. ¿Qué se observa al realizar la prueba?**

1. **Al verificar la IP local en la propia computadora:**
    - En **Linux:** ejecutando `$ ip addr` o `$ ifconfig`.
    - En **Windows:** ejecutando `> ipconfig`.
    - **Resultado observado:** La tarjeta de red (física o Wi-Fi) tiene asignada una **dirección IP privada** perteneciente a los rangos de la **RFC 1918**, como por ejemplo:
        - `192.168.1.45/24` _(o `192.168.0.X`)_
        - `10.0.0.X`
        - `172.16.X.X`
          
2. **Al ingresar en el navegador web al sitio `www.cualesmiip.com`:**
    - **Resultado observado:** El sitio web reporta una dirección IP **completamente diferente a la IP de la máquina**, correspondiente a una **dirección IP pública globalmente enrutable** asignada por el Proveedor de Servicios de Internet (ISP) a la conexión del hogar o empresa (por ejemplo, `181.44.120.58` o `200.45.10.25`).
      
3. **Observación adicional clave (multiplexación de equipos):**
    - Si se repite la consulta a `www.cualesmiip.com` desde otro dispositivo conectado a la misma red local (por ejemplo, un teléfono móvil conectado por Wi-Fi u otra computadora):
        - Cada dispositivo tiene su **propia IP privada local distinta** dentro de la LAN (ej: `.45` y `.60`).
        - Sin embargo, **ambos reportan exactamente la misma dirección IP pública** hacia el exterior.

---
### **2. ¿Qué sucede técnicamente?**

Esta discrepancia es la manifestación directa del funcionamiento de **NAT / NAPT (_Network Address and Port Translation_)** operando en el router de acceso (módem/router hogareño o gateway corporativo):

```
[ PC local ]
IP: 192.168.1.45:52310
       |
       |  (Trama Ethernet en LAN privada)
       v
[ Router NAT ]
Interfaz LAN: 192.168.1.1
Interfaz WAN: 181.44.120.58  <--- (Única IP pública provista por el ISP)
       |
       |  (Datagrama IP por Internet hacia cualesmiip.com)
       v
[ Servidor www.cualesmiip.com ]
Ve como IP origen: 181.44.120.58
```

#### **Paso a paso del proceso:**
1. **Emisión de la solicitud en la LAN:**  
    Cuando la computadora abre la página web, genera datagramas IP cuya cabecera lleva:
    - **IP Origen:** `192.168.1.45` (su IP privada local).
    - **IP Destino:** la IP pública del servidor web de `cualesmiip.com`.
    - Como el destino es externo a la subred, el paquete se envía al default gateway (el router hogareño).
      
2. **Traducción en el Router NAT:**  
    Como las direcciones de la RFC 1918 no son enrutables en la red pública de Internet, el router **intercepta el datagrama en su interfaz WAN y reescribe la cabecera IP**:
    - Sustituye la **IP origen privada** (`192.168.1.45`) por su propia **IP pública WAN** (`181.44.120.58`).
    - Sustituye el puerto TCP origen por un puerto efímero asignado por el propio router.
    - Crea una entrada en su **tabla de estados de NAT (_NAT Translation Table_)** para recordar que ese flujo corresponde a esa PC local.
      
3. **Recepción en el servidor web:**  
    El servidor de `www.cualesmiip.com` recibe el paquete HTTP. Al inspeccionar el campo _Source IP_ de la cabecera del datagrama recibido, **únicamente ve la IP pública del router NAT** (`181.44.120.58`). El servidor web no tiene forma alguna de conocer ni ver la IP privada interna, ya que viajó enmascarada.
    
4. **Respuesta hacia el cliente:**  
    El servidor web responde enviando la página a la IP pública del router. Al ingresar por la WAN, el router consulta su tabla de estados de NAT, reescribe la IP destino de vuelta a `192.168.1.45` y entrega el paquete a la computadora dentro de la red local.
    
---
## 11. Resuelva las consignas que se dan a continuación.
- **a. En base a la siguiente topología y a las tablas que se muestran, complete los datos que faltan.**

![[Pasted image 20261202134707.png]]

**Diagrama de red:**
- `PC-A` (`192.168.1.2`) y `PC-B` (`192.168.1.3`) se conectan mediante un switch a `RTR1` (`eth0: 192.168.1.1`).
- `RTR1` (`eth1: 205.20.0.29`) se conecta a `Internet`.
- Del otro lado, un segundo router (`eth1: 129.0.102.2`, `eth0: 190.50.10.1`) conecta mediante un switch a `SRV-A` (`eth0: 190.50.10.63`) y `SRV-B` (`eth0: 190.50.10.81`).

**PC-A (`ss`)**

| Local Address:Port | Peer Address:Port |
|---|---|
| 192.168.1.2:49273 | __________________ |
| __________________ | 190.50.10.63:25 |
| 192.168.1.2:_____ | 190.50.10.81:8080 |

**PC-B (`ss`)**

| Local Address:Port | Peer Address:Port |
|---|---|
| 192.168.1.3:52734 | __________________ |
| 192.168.1.3:39275 | __________________ |

**RTR-1 (Tabla de NAT)**

| Lado LAN | Lado WAN |
|---|---|
| 192.168.1.2:49273 | 205.20.0.29:25192 |
| 192.168.1.2:51238 | __________________ |
| 192.168.1.3:52734 | 205.20.0.29:51091 |
| 192.168.1.2:37484 | 205.20.0.29:41823 |
| 192.168.1.3:39275 | 205.20.0.29:9123 |

**SRV-A (`ss`)**

| Local Address:Port | Peer Address:Port |
|---|---|
| 190.50.10.63:80 | 205.20.0.29:25192 |
| 190.50.10.63:25 | 205.20.0.29:41823 |

**SRV-B (`ss`)**

| Local Address:Port | Peer Address:Port |
|---|---|
| 190.50.10.81:8080 | 205.20.0.29:16345 |
| 190.50.10.81:8081 | 205.20.0.29:51091 |
| 190.50.10.81:8080 | 205.20.0.29:9123 |

- **b. En base a lo anterior, responda:**
  - i. ¿Cuántas conexiones establecidas hay y entre qué dispositivos?
  - ii. ¿Quién inició cada una de las conexiones? ¿Podrían haberse iniciado en sentido inverso? ¿Por qué? Investigue qué es port forwarding y si serviría como solución en este caso.

---
### **a. Completado de las Tablas**

Para correlacionar los flujos entre los equipos internos (LAN), el router NAT (`RTR-1`) y los servidores remotos (`SRV-A` y `SRV-B`), se mapea cada tupla de transporte **`IP:Puerto`** a través de la tabla de traducción:

#### **1. Deducción de correspondencias:**

1. **Flujo 1:** `PC-A` puerto `49273` $\rightarrow$ `RTR-1` traduce `192.168.1.2:49273` a `205.20.0.29:25192`.
    - En `SRV-A`: `190.50.10.63:80` está conectado con `205.20.0.29:25192`.
    - **Faltante en PC-A:** El Peer de `192.168.1.2:49273` es **`190.50.10.63:80`**.
2. **Flujo 2:** En `SRV-A` figura `190.50.10.63:25` conectado con `205.20.0.29:41823`.
    - En `RTR-1`: `205.20.0.29:41823` corresponde en la LAN a `192.168.1.2:37484`.
    - **Faltante en PC-A:** La dirección local que conecta con `190.50.10.63:25` es **`192.168.1.2:37484`**.
3. **Flujo 3:** En `PC-A` figura conexión hacia `190.50.10.81:8080`.
    - En `SRV-B`: `190.50.10.81:8080` conecta con `205.20.0.29:16345`.
    - En `RTR-1`: La entrada `192.168.1.2:51238` tiene su lado WAN vacío.
    - **Faltante en RTR-1:** Lado WAN es **`205.20.0.29:16345`**.
    - **Faltante en PC-A:** El puerto local correspondiente es **`51238`** (`192.168.1.2:51238`).
4. **Flujo 4:** En `PC-B` figura `192.168.1.3:52734`.
    - En `RTR-1`: `192.168.1.3:52734` se traduce a `205.20.0.29:51091`.
    - En `SRV-B`: `205.20.0.29:51091` está conectado al puerto local `190.50.10.81:8081`.
    - **Faltante en PC-B:** El Peer de `192.168.1.3:52734` es **`190.50.10.81:8081`**.
5. **Flujo 5:** En `PC-B` figura `192.168.1.3:39275`.
    - En `RTR-1`: `192.168.1.3:39275` se traduce a `205.20.0.29:9123`.
    - En `SRV-B`: `205.20.0.29:9123` está conectado al puerto local `190.50.10.81:8080`.
    - **Faltante en PC-B:** El Peer de `192.168.1.3:39275` es **`190.50.10.81:8080`**.

---
#### **Tablas Completas:**

- **PC-A (`ss`):**
    
    ```
    Local Address:Port          Peer Address:Port
    192.168.1.2:49273           190.50.10.63:80
    192.168.1.2:37484           190.50.10.63:25
    192.168.1.2:51238           190.50.10.81:8080
    ```
    
- **PC-B (`ss`):**
    
    ```
    Local Address:Port          Peer Address:Port
    192.168.1.3:52734           190.50.10.81:8081
    192.168.1.3:39275           190.50.10.81:8080
    ```
    
- **RTR-1 (Tabla de NAT):**
    
    ```
    Lado LAN                    Lado WAN
    192.168.1.2:49273           205.20.0.29:25192
    192.168.1.2:51238           205.20.0.29:16345
    192.168.1.3:52734           205.20.0.29:51091
    192.168.1.2:37484           205.20.0.29:41823
    192.168.1.3:39275           205.20.0.29:9123
    ```
    
- **SRV-A (`ss`):**
    
    ```
    Local Address:Port          Peer Address:Port
    190.50.10.63:80             205.20.0.29:25192
    190.50.10.63:25             205.20.0.29:41823
    ```
    
- **SRV-B (`ss`):**
    
    ```
    Local Address:Port          Peer Address:Port
    190.50.10.81:8080           205.20.0.29:16345
    190.50.10.81:8081           205.20.0.29:51091
    190.50.10.81:8080           205.20.0.29:9123
    ```
    

---
### **b. Preguntas de Análisis**

#### **i. ¿Cuántas conexiones establecidas hay y entre qué dispositivos?**

Hay **5 conexiones TCP establecidas** en total:

1. **PC-A** (`192.168.1.2:49273`) con **SRV-A** (`190.50.10.63:80` - HTTP).
2. **PC-A** (`192.168.1.2:37484`) con **SRV-A** (`190.50.10.63:25` - SMTP).
3. **PC-A** (`192.168.1.2:51238`) con **SRV-B** (`190.50.10.81:8080` - Web/HTTP alternativo).
4. **PC-B** (`192.168.1.3:52734`) con **SRV-B** (`190.50.10.81:8081`).
5. **PC-B** (`192.168.1.3:39275`) con **SRV-B** (`190.50.10.81:8080` - Web/HTTP alternativo).

---
#### **ii. ¿Quién inició cada una de las conexiones? ¿Podrían haberse iniciado en sentido inverso? Port Forwarding**

1. **¿Quién inició cada conexión?**  
    **Todas las conexiones fueron iniciadas por los clientes internos de la LAN (`PC-A` y `PC-B`) hacia los servidores remotos (`SRV-A` y `SRV-B`).**
    - **Justificación:** Los puertos locales de `PC-A` y `PC-B` son **puertos efímeros/dinámicos (puertos altos aleatorios)** (`49273`, `37484`, `51238`, `52734`, `39275`), característicos de clientes TCP. En contraste, en `SRV-A` y `SRV-B` los puertos locales son **puertos bien conocidos o registrados de servicios en escucha (_LISTEN_)** (`80` HTTP, `25` SMTP, `8080` y `8081`).
2. **¿Podrían haberse iniciado en sentido inverso? ¿Por qué?**  
    **No, no podrían haberse iniciado desde los servidores hacia las PCs.**
    - **Justificación:**
        - Las PCs tienen direcciones **IP privadas de la RFC 1918 (`192.168.1.X`)**, las cuales no son enrutables en Internet. Un servidor externo no puede dirigir un paquete IP a una dirección privada interna.
        - Además, en **NAPT dinámico**, las entradas en la tabla de traducción solo se generan reactivamente cuando un paquete sale desde la red interna hacia afuera. Si un host externo intenta enviar un datagrama TCP SYN no solicitado hacia la IP pública `205.20.0.29`, el router `RTR-1` no encuentra ninguna correspondencia previa en su tabla de estados y **descarta el paquete inmediatamente**, actuando como una barrera de seguridad unidireccional.
3. **¿Qué es _Port Forwarding_ y serviría como solución en este caso?**
    - **Definición:** _Port Forwarding_ (reenvío de puertos o DNAT estático) es una regla preconfigurada en el router NAT que establece una asignación permanente entre un puerto específico de su IP pública externa y una dirección IP privada y puerto específicos dentro de la LAN. De este modo, todo paquete entrante dirigido a ese puerto WAN es redirigido automáticamente hacia el host interno correspondiente.
    - **¿Serviría como solución?**
        - **Si la intención fuese que los servidores externos inicien conexiones hacia servicios alojados dentro de las PCs (por ejemplo, si `PC-A` alojara un servidor web o SSH propio accesible desde Internet): SÍ serviría**, ya que se configuraría en `RTR-1` una regla de desvío para que el tráfico entrante al puerto elegido sea enviado a la IP privada de `PC-A`.
        - **Para el escenario actual del ejercicio (clientes web y correo que consumen servicios remotos): NO es la solución adecuada**, ya que las conexiones cliente salientes requieren puertos efímeros dinámicos que se gestionan automáticamente mediante el NAT dinámico (NAPT / Masquerading) ya implementado.

---
## Ejercicio de repaso

![[Pasted image 20261202145605.png]]

**Diagrama de red:**
- `ISP` (`eth0: 172.16.0.1/24`) conecta `Internet` con `BORDER` (`eth1: 172.16.0.2/24`).
- `BORDER` se conecta mediante `eth2` (`10.10.10.6/30`) y `eth0` (`10.10.10.10/30`) a `RouterE` (`eth3: 10.10.10.5/30`, `eth0`) y a `RouterC` (`eth3: 10.10.10.9/30`) respectivamente.
- `RouterE` también se conecta con `RouterC` (`10.10.10.13/30`, `eth1`) y con `RouterD` (`10.10.10.1/30`, `eth2`).
- `RouterC` (`eth2`, `eth0`) conecta la **Red C** (14 hosts) mediante `Switch3`, hacia `MailServer` y `WebServer1`.
- `RouterD` (`eth1`) conecta la **Red D** (16 hosts) mediante `Switch4`, hacia `WebServer2` y `DNSResolver`.
- `RouterE` (`eth0`) conecta mediante `Switch5` a `RouterB` (`eth1`/`eth0`) y `RouterA` (`eth2`).
- `RouterB` (`eth0`) conecta la **Red B** (70 hosts) mediante `Switch2`, hacia `PC-E`.
- `RouterA` (`eth2`, `eth0`) conecta la **Red A** (100 hosts) mediante `Switch1` y `Hub1`, hacia `PC-A`, `PC-B`, `PC-C` y `PC-D`.

## 12. Asigne las redes que faltan utilizando los siguientes bloques y las consideraciones debajo:

| | | | |
|---|---|---|---|
| 226.10.20.128/27 | 200.30.55.64/26 | 127.0.0.0/24 | 192.168.10.0/29 |
| 224.10.0.128/27 | 224.10.0.64/26 | 192.168.10.0/24 | 10.10.10.0/27 |

- Red C y la Red D deben ser públicas.
- Los enlaces entre routers deben utilizar redes privadas.
- Se debe desperdiciar la menor cantidad de IP posibles.
- Si va a utilizar un bloque para dividir en subredes, asignar primero la red con más cantidad de hosts y luego las que tienen menos.
- Las redes elegidas deben ser válidas.

---
## 13. Asigne IP a todas las interfaces de las redes listadas a continuación. Nota: Los routers deben tener asignadas las primeras IP de la red. Para enlaces entre routers, asignar en el siguiente orden: RouterA, RouterB, RouterC, RouterD y RouterE.
- Red A, Red B, Red C y Red D.
- Red entre RouterA-RouterB-RouterE.
- Red entre RouterC-RouterD.

---
## 14. Realice las tablas de rutas de RouterE y BORDER considerando:
- Siempre se deberá tomar la ruta más corta.
- Sumarizar siempre que sea posible.
- El tráfico de Internet a la Red D y viceversa debe atravesar el RouterC.
- Todos los hosts deben poder conectarse entre sí y a Internet.

---
## Aclaración importante
En CORE no se guardan los cambios realizados en una topología al detenerla. Por ello, es deseable completar todo el ejercicio una vez empezado, para no tener que volver a configurar todo. Alternativamente se puede utilizar el script que se encuentra en este repositorio [https://github.com/RYSAEI/SaveRestoreScripts](https://github.com/RYSAEI/SaveRestoreScripts) para forzar que se guarden los cambios.

---
## 15. Utilizando la máquina virtual, se configurará ruteo estático en la red que se muestra en el siguiente gráfico:

![[Pasted image 20261202145542.png]]

**Diagrama de red:**
- `n1` (`eth0: 10.0.0.1/24` hacia `n6: 10.0.0.10/24`; `eth1: 10.0.1.2/24` hacia `n2`; `eth2: 10.0.2.1/24` hacia `n3`).
- `n2` (`eth0: 10.0.3.1/24` hacia `n1`; `eth1: 10.0.0.1/24`... interconectado con `n3`; `eth2: 10.0.4.1/24` hacia `n4`).
- `n3` (`eth0: 10.0.2.2/24` hacia `n1`; `eth1: 10.0.3.2/24` hacia `n2`; `eth2: 10.0.5.1/24` hacia `n5`).
- `n4` conecta, mediante `eth0`/`eth1`/`eth2`/`eth3`, a los hosts `n7` (`10.0.4.22/24`), `n8` (`10.0.4.21/24`) y `n9` (`10.0.4.20/24`).
- `n5` conecta, mediante `eth0`/`eth1`/`eth2`/`e3`, a los hosts `n10` (`10.0.5.20/24`), `n11` (`10.0.5.21/24`) y `n12` (`10.0.5.22/24`).

- **a. Antes de empezar el ejercicio ejecute en una terminal el siguiente comando:**
  ```
  $ sudo iptables -P FORWARD ACCEPT
  ```
- **b. Inicie la herramienta CORE y abra el archivo `1-ruteo-estatico.imn`.**
- **c. Inicie la virtualización de la topología.**
- **d. Analice las tablas de ruteo de las diferentes PCs y de los routers. ¿Qué observa? ¿Puede explicar por qué?**
- **e. Configure las direcciones IP de las interfaces según lo que muestra el gráfico (para entrar a configurar cada equipo ya sea una PC o un router debe hacer doble click sobre el mismo, lo cual abre una terminal de comandos). Por ejemplo:**
  - En la PC `n6` debe configurar la interfaz `eth0` con la IP `10.0.0.10`.
  - En el Router `n1` debe configurar la `eth0` con la IP `10.0.0.1`, la `eth1` con la IP `10.0.1.2` y la `eth2` con la `10.0.2.1`.
- **f. Analice las tablas de ruteo de las diferentes PCs y de los routers. ¿Qué observa? ¿Puede explicar por qué?**
- **g. Compruebe conectividad. Para ello, tome por ejemplo la PC `n7` y haga un ping a cada una de las diferentes IPs que configuró. ¿Qué ocurre y por qué?**
- **h. Configure una ruta por defecto en todas las computadoras y analice los cambios en las tablas de ruteo.**
- **i. Compruebe conectividad repitiendo el mismo procedimiento que realizó anteriormente. ¿Qué ocurre y por qué?**
- **j. Función de ruteo: un dispositivo que actúe como router requiere tener habilitado el encaminamiento de paquetes entre sus interfaces.**
  - Verificar `IP_FORWARD`, en los routers y las PCs, obteniendo la configuración con:
    ```
    $ cat /proc/sys/net/ipv4/ip_forward
    ```
    El valor `0` indica funcionalidad desactivada (esto es correcto para las PCs). `1` indica que está habilitado (esto es requerido para los routers).
- **k. Configure en los routers rutas estáticas a cada una de las redes de la topología (no utilice rutas por defecto).**
- **l. Compruebe conectividad entre todos los dispositivos de la red. Si algún dispositivo no puede comunicarse con otro revise las tablas de ruteo y solucione los inconvenientes hasta que la conectividad sea completa.**
- **m. Modifique ahora las tablas de ruteo de los routers, eliminando todas las rutas configuradas hasta el momento y vuelva a configurarlas en base al siguiente criterio.**
  - Router `n1` envía todo el tráfico desconocido a Router `n2`.
  - Router `n2` envía todo el tráfico desconocido a Router `n3`.
  - Router `n3` envía todo el tráfico desconocido a Router `n1`.
- **n. Compruebe conectividad entre todos los dispositivos de la red. Si algún dispositivo no puede comunicarse con otro revise las tablas de ruteo y solucione los inconvenientes hasta que la conectividad sea completa.**
- **o. En base a las dos configuraciones de las tablas de ruteo anteriores, responda:**
  - ¿Cuál opción le resultó más sencilla y por qué?
  - Considerando el tamaño de las tablas de ruteo en cada situación, ¿cuál de las dos opciones le parece más conveniente y por qué?
  - ¿Puede pensar en algún caso donde la segunda opción sea la única posible?
  - Suponga que realiza un ping a un host que tiene la IP `190.50.12.34`. ¿Qué ocurrirá en cada caso? ¿Cuál le parece mejor?
