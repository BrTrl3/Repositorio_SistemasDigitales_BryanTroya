# Semana 5: Procesamiento digital de señales y pantallas LCD
 
**Asignatura:** Sistemas Digitales  
**Unidad 1:** Microcontroladores para sistemas embebidos  
**Tema:** Procesamiento de señales y manejo de pantallas LCD con ESP32
 
---
 
## 1. Introducción
 
Durante esta semana se estudiaron dos temas relacionados con el uso del microcontrolador ESP32. Primero, se revisó cómo se reciben y procesan las señales de un sensor, pasando de valores analógicos a datos digitales que el microcontrolador puede interpretar.
 
Después, se estudió el funcionamiento de las pantallas LCD 16x2, sus formas de conexión y cómo mostrar información utilizando el ESP32.
 
Ambos temas se relacionan con la construcción de un sistema de monitoreo de temperatura, utilizando un sensor LM35 para obtener las mediciones y una pantalla LCD para mostrar los resultados.
 
---
 
# PARTE 1. Procesamiento digital de señales
 
## 2. Señales analógicas y digitales
 
El mundo físico trabaja con señales analógicas, por ejemplo, la temperatura, la presión o la luz. Estas señales pueden cambiar continuamente y tomar diferentes valores.
 
Sin embargo, un microcontrolador como el ESP32 trabaja con datos digitales, es decir, valores numéricos que puede procesar.
 
La diferencia principal es:
 
- **Señal analógica:** puede tomar cualquier valor dentro de un rango y cambia continuamente.
- **Señal digital:** representa la información mediante valores discretos.
Para que el ESP32 pueda trabajar con una señal analógica necesita convertirla en números.
 
## 3. ¿Qué es el procesamiento digital de señales (DSP)?
 
El procesamiento digital de señales consiste en convertir una señal en una serie de números y realizar operaciones con ellos para obtener información útil.
 
En el caso de un sensor de temperatura, el proceso puede dividirse en cuatro partes:
 
1. **Convertir:** transformar la lectura del sensor a una unidad física, por ejemplo, de milivoltios a grados Celsius.
2. **Limpiar:** reducir las variaciones o el ruido de las mediciones mediante filtros.
3. **Decidir:** utilizar los valores obtenidos para tomar una acción, como encender una alarma.
4. **Mostrar o enviar:** presentar los resultados en una pantalla LCD o transmitirlos por una red.
### Cadena de funcionamiento
 
El proceso completo desde el sensor hasta obtener una respuesta es:
 
**Sensor LM35 → ADC → Código → Salida**
 
- Sensor LM35: obtiene la temperatura y entrega un voltaje.
- ADC: convierte ese voltaje en un número.
- Código: procesa los datos, realiza conversiones y toma decisiones.
- Salida: muestra la información mediante un LED, una pantalla LCD o una conexión de red.
El ADC (*Analog to Digital Converter*) es el conversor analógico-digital encargado de medir el voltaje y transformarlo en un valor numérico.
 
## 4. Muestreo
 
El muestreo consiste en tomar mediciones de una señal en intervalos de tiempo. Cada medición individual se conoce como muestra.
 
Por ejemplo, si se mide la temperatura varias veces por segundo, se obtiene una secuencia de valores que permite observar cómo cambia con el tiempo.
 
La notación utilizada para representar una muestra es `x[n]`, donde `n` indica el número de muestra.
 
### 4.1 Periodo y frecuencia de muestreo
 
Existen dos conceptos importantes:
 
- **Periodo de muestreo (Ts):** tiempo que transcurre entre dos mediciones.
- **Frecuencia de muestreo (fs):** cantidad de muestras que se toman por segundo. Se mide en Hz.
La fórmula para calcular la frecuencia es:
 
$$
fs = \frac{1}{Ts}
$$
**Ejemplo:**
 
Si el tiempo entre mediciones es de 100 milisegundos:
 
$$
Ts = 100\,ms = 0.1\,s
$$
$$
fs = \frac{1}{0.1} = 10\,Hz
$$
Esto significa que se realizan 10 mediciones por segundo.
 
