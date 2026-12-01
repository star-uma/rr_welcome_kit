# Esp32
Tras aprender los conceptos básicos de programación de microcontroladores con Arduino Mega, pasaremos a trabajar con el ESP32.

**Índice**   
- [Esp32](#esp32)
  - [Introducción](#introducción)
  - [PWM](#pwm)
  - [Ejercicio propuesto: perfil de brillos](#ejercicio-propuesto-perfil-de-brillos)

## Introducción
Al comenzar a trabajar con el ESP32, hay que tener en cuenta algunas diferencias respecto al Arduino Mega. Aunque `digitalWrite()` funciona de forma similar, `analogWrite()` no está disponible de la misma manera, por lo que utilizaremos el sistema PWM (Pulse Width Modulation) propio del ESP32 para controlar el brillo de los LEDs.

Los pines digitales del ESP32 trabajan a 3.3V, aunque la placa también dispone de un pin que proporciona 5V cuando la placa se alimenta con un cable USB. Este pin puede utilizarse para alimentar componentes compatibles con dicha tensión, pero no debe confundirse con las salidas digitales del microcontrolador. Por otro lado, este pin se puede utilizarse para alimentar la placa con 5V en vez de usando el cable USB.

Por último, en el ejemplo del parpadeo del LED integrado, ya no podemos asumir que LED_BUILTIN esté definido. Por ello, indicaremos manualmente el número del pin al que está conectado el LED, teniendo en cuenta que puede variar según el modelo de placa ESP32. Para ver qué funcionalidades tiene cada pin, pincha [aquí](https://www.luisllamas.es/esp32-detalles-hardware-pinout/#pinout-del-esp32).

El código para hacer que el LED interno parpadee es el siguiente.

<details>
<summary>Ver código</summary>

```
const int LED = 2;

void setup() {
  // initialize digital pin LED as an output.
  pinMode(LED, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}
```
</details>

&nbsp;

En Wokwi, el LED integrado no está representado visualmente, por lo que no es posible observar su parpadeo en el simulador. No obstante, el código funciona correctamente y puede comprobarse utilizando una placa ESP32 física.

![ESP32_parpadeo](/talleres/ESP32/gif/ESP32_blink.gif)

## PWM
El PWM (Pulse Width Modulation o modulación por ancho de pulso) es una técnica que permite controlar la potencia que recibe un componente electrónico mediante una señal digital que alterna rápidamente entre dos estados: `HIGH` (3,3V) y `LOW` (0V).

En lugar de proporcionar una tensión analógica variable, el microcontrolador genera una señal que permanece encendida durante una parte del tiempo y apagada durante el resto. Modificando la proporción entre ambos estados, podemos controlar la potencia media que recibe el componente.

Un concepto importante en el PWM es el duty cycle, el cual indica el porcentaje del timepo que la señal permanece en estado `HIGH` durante un ciclo completo.

![ESP32_parpadeo](/talleres/ESP32/images/PWM_grafica.png)

En Arduino Mega utilizábamos `analogWrite()` para controlar el brillo de los LEDs mediante un valor entre 0 y 255. Internamente, esta función genera una señal PWM cuyo ciclo de trabajo depende del valor indicado.

En el ESP32 también podemos utilizar PWM para conseguir el mismo resultado, pero disponemos de un sistema específico llamado LEDC, que permite configurar la frecuencia y la resolución de la señal. Esto nos proporciona un mayor control sobre su funcionamiento.

<details>
<summary>Ver código</summary>

```
#define LED_PIN 2
#define FREQ 5000
#define RESOLUTION 8

void setup() {
  // Configura el pin con la frecuencia y resolución especificadas
  ledcAttach(LED_PIN, FREQ, RESOLUTION);

  // Configuración del puerto serie
  Serial.begin(115200);
}

void loop() {
  // Aumenta el brillo del LED
  for (int brillo = 0; brillo <= 255; brillo++) {
    ledcWrite(LED_PIN, brillo);
    Serial.println("Brillo: " +  String(brillo));
    delay(15);
  }

  // Disminuye el brillo del LED
  for (int brillo = 255; brillo >= 0; brillo--) {
    ledcWrite(LED_PIN, brillo);
    Serial.println("Brillo: " +  String(brillo));
    delay(15);
  }
}

```
</details>

&nbsp;

![ESP32_pwm](/talleres/ESP32/gif/wokwi_esp32_ledc.gif)

La función `delay()` es muy útil durante las primeras pruebas, ya que permite introducir pausas de una forma sencilla. Sin embargo, tiene un inconveniente importante: durante su ejecución, el microcontrolador queda bloqueado y no puede continuar ejecutando el resto de instrucciones de `loop()`.

Esto puede ser un problema en un robot, que necesita estar pendiente continuamente de diferentes procesos, como leer sensores, controlar motores o comprobar si se ha recibido una orden.

Una alternativa es utilizar la función `millis()`, que devuelve el tiempo transcurrido en milisegundos desde que se inició el programa. En lugar de detener la ejecución, comprobamos si ha pasado el tiempo que queremos esperar y, cuando se cumple, ejecutamos la siguiente acción. De esta manera, el resto del programa puede seguir funcionando mientras tanto.

<details>
<summary>Ver código</summary>

```
#define LED_PIN 2
#define FREQ 5000
#define RESOLUTION 8

// definición de tiempos
unsigned long tiempo_actual = 0;  // inicio de ejecución
unsigned long tiempo_anterior = 0;
const int intervalo = 15;     // 15 milisegundos

int brillo = 0; // brillo inicial
int incremento = 1; // comenzamos incrementando 

void setup() {
  // Configura el pin con la frecuencia y resolución especificadas
  ledcAttach(LED_PIN, FREQ, RESOLUTION);

  // Configuración del puerto serie
  Serial.begin(115200);
}


void loop() {
  // Obtenemos el tiempo actual
  tiempo_actual = millis();

  // Comprobamos si han pasado 15 milisegundos
  if (tiempo_actual - tiempo_anterior >= intervalo) {
    tiempo_anterior = tiempo_actual;

    // Actualizamos el brillo
    brillo += incremento;

    // Si alcanza el brillo máximo, invertimos el sentido
    if (brillo >= 255) {
      brillo = 255;
      incremento = -1;
    }
    // Si alcanza el brillo mínimo, invertimos el sentido
    else if (brillo <= 0) {
      brillo = 0;
      incremento = 1;
    }

    // Aplicamos el nuevo brillo al LED
    ledcWrite(LED_PIN, brillo);
    Serial.println("Brillo: " +  String(brillo));
  }

  // Aquí podemos ejecutar otras tareas
}

```
</details>

&nbsp;

A diferencia del código anterior, que utilizaba `delay()` para introducir pausas y bloqueaba la ejecución, este código emplea `millis()` para controlar el tiempo mediante una comprobación periódica. Para ello, guarda el instante de la última actualización y comprueba si han transcurrido 15 milisegundos. Así, el brillo del LED se actualiza únicamente cuando se cumple ese intervalo, pero el microcontrolador puede seguir ejecutando otras instrucciones mientras tanto.

## Ejercicio propuesto: perfil de brillos

En el control de motores es habitual utilizar un perfil de velocidades para definir cómo debe variar la velocidad del motor a lo largo del tiempo. En este ejercicio haremos algo parecido, pero utilizando un LED para trabajar con un componente que tenemos más a mano: crearemos un perfil de brillos.

Programa el ESP32 para que el LED cambie automáticamente su brillo siguiendo esta secuencia:
- Durante los primeros 2 segundos, brillo de 127 (30 en wokwi).
- Entre los 2 y los 5 segundos, brillo de 200 (200 en wokwi).
- Entre los 5 y los 7 segundos, brillo de 127 (30 en wokwi).
- Entre los 7 y los 8 segundos, brillo de 25 (1 en wokwi).
- A partir de los 8 segundos, brillo de 0 (apagado).

Utiliza `millis()` para controlar el tiempo y `ledcWrite()` para modificar el brillo, evitando el uso de `delay()`.

![ESP32_perfil_brillos](/talleres/ESP32/gif/wokwi_esp32_perfil_brillos.gif)