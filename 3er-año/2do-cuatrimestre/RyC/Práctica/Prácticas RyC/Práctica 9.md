# Práctica 9
# Capa de Enlace

## 1. ¿Qué función cumple la capa de enlace? Indique qué servicios presta esta capa.

---
## 2. Compare los servicios de la capa de enlace con los de la capa de transporte.

---
## 3. Direccionamiento Ethernet:
- ¿Cómo se identifican dos máquinas en una red Ethernet?
- ¿Cómo se llaman y qué características poseen estas direcciones?
- ¿Cuál es la dirección de broadcast en la capa de enlace? ¿Qué función cumple?

---
## 4. Sobre los dispositivos de capa de enlace:
- Enumere dispositivos de capa de enlace y explique sus diferencias.
- ¿Qué es una colisión?
- ¿Qué dispositivos dividen dominios de broadcast?
- ¿Qué dispositivos dividen dominios de colisión?

---
## 5. ¿Para qué sirve el algoritmo de acceso al medio en Ethernet? ¿Es orientado a la conexión?

---
## 6. ¿Cuál es la finalidad del protocolo ARP?

---
## 7. Dado el siguiente esquema de red, responda:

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
## 8. En la siguiente topología de red indique:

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
## 9. En la siguiente topología:

**Diagrama de red:**
- `Router1` (IP `190.26.11.1/24`, MAC `7777:7777:7777` hacia la LAN; IP `200.100.11.1/30`, MAC `bbbb:bbbb:bbbb` hacia `Router2`) conecta, a través de `Switch1`, a `PC_A` (IP `190.26.11.24/24`, MAC `8888:8888:8888`) y `PC_B` (IP `190.26.11.25/24`, MAC `9999:9999:9999`).
- `Router2` (IP `200.100.11.2/30`, MAC `cccc:cccc:cccc` hacia `Router1`; IP `200.100.11.5/30`, MAC `eeee:eeee:eeee` hacia `Router3`).
- `Router3` (IP `200.100.11.6/30`, MAC `dddd:dddd:dddd` hacia `Router2`; IP `190.26.12.1/24`, MAC `4444:4444:4444` hacia la LAN) conecta, a través de `Switch2`, a `PC_C` (IP `190.26.12.65/24`, MAC `5555:5555:5555`).

Suponiendo que todas las tablas ARP están vacías, tanto de PCs como de routers. Si la PC_A le hace un ping a la PC_C, indique:
- ¿En qué dominios de broadcast hay tráfico ARP? ¿Con qué direcciones de origen y destino?
- ¿En qué dominios de broadcast hay tráfico ICMP?
  - ¿Con qué direcciones de origen y destino de capa 2?
  - ¿Con qué direcciones de origen y destino de capa 3?
- ¿Cuál es la secuencia correcta en la que se suceden los anteriores?

---
## 10. Si la PC A está en una red y se quiere comunicar con la PC B que está en otra red:
- ¿Cómo se da cuenta la PC A de esto?
- Si la tabla ARP de la PC A está vacía, ¿qué dirección MAC necesita la PC A para poder comunicarse con la PC B?
- En base a lo anterior, ¿qué dirección IP destino tiene el requerimiento ARP? ¿Es la dirección IP del default gateway o es la dirección IP de la PC B? Complete los campos:

  ```
  Trama Ethernet: (mac origen: ________________ mac destino: ________________)
  Solicitud ARP:  (mac origen: ________________ ip origen: ________________)
                  (mac destino: ________________ ip destino: ________________)
  ```

- En base a lo anterior, indique la información de capa 2 y 3 del ICMP ECHO REQUEST que la PC A le envía a la PC B cuando ejecuta un ping, en el segmento de LAN de la PC B.