### 4.2 Teorema de Nyquist
 
Este teorema indica que la frecuencia de muestreo debe ser mayor al doble de la frecuencia máxima de la señal para poder representarla correctamente.
 
$$
fs > 2 \cdot fmax
$$
Donde:
 
- `fs`: frecuencia de muestreo.
- `fmax`: frecuencia máxima presente en la señal.
**Ejemplo:**
 
Si una señal tiene una frecuencia máxima de 3 Hz, se necesita una frecuencia de muestreo superior a 6 Hz.
 
En el caso de la temperatura, sus cambios son lentos, por lo que no se necesitan demasiadas mediciones. En clase se plantea trabajar con 10 Hz para obtener varias lecturas y calcular un promedio.
 
También es importante considerar el consumo de recursos, ya que muestrear más rápido de lo necesario utiliza CPU y energía sin aportar necesariamente más información.
 
### 4.3 Aliasing
 
El aliasing ocurre cuando se toman muestras demasiado lentamente y la señal digital representa un comportamiento diferente al de la señal original.
 
Un ejemplo sencillo es cuando se observa una rueda girando en un video y parece que gira lentamente o incluso hacia atrás.
 
Esto sucede porque la cámara no captura suficientes imágenes para representar correctamente el movimiento.
 
Por eso es importante elegir una frecuencia de muestreo adecuada.
 
## 5. Cuantización
 
La cuantización consiste en aproximar cada muestra al valor o escalón más cercano que puede representar el ADC.
 
Por ejemplo, si se mide una distancia de 5.3 cm y solamente se pueden registrar números enteros, el resultado será 5 cm. La parte decimal se pierde.
 
Esta diferencia se conoce como **error de cuantización**. Como máximo, el error es de medio escalón (±½).
 
### 5.1 Resolución del ADC
 
La resolución indica cuántos valores diferentes puede representar un conversor analógico-digital.
 
Se calcula utilizando:
 
$$
\text{Valores posibles} = 2^N
$$
Donde `N` representa el número de bits.
 
| Bits | Valores posibles | Rango numérico | Ejemplo |
|---|---:|---|---|
| 3 bits | 8 | 0 a 7 | Ejemplo de clase |
| 10 bits | 1024 | 0 a 1023 | Arduino UNO |
| 12 bits | 4096 | 0 a 4095 | ESP32 |
 
Mientras más bits tenga el ADC, más pequeños serán los escalones y se podrán representar más niveles de la señal.
 
### 5.2 LSB (Least Significant Bit)
 
El LSB representa el tamaño de un escalón del conversor. Se calcula dividiendo el fondo de escala para el número de niveles.
 
$$
LSB = \frac{\text{Fondo de escala}}{2^N}
$$
**Ejemplos vistos en clase:**
 
- Arduino UNO: 5000 mV / 1024 ≈ 4.9 mV por escalón.
- ESP32: 1100 mV / 4096 ≈ 0.27 mV por escalón (atenuación de 0 dB).
### 5.3 Resolución y exactitud
 
Aunque parecen conceptos similares, no significan lo mismo:
 
- **Resolución:** indica qué tan pequeño es cada escalón que puede medir el ADC.
- **Exactitud:** indica qué tan cerca está la medición del valor real.
Por ejemplo, una balanza puede mostrar tres decimales, pero estar descalibrada. Aunque tenga mucha resolución, su medición puede ser incorrecta.
 
### 5.4 ¿Cómo funciona el ADC tipo SAR?
 
El ADC tipo SAR utiliza un método parecido a una búsqueda binaria para encontrar el valor de la señal.
 
Va realizando comparaciones para determinar qué bits deben activarse hasta obtener el número más cercano al voltaje de entrada.
 
En un ADC de 12 bits, como el del ESP32, se realizan 12 decisiones para obtener un resultado entre 0 y 4095.
 
## 6. El ADC del ESP32
 
El ESP32 dispone de dos conversores ADC: ADC1 y ADC2.
 
