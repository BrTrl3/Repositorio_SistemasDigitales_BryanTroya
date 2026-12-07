# Semana 6: Interfaces de comunicación serial UART, I2C y SPI
 
Sistemas Digitales · Unidad 2
Bryan Gustavo Troya Velez · Computación UNL
 
**Objetivo:** explicar cómo UART, I2C y SPI transportan bits entre el ESP32 y otros dispositivos, y elegir la interfaz adecuada para cada caso.
 
**Contenido**
1. [Fundamentos](#1-fundamentos)
2. [UART](#2-uart)
3. [I2C](#3-i2c)
4. [SPI](#4-spi)
5. [Comparación final](#5-comparación-final)
 
---
 
## Activación
 
Desde la semana 1 usamos una interfaz serial sin darnos cuenta:
 
```cpp
Serial.begin(115200);
Serial.println("Hola");
```
 
Preguntas del inicio de clase:
- ¿Qué significa el 115200? → la velocidad en baudios
- ¿Por qué salen símbolos raros si el Monitor Serie está en 9600? → porque los dos lados no tienen la misma velocidad
- ¿Por cuántos cables viaja "Hola" hasta la PC? → por uno solo en cada sentido (TX y RX)
 
El ESP32 necesita hablar con muchas cosas: la PC y otro ESP32 (UART), la LCD y sensores (I2C), la tarjeta SD y la memoria flash (SPI). Como tiene **pocos pines libres**, casi todo se hace en **serie**.
 
---
 
## 1. Fundamentos
 
### Bit, byte y niveles de voltaje
- **Bit**: un 0 o un 1, como un foco apagado o encendido
- **Byte**: 8 bits juntos. Cada letra se guarda como un byte
- **Nivel alto/bajo**: en el ESP32, 3,3 V = 1 y 0 V = 0
 
La letra **"A" = 65 = `0100 0001`**
- **b7** es el bit más significativo (**MSB**)
- **b0** es el bit menos significativo (**LSB**)
 
### GND común
- GND es el punto de 0 V, la referencia desde donde se mide todo voltaje
- Dos placas que se comunican **deben unir sus GND**
- Sin GND común, "3,3 V" no significa lo mismo para las dos placas
 
Es como medir la altura de dos personas: hay que hacerlo desde el mismo piso.
 
### Paralela vs serial
| Paralela | Serial |
|---|---|
| 8 bits a la vez | 1 bit detrás de otro |
| 8 cables | 1 cable |
| Muchos pines | Pocos pines |
 
### Protocolo y trama
- **Protocolo**: las reglas que los dos lados acuerdan (qué cables, qué velocidad, en qué orden van los bits)
- **Trama**: el paquete completo que viaja por el cable → `Control | DATOS | Control`
 
Es como una carta: los datos van dentro y el sobre (remitente, sello) es el control.
 
### Transmisor, receptor y buffer
- **TX** (transmisor): el que envía → "la boca"
- **RX** (receptor): el que recibe → "el oído"
- **Buffer**: memoria pequeña donde esperan los bytes que llegaron hasta que el programa los lea → "el buzón"
 
### Síncrono vs asíncrono
- **Síncrono**: hay un cable de reloj y cada tic marca cuándo leer un bit. Como una orquesta con director. Ej: **I2C y SPI**
- **Asíncrono**: no hay cable de reloj, los dos lados acuerdan la velocidad antes de empezar. Como dos músicos que acordaron el mismo ritmo. Ej: **UART**
 
### Baudios y tiempo de bit
**Baudios** = bits por segundo que viajan por el cable (9600 baudios = 9600 bits cada segundo).
 
**Tiempo de bit = 1 / baudios**
- 9600 baudios → cada bit dura **104 µs**
- 115200 baudios → cada bit dura **8,7 µs**
 
> En el cuaderno puse "bytes por segundo" pero los baudios son **bits** por segundo.
 
### ¿Quién habla y cuándo?
| Modo | Cómo es | Ejemplo |
|---|---|---|
| Simplex | Un solo sentido | Radio comercial |
| Half-duplex | Los dos sentidos pero por turnos | Walkie-talkie, **I2C** |
| Full-duplex | Los dos sentidos a la vez | Llamada telefónica, **UART y SPI** |
 
### Punto a punto, bus y direcciones
- **Punto a punto**: solo dos dispositivos (A ↔ B)
- **Bus**: varios dispositivos colgados de los mismos cables
- **Maestro**: inicia y dirige la comunicación
- **Esclavo** (o periférico): responde solo cuando le hablan
- **Dirección**: el número que identifica a cada esclavo en el bus
 
Como el profesor que llama a los estudiantes por número de lista.
 
### Las tres interfaces de un vistazo
| | UART | I2C | SPI |
|---|---|---|---|
| Cables (sin GND) | 2: TX y RX | 2: SDA y SCL | 4: SCK, MOSI, MISO y CS |
| ¿Reloj? | No (asíncrono) | Sí (síncrono) | Sí (síncrono) |
| Dispositivos | 2 (punto a punto) | Muchos, por dirección | Muchos, un CS por cada uno |
| Sentido | Full-duplex | Half-duplex | Full-duplex |
| Velocidad típica | 9600 a 115200 bps | 100 o 400 kHz | Varios MHz |
| Ejemplo en el curso | Monitor Serie | LCD con adaptador | Memoria flash del ESP32 |
 
---
 
## 2. UART
 
*Universal Asynchronous Receiver-Transmitter* (receptor-transmisor asíncrono universal). Es la que ya usamos con el Monitor Serie.
 
### La idea: comunicarse con una linterna
1. **Acuerdan el ritmo**: cada destello dura 1 segundo → eso son los baudios
2. **Reposo = encendida**: si no hay mensaje la linterna se queda encendida (1)
3. **Apagar = ¡atención!**: un apagón avisa que empieza el mensaje, y desde ahí el receptor cuenta los segundos
 
### La trama 8N1
**8N1** = **8** bits de datos, **N**o hay bit de paridad, **1** bit de parada.
 
Así viaja la letra "A":
 
| Reposo | Inicio | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 | Parada | Reposo |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 |
 
### Primero sale el LSB
| Posición | b7 | b6 | b5 | b4 | b3 | b2 | b1 | b0 |
|---|---|---|---|---|---|---|---|---|
| "A" | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
 
Orden de envío: **b0, b1, b2 ... b7** (sale primero el bit menos significativo y al último el más significativo).
 
Ningún bit cambia de valor, solo el orden. Es como leer 2026 de derecha a izquierda: 6, 2, 0, 2.
 
### Cada byte ocupa 10 bits en el cable
**1 inicio + 8 datos + 1 parada = 10 bits**
 
El reposo no es un bit, es el cable quieto en 1 cuando no se envía nada.
 
A 9600 baudios cada bit dura 104 µs → un byte ocupa **≈ 1,04 ms**.
 
### Las cuentas de UART
**bytes por segundo = baudios ÷ 10** (porque en 8N1 cada byte son 10 bits)
 
| Baudios | Tiempo de bit | Bytes por segundo |
|---|---|---|
| 9600 | 104 µs | 960 |
| 115200 | 8,7 µs | 11520 |
 
### ¿Cómo lee sin reloj? Muestrea en el centro
1. Detecta la bajada del bit de inicio
2. Espera **medio bit** para quedar en el centro
3. Desde ahí lee un bit cada tiempo de bit
 
Si las velocidades no coinciden, las muestras caen en bits equivocados y salen caracteres basura (⸮⸮⸮). Igual funciona aunque los relojes difieran un poco (≈ 2-3 %).
 
### Conexión física: TX y RX se cruzan
```
ESP32 A        ESP32 B
  TX  -------->  RX
  RX  <--------  TX
  GND ---------- GND
```
- El TX de uno va al RX del otro: la boca con el oído (**conexión cruzada**)
- **GND común obligatorio**
- Los dos configurados a la misma velocidad
 
### Cuidado con los voltajes
- **ESP32: 3,3 V**. Un voltaje mayor puede dañar los pines
- **Arduino UNO: 5 V**. Su TX entrega 5 V, así que hacia el RX del ESP32 hace falta un divisor de voltaje o un conversor de nivel
- **RS-232: ±3 a ±15 V**. Usa la misma trama pero con otros voltajes y lógica invertida. **Nunca se conecta directo al ESP32**
 
Sostenibilidad: una placa quemada por un error de voltaje se convierte en basura electrónica (e-waste).
 
### Los 3 UART del ESP32
| UART | En Arduino | Pines | Uso |
|---|---|---|---|
| UART0 | `Serial` | GPIO1 (TX) y GPIO3 (RX) | Monitor Serie y carga del programa. No se usan para otra cosa |
| UART1 | `Serial1` | Se indican al iniciar | Sus pines por defecto (GPIO9 y 10) son de la memoria flash, por eso siempre se indican los pines |
| UART2 | `Serial2` | GPIO16 (RX2) y GPIO17 (TX2) | Libre, el más cómodo para las prácticas |
 
**Periférico UART**: un bloque de hardware dentro del chip que arma la trama, cuenta el tiempo de bit y guarda los bytes en el buffer, **sin ocupar a la CPU**.
 
### USB no es UART
```
PC --USB--> Chip CP2102 o CH340 --UART0 (GPIO1 y 3)--> ESP32
                  (en la misma placa DevKit)
```
- Del lado de la placa, el Monitor Serie es UART
- Entre la placa y la PC viaja por USB, que es otro protocolo mucho más complejo
- El chip conversor (**CP2102** o **CH340**) traduce entre los dos
 
---
 
## 3. I2C
 
*Inter-Integrated Circuit*, se pronuncia "i-cuadrado-c" o "i-dos-c". Dos cables para muchos dispositivos.
 
### La idea: un aula con número de lista
1. **Marca el ritmo**: el profesor (maestro) lleva el metrónomo, el reloj lo genera siempre él
2. **Llama por número**: antes de hablar dice el número de lista (la dirección, en hexadecimal) y solo ese estudiante responde
3. **Asiente "recibido"**: después de cada byte, el que escucha confirma que lo recibió → eso es el **ACK**
 
### SDA y SCL
- **SDA**: datos
- **SCL**: reloj
 
Todos los dispositivos se cuelgan de los mismos dos cables (un bus), más el GND común. Ej: ESP32 (maestro) con la LCD (0x27), un sensor (0x76) y un reloj RTC (0x68).
 
### Drenaje abierto y resistencia pull-up
- **Drenaje abierto**: ningún dispositivo empuja el cable a 3,3 V, solo puede **bajarlo a 0 V o soltarlo**
- La **resistencia pull-up** (de 4,7 a 10 kΩ) sube el cable cuando todos lo sueltan
- Si dos lo bajan a la vez no pasa nada, no hay cortocircuito
 
Es como una puerta con resorte: cualquiera puede cerrarla, pero solo el resorte la abre.
 
### Una conversación I2C paso a paso
```
START | Dirección (7 bits) + R/W | ACK | Dato (8 bits) | ACK | STOP
```
1. **START**: el maestro avisa "empiezo a hablar"
2. **Dirección + R/W**: a quién le habla, y si va a **escribir (0)** o **leer (1)**
3. **ACK**: el esclavo baja SDA → "aquí estoy"
4. **Dato**: 8 bits, empezando por el **MSB**
5. **ACK**: quien recibe confirma
6. **STOP**: el maestro avisa "terminé"
 
### La regla de oro del reloj
- **SDA solo cambia mientras SCL está en bajo (0)**
- **SDA se lee mientras SCL está en alto (1)**
- START y STOP son la excepción: SDA cambia con SCL en alto. Por eso nadie los confunde con datos
 
### ACK y NACK
- **ACK**: en el 9.º tic, quien recibe baja SDA a 0 → "recibido, aquí estoy"
- **NACK**: nadie baja SDA y la pull-up la deja en 1 → "nadie respondió" o "ya no quiero más datos"
 
Por eso **cada byte ocupa 9 bits** en el cable: 8 de datos + 1 de ACK.
 
### Direcciones y velocidades
- 7 bits = 128 combinaciones, algunas reservadas → **≈ 112 direcciones útiles**
- **100 kHz**: modo estándar, suficiente para la LCD
- **400 kHz**: modo rápido
- Las direcciones se escriben en hexadecimal. El adaptador de la LCD suele ser **0x27** (PCF8574) o **0x3F** (PCF8574A)
- Dos dispositivos con la misma dirección en un bus chocan. Muchos módulos traen puentes de soldadura (A0, A1, A2) para cambiarla
 
### UART vs I2C
| | UART | I2C |
|---|---|---|
| Orden de los bits | LSB primero | MSB primero |
| Control por byte | Bits de inicio y parada | ACK (más START y STOP por conversación) |
| Bits por byte en el cable | 10 | 9 (8 + ACK) |
| Cómo elige el destino | No elige, solo hay dos | Por la dirección |
| ¿Confirma recepción? | No | Sí (ACK) |
| Cables | Se cruzan: TX → RX | No se cruzan: SDA con SDA, SCL con SCL |
 
### La LCD por dentro: de serial a paralelo
```
ESP32 --2 cables (I2C)--> PCF8574 --8 pines en paralelo--> HD44780 (LCD)
```
- El controlador de la LCD no habla I2C, necesita de 6 a 8 cables en paralelo
- El PCF8574 recibe un byte por I2C y pone sus 8 bits en 8 pines de salida
- El potenciómetro azul del adaptador ajusta el **contraste**, no la comunicación
 
### I2C en el ESP32
- Pines por defecto (DevKit V1): **SDA = GPIO21**, **SCL = GPIO22**
- Tiene 2 controladores I2C de hardware
- En Arduino se usa el objeto `Wire` (viene incluido en el core del ESP32)
- Los pines se pueden cambiar al iniciar el bus
- Solo para distancias cortas: cada dispositivo y cada centímetro de cable suman capacitancia, y el estándar admite hasta 400 pF
 
---
 
## 4. SPI
 
*Serial Peripheral Interface* (interfaz serial de periféricos). Velocidad con cuatro cables.
 
### La idea: tocar el hombro e intercambiar
1. **Tocar el hombro (CS)**: cada esclavo tiene su propio cable. Cuando el maestro lo baja a 0 V le dice "te hablo a ti", y los demás ignoran todo
2. **Pasarse pelotas al ritmo**: con cada tic del reloj, maestro y esclavo lanzan un bit y atrapan el del otro. Siempre hablan los dos a la vez
 
Sin números de lista y sin "recibido": solo selección por cable e intercambio continuo.
 
### Los cuatro cables
| Cable | Nombre | Sentido | Función |
|---|---|---|---|
| SCK | Serial Clock | Maestro → esclavo | El reloj, solo lo genera el maestro |
| MOSI | Master Out, Slave In | Maestro → esclavo | Los datos que van |
| MISO | Master In, Slave Out | Esclavo → maestro | Los datos que vuelven |
| CS (o SS) | Chip Select | Maestro → un esclavo | "Te hablo a ti". Se activa en bajo (0 V) |
 
En hojas de datos nuevas aparecen como **COPI** y **CIPO** (Controller / Peripheral), significan lo mismo que MOSI y MISO.
 
### Varios esclavos: un CS para cada uno
```
              +--SCK, MOSI, MISO (compartidos)--+
ESP32 --------+--> Tarjeta SD     (CS1)
(maestro)     +--> Pantalla TFT   (CS2)
              +--> Memoria        (CS3)
```
3 esclavos → 3 cables compartidos + 3 CS = **6 cables** (más GND). Ese es el precio de SPI: muchos pines.
 
### Por dentro: dos registros en anillo
El maestro y el esclavo tienen cada uno un **registro de desplazamiento**: una fila de 8 casillas donde, en cada tic, todos los bits avanzan un lugar. Los dos registros están unidos en anillo por MOSI y MISO.
 
Después de 8 tics, **los dos registros intercambiaron su contenido**.
 
### Consecuencias del intercambio
1. **Full-duplex real**: siempre se envía y se recibe al mismo tiempo, en cada tic
2. **Para leer hay que enviar**: si el maestro solo quiere leer, manda un byte de relleno (0x00 o 0xFF) para generar los tics
3. **MSB primero**: es lo normal en SPI, aunque se puede configurar
 
No tiene bits de inicio ni de parada: el byte empieza cuando **CS baja** y termina cuando **CS sube**.
 
### Los 4 modos de SPI
- **CPOL**: nivel del reloj en reposo (0 o 1)
- **CPHA**: en qué flanco se lee el bit (1.º o 2.º)
- **Flanco**: el instante en que la señal cambia (subida 0→1, bajada 1→0)
 
| Modo | CPOL | CPHA | Nota |
|---|---|---|---|
| 0 | 0 | 0 | El más común, usarlo si no se sabe |
| 1 | 0 | 1 | |
| 2 | 1 | 0 | |
| 3 | 1 | 1 | Algunas tarjetas SD y sensores |
 
El modo correcto lo dice la hoja de datos del esclavo. Si no coincide salen datos corridos o basura.
 
### Lo que SPI no tiene y lo que gana
**No tiene:**
- ✕ Direcciones → elige con el cable CS
- ✕ ACK → no sabe si el esclavo existe ni si recibió
- ✕ Inicio y parada → el encuadre lo da CS
 
**Gana:** velocidad de **decenas de MHz**, frente a los 100-400 kHz de I2C. Por eso se usa en memorias, tarjetas SD y pantallas a color, donde se mueven muchos datos.
 
### SPI en el ESP32
| Periférico | Uso |
|---|---|
| SPI0 y SPI1 | Ocupados por la memoria flash (GPIO6 al 11), por eso esos pines están prohibidos |
| SPI2 (HSPI) | Libre |
| SPI3 (VSPI) | Libre, es el que usa por defecto el objeto `SPI` de Arduino |
 
Pines por defecto de VSPI en el DevKit V1:
 
| SCK | MISO | MOSI | CS |
|---|---|---|---|
| GPIO18 | GPIO19 | GPIO23 | GPIO5 |
 
En SPI **los cables no se cruzan**: MOSI va con MOSI y MISO con MISO.
 
---
 
## 5. Comparación final
 
| | UART | I2C | SPI |
|---|---|---|---|
| Cables (sin GND) | 2 | 2 | 3 + 1 CS por esclavo |
| Reloj | No | Sí | Sí |
| Sentido | Full-duplex | Half-duplex | Full-duplex |
| Elige el destino | Punto a punto | Dirección de 7 bits | Cable CS |
| Confirma recepción | No | Sí (ACK) | No |
| Orden de los bits | LSB primero | MSB primero | MSB primero |
| Velocidad típica | 9600-115200 bps | 100-400 kHz | Varios MHz |
| ¿Se cruzan los cables? | Sí: TX → RX | No | No |
 
### ¿Cuál elijo?
Depende del contexto:
- **UART** → dos equipos que conversan entre sí. Ej: PC, módulo GPS, módulo GSM, otro microcontrolador
- **I2C** → muchos dispositivos lentos y pocos pines libres. Ej: sensores, LCD con adaptador, reloj RTC, EEPROM
- **SPI** → cuando se necesita velocidad. Ej: tarjeta SD, pantalla TFT a color, memoria flash, lector RFID
