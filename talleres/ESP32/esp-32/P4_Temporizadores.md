# Temporizadores

**Índice**   
- [Temporizadores](#temporizadores)
  - [Introducción](#introducción)
  - [Control de un led con temporizador](#control-de-un-led-con-temporizador)
  - [Ejercicio propuesto: Generación de PWM mediante temporizadores](#ejercicio-propuesto-generación-de-pwm-mediante-temporizadores)

## Introducción
Los temporizadores (Timers) son periféricos hardware que permiten medir intervalos de tiempo y ejecutar acciones de forma periódica sin depender de funciones como delay(). A diferencia de las esperas tradicionales, permiten que el microcontrolador continúe ejecutando otras instrucciones mientras controla el paso del tiempo.

En el ESP32, los temporizadores pueden generar interrupciones cuando se alcanza un intervalo determinado. Esto permite realizar tareas periódicas, como actualizar el estado de un LED, leer sensores o controlar motores, de forma precisa y sin bloquear el programa principal.

Los temporizadores se pueden utilizar para realizar tareas que necesitan ejecutarse a intervalos de tiempo determinados, por ejemplo:
- Control de motores: actualizar periódicamente la velocidad de los motores de un robot.
- Lectura de sensores: obtener mediciones cada cierto intervalo de tiempo.
- Control de LEDs: hacer parpadear un LED o modificar su brillo de forma periódica.
- Generación de señales: producir señales periódicas para controlar dispositivos.

Al igual que ocurre con las interrupciones externas, no se recomienda ejecutar funciones que requieran mucho tiempo dentro de la rutina de atención del temporizador. Esto es especialmente importante cuando el temporizador genera interrupciones con mucha frecuencia, ya que podría impedir que el programa atienda correctamente otras tareas e interrupciones.

## Control de un led con temporizador
En este ejercicio se utilizará un temporizador hardware para modificar periódicamente el brillo de un LED mediante PWM. El brillo irá cambiando siguiendo una secuencia de tres valores: 0, 30 y 255.

Además, se permitirá al usuario introducir un número entero a través del monitor serie para modificar el intervalo de tiempo entre cada cambio de brillo. El programa mostrará también por el puerto serie el instante en el que se ejecuta cada actualización.

De esta forma, se podrá comprobar cómo configurar y reprogramar un temporizador hardware durante la ejecución del programa, mientras el resto de instrucciones continúan ejecutándose.

<details>
<summary>Ver código</summary>

```
// pines
const int led = 2;

// Variable del temporizador
hw_timer_t *temporizador = NULL;

bool bandera = false;

// Variable de PWM
const int frecuencia = 5000;
const int resolucion = 8;

// Auxiliares
int brillo[] = {0, 30, 255};
int indice = 0;

void interrupcionTemporizador() {
  bandera = true;

  // Siguiente brillo del array
  indice++;
  if (indice >= 3) {
    indice = 0;
  }
}

void setup() {
  // Configuración del puerto serie
  Serial.begin(115200);

  // Configuración del LED y del PWM
  ledcAttach(led, frecuencia, resolucion);

  // Configuración del temporizador
  temporizador = timerBegin(1000000); // Configurar frecuencia del temporizador
  timerAttachInterrupt(temporizador, &interrupcionTemporizador); // Asociar una función al temporizador
  timerAlarm(temporizador, 1000000, true, 0); // Configurar el número de pulsos del timer para una interrupción
}

void loop() {
  // Entrada por teclado
  if (Serial.available()) {
    int tiempo = Serial.parseInt(); // Lectura del valor de entrada

    // Si el valor es válido, se actualiza el tiempo de ejecución dle temporizador
    if (tiempo > 0) {
      timerAlarm(temporizador, tiempo * 1000, true, 0);
      Serial.println("Nuevo intervalo: " + String(tiempo) + " ms");
    }
  }

  // Ejecución de las acciones del temporizador
  if (bandera) {
    bandera = false;

    // Actualización del brillo
    ledcWrite(led, brillo[indice]);
    Serial.print("Tiempo de ejecución: ");
    Serial.println(millis());
  }
}
```
</details>

&nbsp;

<details>
<summary>Ver esquema .json</summary>

```
{
  "version": 1,
  "author": "Anonymous maker",
  "editor": "wokwi",
  "parts": [
    { "type": "board-esp32-devkit-c-v4", "id": "esp", "top": 0, "left": 0, "attrs": {} },
    {
      "type": "wokwi-led",
      "id": "led1",
      "top": -13.2,
      "left": 128.6,
      "attrs": { "color": "red" }
    },
    {
      "type": "wokwi-resistor",
      "id": "r1",
      "top": 99.95,
      "left": 124.8,
      "rotate": 90,
      "attrs": { "value": "1000" }
    }
  ],
  "connections": [
    [ "esp:TX", "$serialMonitor:RX", "", [] ],
    [ "esp:RX", "$serialMonitor:TX", "", [] ],
    [ "esp:GND.2", "led1:C", "black", [ "v0" ] ],
    [ "esp:2", "r1:2", "red", [ "h0" ] ],
    [ "r1:1", "led1:A", "green", [ "h0" ] ]
  ],
  "dependencies": {}
}
```
</details>

&nbsp;

![ESP32_temporizador_led](/talleres/ESP32/gif/wokwi_esp32_temporizador_led.gif)

Para utilizar temporizadores hardware en el ESP32, primero debemos declarar una variable que permita almacenar la referencia al temporizador y después configurarlo para establecer su frecuencia y asociarlo a una función que se ejecutará cuando se produzca la interrupción.

Para ello utilizaremos las siguientes instrucciones:

```
hw_timer_t *temporizador = NULL;

temporizador = timerBegin(1000000);
timerAttachInterrupt(temporizador, &interrupcionTemporizador);
timerAlarm(temporizador, 1000000, true, 0);
```

- `hw_timer_t *temporizador = NULL;`: declara un puntero al temporizador hardware. Inicialmente no apunta a ningún temporizador.
- `timerBegin(1000000)`: inicializa el temporizador con una frecuencia de 1 MHz. Esto significa que cada pulso del temporizador equivale a 1 microsegundo.
- `timerAttachInterrupt(temporizador, &interrupcionTemporizador)`: asocia la función interrupcionTemporizador() al temporizador. Esta función se ejecutará automáticamente cuando se produzca la interrupción.
- `timerAlarm(temporizador, 1000000, true, 0)`: configura la alarma del temporizador. Sus parámetros son:
  - Primer parámetro: número de pulsos que deben transcurrir antes de generar la interrupción (1.000.000 en este caso).
  - Segundo parámetro: indica si la alarma debe repetirse automáticamente (true) o ejecutarse una sola vez (false).
  - Tercer parámetro: número máximo de repeticiones. El valor 0 indica que se repetirá indefinidamente.


## Ejercicio propuesto: Generación de PWM mediante temporizadores

Utilizando un temporizador hardware del ESP32, genera una señal PWM sin utilizar las funciones específicas de PWM (`ledcAttach()` y `ledcWrite()`).

La señal debe tener un período de 1 segundo (frecuencia de 1 Hz) y controlar el brillo de un LED conectado a un pin digital. Para ello, se utilizará `digitalWrite()` para encender y apagar el LED, generando manualmente la señal PWM.

El ciclo de trabajo (duty cycle) debe comenzar en 50% y poder modificarse mediante una entrada por teclado a través del monitor serie. El usuario podrá introducir un valor entre 1 y 99 para establecer el porcentaje de tiempo que el LED permanece encendido durante cada segundo.

De esta forma, se podrá observar claramente cómo varía el tiempo de encendido del LED en función del ciclo de trabajo seleccionado. 

![ESP32_temporizador_led](/talleres/ESP32/gif/wokwi_esp32_temporizador_pwm.gif)