| Característica | ADC1 | ADC2 |
|---|---|---|
| Pines | GPIO 32 al 39 | GPIO 0, 2, 4, 12–15 y 25–27 |
| Canales | 8 | 10 |
| Uso con Wi-Fi | Funciona | No funciona con Wi-Fi encendido |
| Uso en clase | El que utilizaremos | No recomendado para esta práctica |
 
Para conectar el sensor de temperatura se utilizará el GPIO34, que pertenece al ADC1 y es un pin de solo entrada.
 
### 6.1 Voltaje de referencia y atenuación
 
El ESP32 trabaja con una alimentación de 3.3 V, pero su ADC utiliza internamente una referencia aproximada de 1.1 V.
 
Para poder medir voltajes mayores se utiliza la atenuación, que permite ampliar el rango de medición.
 
Los niveles vistos en clase son:
 
| Atenuación | Rango confiable aproximado |
|---|---|
| 0 dB | 100 a 950 mV |
| 2.5 dB | 100 a 1250 mV |
| 6 dB | 150 a 1750 mV |
| 11 dB | 150 a 3100 mV |
 
La atenuación se debe seleccionar de acuerdo con el voltaje máximo que entregará el sensor.
 
Para el LM35 en un ambiente de aula se recomienda utilizar 0 dB, porque permite medir adecuadamente temperaturas inferiores a 95 °C.
 
### 6.2 Calibración y ruido
 
El ESP32 puede obtener lecturas utilizando dos funciones:
 
- `analogRead(pin)`: devuelve el valor digital sin convertirlo a milivoltios.
- `analogReadMilliVolts(pin)`: devuelve el voltaje en milivoltios utilizando la calibración disponible del chip.
Las mediciones pueden presentar pequeñas variaciones aunque la temperatura no cambie. Esto se conoce como ruido.
 
Para reducirlo existen dos alternativas:
 
- **Hardware:** colocar un condensador cerámico de 100 nF entre la salida del sensor y GND, cerca del pin.
- **Software:** tomar varias muestras y calcular su promedio.
## 7. Sensor de temperatura LM35
 
El LM35 es un sensor que permite medir temperatura y entrega un voltaje proporcional a los grados Celsius.
 
Su característica principal es que genera 10 mV por cada grado Celsius.
 
La fórmula es:
 
$$
V = 10\,mV \cdot T
$$
Para obtener la temperatura:
 
$$
T = \frac{V(mV)}{10}
$$
**Ejemplos:**
 
| Temperatura | Voltaje de salida |
|---|---:|
| 1 °C | 10 mV |
| 2 °C | 20 mV |
| 25 °C | 250 mV |
| 100 °C | 1000 mV |
| 150 °C | 1500 mV |
 
El sensor viene ajustado de fábrica y tiene una exactitud aproximada de 0.5 °C a 25 °C.
 
### 7.1 Conexión del LM35 al ESP32
 
Para conectar el sensor se deben identificar sus tres terminales, observándolo por la cara plana:
 
| Terminal del LM35 | Conexión |
|---|---|
| +Vs | VIN (5 V) |
| Vout | GPIO34 |
| GND | GND |
 
Es importante alimentar el LM35 con 5 V, porque necesita como mínimo 4 V para funcionar correctamente. Si se alimenta con 3.3 V puede entregar lecturas erráticas.
 
También hay que tener cuidado con la orientación del sensor, porque conectarlo al revés puede provocar que se caliente.
 
Para esta práctica se recomienda utilizar una atenuación de 0 dB en el ADC.
 
## 8. Procesamiento de los datos
 
Una vez que el ESP32 obtiene los valores del sensor, es necesario procesarlos antes de mostrarlos o utilizarlos para tomar decisiones.
 
### 8.1 Escalar a unidades físicas
 
El primer paso es convertir el voltaje recibido en una temperatura expresada en grados Celsius.
 
Por ejemplo:
 
$$
213\,mV \div 10 = 21.3\,^\circ C
$$
Hay que tener cuidado con la división entera, porque puede eliminar los decimales.
 
