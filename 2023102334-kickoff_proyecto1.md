# Proyecto 1: remote-QR-net — Kick-Off

**Curso:** Redes (Grupo 20)  
**Docente:** Kevin Moraga García  
**Estudiantes:** Jose Mario Jiménez Vargas (2023102334)  
**Semestre:** I, 2026

---

## 1. Introducción

El proyecto consiste en construir **remote-QR-net**, una red de comunicación alternativa y anónima que reimplementa funcionalidades de varias capas del modelo OSI usando códigos QR como medio físico. La red corre encima de cualquier infraestructura TCP/IP existente y su objetivo principal es permitir comunicación (microblogging/chat) sin revelar la identidad del emisor.
Los esquemas y diagramas están apoyados por I.A. para el diseño.

El problema entonces se divide en tres bloques:

| Capa(s) OSI | Componente | Descripción corta |
|-------------|------------|-------------------|
| 1 | Dispositivo de Transmisión (QR) | Tramas de ≤128 bytes sobre códigos QR capturados por cámara |
| 2 y 3 | remote-QR-net (red mesh) | Enrutamiento anónimo hop-by-hop con circuitos virtuales |
| 7 | Aplicación anónima + clearnet | Chat/microblogging en la red + bot IRC y anuncios NNTP |

Adicionalmente hay que escribir un **RFC formal en ASCII** que documente el protocolo diseñado.

### Esquema general

```
[Nodo A] --QR/Ethernet/WiFi--> [Nodo B] --> ... --> [Nodo destino]
                                     |
                              [Gateway QR]
                                     |
                              [Nodo ciudad remota]
                                     |
                              [Servidor IRC / NNTP] --> clearnet
```

---

## 2. Ambiente de Desarrollo

**Lenguaje principal:** Python 3 (con venv por módulo)

| Herramienta | Uso |
|-------------|-----|
| Scapy | Construcción y parseo de tramas/paquetes personalizados |
| opencv-python / pyzbar + qrcode | Captura de cámara, generación y lectura de QR |
| asyncio + aiohttp | Transporte sobre TCP/IP para los canales de red |
| ircd-hybrid o ngircd | Servidor IRC |
| twisted o irc3 | Bot IRC en Python |
| inn2 o leafnode | Servidor NNTP |
| Docker + bridge de red | Simular múltiples nodos en una misma máquina |
| OBS cámara virtual | Pruebas de la capa QR sin dos dispositivos físicos frente a frente |

**Debugging:**
- Logging de cada trama enviada/recibida
- Scapy para inspeccionar paquetes en la red mesh virtual (Docker)
- Logs nativos de los servidores IRC y NNTP para la capa de aplicación

---

## 3. Control de Versiones

**Repositorio:** <https://github.com/Zenstrok/Proyecto1-Redes>

| Branch | Contenido |
|--------|-----------|
| `main` | Versión estable definitiva |
| `pruebas` | Integración de capas y componentes |
| `capa1-trama` | Protocolo de trama capa 1 |
| `capa1-adaptador` | Biblioteca DispositivoLuzAdaptador |
| `red-mesh-routing` | Enrutamiento de la red mesh |
| `directorio-nodos` | Servicio de directorio de nodos |
| `anonimato` | Mecanismo de anonimato |
| `irc-bot` | Bot IRC / puente a clearnet |
| `nntp-bridge` | Integración con servidor NNTP |
| `rfc-draft` | Redacción del RFC (en paralelo al código) |

---

## 4. Diagrama de Clases UML (inicial)

```
+---------------------+        +----------------------+
|  DispositivoLuz     |        |   Nodo               |
|  Adaptador          |<>------|   - id: MACAddress   |
|  - camara: Camera   |        |   - tabla_rutas: dict|
|  + enviar(trama)    |        |   + enviar(msg)      |
|  + recibir(): Trama |        |   + rutear(pkt)      |
+---------------------+        +----------------------+
                                        |
              +-------------------------+-------------------------+
              |                         |                         |
   +----------+-------+     +-----------+------+     +-----------+------+
   |  CircuitoVirtual |     |  DirectorioNodos |     |  BotIRC          |
   |  - id_circuito   |     |  - nodos: list   |     |  - canal: str    |
   |  + negociar()    |     |  + registrar()   |     |  + publicar(msg) |
   |  + cerrar()      |     |  + buscar()      |     +------------------+
   +------------------+     +------------------+
```

### Decisiones de diseño

- **DispositivoLuzAdaptador** encapsula todo acceso a la cámara/QR, lo que permite intercambiar el medio físico sin modificar capas superiores.
- Los **circuitos virtuales** se negocian antes de transmitir datos para evitar decisiones de enrutamiento en cada salto (similar a MPLS simplificado).
- El **anonimato** se implementa en la capa de red: ningún nodo intermedio recibe información del origen original del paquete.
- Separar `DirectorioNodos` como servicio independiente facilita que nuevos nodos se anuncien y sean descubiertos dinámicamente.