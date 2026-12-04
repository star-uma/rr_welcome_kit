# Arduino MEGA
Aunque el objetivo de este tutorial es aprender a utilizar el ESP32, comenzaremos con Arduino Mega, ya que nos permitirá introducir los conceptos básicos de programación de microcontroladores.

**Índice**   
- [Arduino MEGA](#arduino-mega)
  - [Introducción a wokwi y ejemplo en Arduino](#introducción-a-wokwi-y-ejemplo-en-arduino)
  - [Ejercicio propuesto: secuencia R-G-B](#ejercicio-propuesto-secuencia-r-g-b)
  - [Uso de analogWrite() en Arduino](#uso-de-analogwrite-en-arduino)
  - [Ejercicio propuesto: secuencia de colores](#ejercicio-propuesto-secuencia-de-colores)
   
## Introducción a wokwi y ejemplo en Arduino<a name="intro"></a>
Si no tienes una placa disponible a mano no te preocupes, todos los ejemplos se pueden realizar en un simulador de placas Arduino y ESP32 en [wokwi](https://wokwi.com/)
![Página inicial de Wokwi](/talleres/ESP32/images/wokwi.png)

Para el primer ejemplo usaremos un Arduino Mega por lo que de la imagen anterior seleccionamos la opción Arduino (Uno, Mega, Nano). Al deslizar hacia abajo nos encontraremos con lo siguiente:
![Página de Arduinos de Wokwi](/talleres/ESP32/images/wokwi_arduino.png)

Tras seleccionar Arduino Mega, debe de abrirse esta interaz: 
![Interfaz Arduino](/talleres/ESP32/images/wokwi_interfaz_arduino.png)

En la ventana de la izquierda se introduce el código. Como puedes observar, aparece ya una parte del código 

<details>
<summary>Ver código</summary>

```
void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

}
```
</details>

&nbsp;

Todo lo que escribamos dentro de `setup` se ejecutará una sola vez al iniciar el programa. Aquí es donde configuraremos algunas funciones, como veremos más adelante. Por otro lado, el código dentro de `loop` se ejecutará continuamente mientras la placa esté encendida, hasta se reinicie o se corte la alimentación de la placa.

En la ventana de la derecha veremos nuestra placa y podremos comprobar cómo afecta el código a su funcionamiento. También podemos añadir componentes, como resistencias o LEDs, pulsando el símbolo `+`.

Como primer ejemplo, vamos a encender y apagar el LED integrado en la propia placa Arduino, sin necesidad de conectar ningún componente externo.
![Ejemplo Arduino blink](/talleres/ESP32/images/wokwi_arduino_blink.png)
<details>
<summary>Ver código</summary>

```
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}
```
</details>

&nbsp;

En el `setup`, `pinMode(LED_BUILTIN, OUTPUT)` configura el pin conectado al LED integrado como salida, permitiendo controlar su estado.

En el `loop`, `digitalWrite(LED_BUILTIN, HIGH)` pone el pin a nivel alto (5 V), encendiendo el LED. A continuación, `delay(1000)` pausa la ejecución durante 1000 milisegundos, es decir, un segundo. Después, `digitalWrite(LED_BUILTIN, LOW)` pone el pin a nivel bajo (0 V), apagando el LED, y otro `delay(1000)` mantiene ese estado durante un segundo.

Como la función loop se ejecuta continuamente, el LED se enciende y se apaga de forma repetida.

![Ejemplo Arduino blink](/talleres/ESP32/gif/wokwi_arduino_blink.gif)

Si queremos mostrar información por pantalla, como cuándo se enciende o se apaga el LED, podemos utilizar el puerto serie. Para ello, debemos inicializarlo en el `setup` mediante `Serial.begin()`, indicando la velocidad de transmisión en baudios. Después, en el `loop`, podemos utilizar `Serial.println("Texto")` para mostrar los mensajes que queramos en el monitor serie. También se va a añadir el número de veces que se ha encendido.

<details>
<summary>Ver código</summary>

```
int contador = 0;

void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);

  Serial.println("Pin del correspondiente al LED:" + String(LED_BUILTIN));
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  contador++;
  Serial.println("Se ha encendido la luz " + String(contador) + " veces.");
  delay(1000);                      // wait for a second

  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  Serial.println("Se ha apagado la luz");
  delay(1000);                      // wait for a second
}
```
</details>

&nbsp;

También podemos añadir un LED externo al circuito. Para controlarlo con el código anterior, debemos conocer el pin asociado a `LED_BUILTIN`. En el caso del Arduino Mega, corresponde al pin 13, por lo que tendremos que montar el circuito siguiendo el esquema de la siguiente imagen:

![Ejemplo Arduino LED externo](/talleres/ESP32/images/wokwi_arduino_LED.png)

Tal y como se puede observar, el `LED_BUILTIN` es simplemente un número. De la misma forma podemos crear una constante que se correponda con cualquier otro pin. 

## Ejercicio propuesto: secuencia R-G-B<a name="ej_1_1"></a>
En este ejercicio utilizaremos un LED RGB para crear una secuencia de colores: encenderemos el rojo durante un segundo, después el verde durante otro segundo y, por último, el azul durante un segundo. Al terminar, la secuencia volverá a repetirse desde el principio. Para montar el circuito, primero debemos identificar las cuatro patillas del LED RGB y comprobar si el modelo es de ánodo común o de cátodo común, ya que esto determinará cómo debemos conectarlo. El resultado final debería de ser similar al siguiente:

![Ejercicio propuesto secuencia R-G-B](/talleres/ESP32/gif/wokwi_arduino_ejercicio_1_1.gif)

## Uso de analogWrite() en Arduino<a name="analog_write"></a>
La función `analogWrite()` permite regular la salida de determinados pines de Arduino, por ejemplo, para controlar el brillo de un LED. Recibe dos parámetros: el pin que queremos controlar y un valor entre 0 y 255, donde 0 se corresponde con 0 V y 255 con 5 V en Arduino Mega.

En el siguiente ejemplo se va a hacer que el LED se encienda y se apague poco a poco.

<details>
<summary>Ver código</summary>

```
float voltaje = 0;

void setup() {
  // inicialización del pin
  pinMode(LED_BUILTIN, OUTPUT);

  // inicialización de la comunicación serie
  Serial.begin(9600);
}

void loop() {
  // proceso de encendido del LED
  for (int brillo = 0; brillo <= 255; brillo++) {
    analogWrite(LED_BUILTIN, brillo);

    voltaje = brillo * 5.0 / 255.0;
    Serial.println("Brillo: " + String (brillo) + " | Voltaje equivalente: " + String(voltaje) + " V");
    delay(10);
  }

  // proceso del apagado del LED
  for (int brillo = 255; brillo >= 0; brillo--) {
    analogWrite(LED_BUILTIN, brillo);

    voltaje = brillo * 5.0 / 255.0;
    Serial.println("Brillo: " + String (brillo) + " | Voltaje equivalente: " + String(voltaje) + " V");
    delay(10);
  }
}
```
</details>

&nbsp;

En la función `loop()`, el primer bucle for aumenta progresivamente la variable brillo desde `0` hasta `255`, haciendo que el LED pase de estar apagado a alcanzar su máximo brillo. En cada iteración, `analogWrite()` ajusta el brillo del LED y se calcula el voltaje equivalente mediante la expresión `brillo * 5.0 / 255.0`. A continuación, `Serial.println()` muestra en el monitor serie el valor del brillo y su voltaje equivalente, y `delay(10)` introduce una pausa de 10 milisegundos. El segundo bucle for realiza el proceso inverso, reduciendo el brillo desde `255` hasta `0` y mostrando los valores correspondientes en el monitor serie. Cuando ambos bucles terminan, el proceso vuelve a comenzar, repitiéndose continuamente.

Aquí se puede observar el efecto del código. Sin embargo, debido a las limitaciones del simulador, el cambio progresivo de brillo se aprecia principalmente en los valores cercanos a 0. En un LED físico, la variación del brillo sería más perceptible a lo largo de todo el proceso.

![Uso del analog write](/talleres/ESP32/gif/wokwi_arduino_analog_write.gif)

## Ejercicio propuesto: secuencia de colores<a name="ej_1_2"></a>

Para que el LED RGB cambie de color continuamente, hay que asignar un valor inicial diferente a cada componente: rojo = 0, verde = 255 y azul = 0. Cada componente aumenta o disminuye su valor entre 0 y 255, empezando por rojo mantenido en 0, el verde bajando y el azul subiendo. Cuando el azul llegue a 255, el verde baja a 0 y se mantiene, mientras que el rojo empieza a subir. Al combinarse estos cambios, las proporciones de rojo, verde y azul varían continuamente, generando diferentes colores.

El resultado final debe de ser similar al siguiente (prestad atención a como varían los números):
![Resultado ejercicio 1_2](/talleres/ESP32/gif/wokwi_arduino_analog_write_RGB.gif)