En el código se debe utilizar un tipo de dato decimal, como `float`, para conservarlos.
 
### 8.2 Filtro de media móvil
 
La media móvil permite reducir el ruido calculando el promedio de varias mediciones recientes.
 
La fórmula es:
 
$$
y[n] = \frac{x[n]+x[n-1]+\cdots+x[n-N+1]}{N}
$$
Donde:
 
- `x`: muestras obtenidas.
- `N`: cantidad de muestras utilizadas.
- `y`: resultado del promedio.
En el ejemplo de clase se utilizan 10 muestras con una frecuencia de 10 Hz. Por lo tanto, el promedio representa aproximadamente el último segundo de mediciones.
 
### 8.3 Búfer circular
 
El búfer circular permite almacenar las últimas muestras sin tener que desplazar todos los datos cada vez que llega una nueva lectura.
 
Cuando se llena, la siguiente muestra ocupa el lugar de la más antigua y el proceso continúa desde el inicio.
 
Para actualizar el promedio se puede utilizar:
 
**Nueva suma = suma anterior - muestra más antigua + muestra nueva.**
 
Esto permite realizar el cálculo de manera más eficiente.
 
### 8.4 Retardo del filtro
 
El filtro de media móvil tiene un pequeño retardo porque necesita acumular varias muestras para reflejar completamente un cambio.
 
$$
\text{Tiempo de respuesta} = N \cdot Ts
$$
En nuestro ejemplo:
 
- N = 10 muestras.
- Ts = 0.1 segundos.
$$
10 \cdot 0.1 = 1\,s
$$
Por lo tanto, se necesita aproximadamente un segundo para completar la ventana de mediciones.
 
Un número mayor de muestras produce lecturas más estables, pero también hace que el sistema responda más lentamente.
 
### 8.5 Decisiones mediante histéresis
 
La histéresis permite evitar que una salida se encienda y apague constantemente cuando la medición está cerca de un límite.
 
Por ejemplo, si se utiliza un único umbral de 27 °C, las pequeñas variaciones pueden hacer que el LED parpadee.
 
En cambio, utilizando dos límites:
 
- El LED se enciende cuando la temperatura llega a 28 °C.
- El LED se apaga cuando la temperatura baja a 26 °C.
De esta manera se evita que pequeñas variaciones de temperatura cambien constantemente el estado de la salida.
 
---
 
# PARTE 2. Manejo de pantallas LCD 16x2
 
## 9. ¿Qué es una pantalla LCD 16x2?
 
Una pantalla LCD 16x2 permite mostrar información mediante caracteres.
 
Su nombre indica que tiene:
 
- 16 columnas.
- 2 filas.
- 32 casillas disponibles para mostrar caracteres.
Cada casilla está formada por una matriz de 5 columnas por 8 filas de puntos. Al encender diferentes puntos se pueden representar letras, números y otros caracteres.
 
## 10. Controlador HD44780
 
El HD44780 es el controlador encargado de manejar la pantalla LCD.
 
El ESP32 no necesita encender cada punto individualmente, sino que envía instrucciones y códigos de caracteres al controlador. Este se encarga de representar la información en la pantalla.
 
### 10.1 Código ASCII
 
Para representar los caracteres, el ESP32 utiliza códigos numéricos basados en ASCII.
 
Algunos ejemplos:
 
| Carácter | Código ASCII | Binario |
|---|---:|---|
| A | 65 | 0100 0001 |
| B | 66 | 0100 0010 |
| a | 97 | 0110 0001 |
| 0 | 48 | 0011 0000 |
| Espacio | 32 | 0010 0000 |
 
Es importante recordar que el carácter `'5'` tiene el código ASCII 53. No es lo mismo que el valor numérico 5.
 
### 10.2 Memorias del HD44780
 
El controlador cuenta con tres memorias principales:
 
| Memoria | Función |
|---|---|
| CGROM | Contiene las formas de las letras y caracteres que vienen de fábrica. |
| DDRAM | Almacena los códigos de los caracteres que aparecen en la pantalla. |
| CGRAM | Permite crear hasta 8 caracteres personalizados, identificados del 0 al 7. |
 
### 10.3 Posición de los caracteres
 
Para ubicar un carácter se utiliza la posición `(columna, fila)`.
 
La numeración empieza desde cero:
 
- Columnas: 0 a 15.
- Filas: 0 (superior) y 1 (inferior).
- Última posición: `(15,1)`.
 
Esto es importante al momento de programar la ubicación de los textos.
 
## 11. Conexión directa de la LCD
 
La pantalla LCD dispone de 16 pines que permiten alimentarla, controlar su funcionamiento y enviar los datos.
 
| Grupo | Pines | Función |
|---|---|---|
| Alimentación | VSS y VDD | GND y 5 V |
| Contraste | V0 | Ajustar la visibilidad mediante un potenciómetro. |
| Control | RS, R/W y E | Controlar comandos, lectura y escritura. |
| Datos | D0 a D7 | Enviar los códigos de caracteres o comandos. |
| Luz de fondo | A y K | Alimentación del LED de iluminación. |
 
### 11.1 Pines de control
 
Los pines de control más importantes son:
 
- **RS:** permite indicar si se enviará un comando o un dato.
  - RS = 0: comando, como borrar la pantalla o mover el cursor.
  - RS = 1: dato, como una letra o un número.
- **R/W:** selecciona lectura o escritura. En la conexión de clase se conecta a GND porque solamente se escribirán datos.
- **E (Enable):** funciona como una señal de habilitación. El controlador recibe la información cuando se produce el flanco de bajada de E.
### 11.2 Modo de 4 bits
 
La LCD puede trabajar utilizando 8 bits o 4 bits.
 
En el modo de 4 bits se envía un byte en dos partes, primero los cuatro bits superiores y después los cuatro inferiores.
 
Por ejemplo, la letra A tiene el código 65:
 
`0100 0001`
 
Se envía primero `0100` y después `0001`, generando un pulso en E para cada parte.
 
Esto permite ahorrar cuatro pines del ESP32.
 
En la conexión directa de clase se utilizan 6 pines GPIO: RS, E y D4-D7.
 
## 12. Módulo I2C
 
El módulo I2C permite conectar la pantalla utilizando menos cables y pines del ESP32.
 
Este módulo incorpora un expansor de entradas y salidas PCF8574, que recibe las instrucciones del ESP32 y se encarga de controlar las señales de la LCD.
 
En lugar de conectar todos los pines de control y datos directamente, se utilizan dos líneas de comunicación:
 
- **SDA:** línea por donde se transmiten los datos.
- **SCL:** línea que proporciona la señal de reloj para sincronizar la comunicación.
Una característica de I2C es que varios dispositivos pueden compartir las mismas líneas, siempre que tengan direcciones diferentes.
 
### 12.1 Dirección del módulo
 
Las direcciones más comunes vistas en clase son:
 
| Dirección | Chip |
|---|---|
| 0x27 | PCF8574T |
| 0x3F | PCF8574AT |
 
Si no se conoce la dirección del módulo, se puede utilizar un escáner I2C para detectar qué dirección está respondiendo.
 
### 12.2 Conexión I2C al ESP32
 
Para realizar la conexión se necesitan solamente cuatro cables:
 
| Módulo I2C | ESP32 |
|---|---|
| GND | GND |
| VCC | VIN (5 V) |
| SDA | GPIO21 |
| SCL | GPIO22 |
 
El módulo también dispone de un pequeño tornillo para ajustar el contraste de la pantalla.
 
### 12.3 Comparación: conexión directa e I2C
 
| Característica | Conexión directa | Módulo I2C |
|---|---|---|
| Pines GPIO | 6 | 2 |
| Cables | Aproximadamente 12 más potenciómetro | 4 |
| Contraste | Potenciómetro externo | Tornillo del módulo |
| Velocidad | Más rápida | Suficiente para mostrar texto |
| Simulación en Wokwi | Sí | Sí |
 
La conexión I2C resulta más sencilla cuando se quiere ahorrar pines y reducir la cantidad de cables.
 
## 13. Programación de la pantalla LCD
 
Para facilitar la programación se utiliza la librería **LiquidCrystal I2C**, que permite controlar la pantalla sin tener que manejar manualmente las señales RS, E y los datos.
 
La librería se puede instalar desde el Administrador de librerías del Arduino IDE buscando `LiquidCrystal I2C` (Frank de Brabander).
 
### 13.1 Funciones principales
 
| Función | Descripción |
|---|---|
| `LiquidCrystal_I2C lcd(0x27, 16, 2);` | Crea el objeto de la pantalla indicando dirección, columnas y filas. |
| `lcd.init();` | Inicializa la pantalla. |
| `lcd.backlight();` | Enciende la luz de fondo. |
| `lcd.noBacklight();` | Apaga la luz de fondo. |
| `lcd.setCursor(col, fila);` | Ubica el cursor en una posición. |
| `lcd.print("Hola");` | Muestra texto o números. |
| `lcd.clear();` | Borra el contenido de la pantalla. |
 
### 13.2 Ejemplo básico
 
Un ejemplo de cómo iniciar y mostrar información en una pantalla LCD utilizando I2C sería:
 
```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
 
// Crear la pantalla LCD
LiquidCrystal_I2C lcd(0x27, 16, 2);
 
void setup() {
    lcd.init();
    lcd.backlight();
 
    lcd.setCursor(0, 0);
    lcd.print("Hola ESP32");
 
    lcd.setCursor(0, 1);
    lcd.print("Sistemas Digitales");
}
 
void loop() {
}
```
 
En este ejemplo se inicializa la pantalla, se enciende la luz de fondo y se escriben dos mensajes, uno en cada fila.
 
**Nota:** la dirección `0x27` es un ejemplo. Se debe utilizar la dirección que tenga el módulo conectado.
 
## 14. Organización de la información en la pantalla
 
Antes de programar es importante planificar qué información se mostrará en cada fila y columna.
 
Por ejemplo, para el monitor de temperatura se puede utilizar la siguiente distribución:
 
| Fila | Información |
|---|---|
| Primera | `Temp: 21.3 C` |
| Segunda | `Alarma: NO` |
 
También es importante diferenciar entre:
 
- **Texto fijo:** se escribe una sola vez durante `setup()`, por ejemplo, las etiquetas `Temp:` y `Alarma:`.
- **Valores variables:** se actualizan durante `loop()`, como la temperatura y el estado de la alarma.
### 14.1 Evitar parpadeos y restos de caracteres
 
Hay dos problemas que pueden aparecer al actualizar la información:
 
- **Parpadeo:** ocurre cuando se utiliza `lcd.clear()` constantemente, porque la pantalla queda momentáneamente en blanco.
- **Restos de caracteres:** aparecen cuando se reemplaza un texto largo por uno más corto. Por ejemplo, si antes se mostraba `25.10` y después `9.5`, puede quedar visible `9.510`.
Para evitar estos problemas se recomienda sobrescribir solamente los valores, utilizando un ancho fijo y agregando espacios cuando sea necesario.
 
### 14.2 Caracteres personalizados
 
La pantalla también permite crear caracteres propios utilizando la memoria CGRAM.
 
Se pueden almacenar hasta 8 caracteres personalizados, con posiciones identificadas del 0 al 7.
 
Para crearlos se utiliza `createChar()` y para mostrarlos se utiliza `write()`.
 
Un ejemplo de aplicación es crear el símbolo de grados para representar la temperatura.
 
## 15. Consumo de energía
 
La luz de fondo de la LCD utiliza un LED que permanece encendido mientras está activa.
 
Para reducir el consumo de energía se puede apagar cuando no sea necesario mostrar información utilizando:
 
```cpp
lcd.noBacklight();
```
 
También se puede volver a encender mediante:
 
```cpp
lcd.backlight();
```
 
Esto ayuda a reducir el consumo y aumentar la vida útil del dispositivo.
 
---
