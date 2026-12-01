# Proyecto primer parcial — Carrito autónomo que sigue una pelota roja

**Asignatura:** Introducción a la Mecatrónica  
**Periodo:** Septiembre – Octubre 2026

> **Nota:** La bitácora original se conserva únicamente como **referencia** de los pasos de soldadura, impresión 3D y pruebas manuales. El sistema final ya no se controla con la app BT Car Controller: ahora el carrito **recibe sus comandos por Bluetooth desde una PC que ejecuta Python + ArduinoIDE**, y sigue de forma autónoma una pelota roja.

---

## 1. Lista de componentes

- Un microcontrolador ESP32
- Dos motores DC con caja reductora
- Un puente H TB6612FNG
- Cables calibre 22
- Una protoboard mediana
- Un interruptor chico
- Power bank con cargador tipo C
- Rueda loca
- Filamento PLA
- Una cámara web conectada a la PC
- Una pelota roja para la detección por visión

![Carrito](../recursos/imgs/carrito1.jpeg)

---

## 2. Resumen del sistema final

El carrito ya no se maneja manualmente desde el celular. Ahora funciona así:

```text
┌─────────────────────┐     Bluetooth SPP      ┌──────────────────┐
│ PC                  │  "izq,der\n"           │ ESP32            │
│ Python + ArduinoIDE     │  ───────────────────►  │ TB6612FNG        │
│ Cámara web          │                        │ Motores DC       │
└─────────────────────┘                        └──────────────────┘
        ▲                                                │
        │                                                ▼
 Detecta el ArUco del carrito                 El carrito se mueve
 y la pelota roja                             siguiendo la pelota
```

- La **cámara** está conectada a la PC, no al carrito.
- La **PC** procesa el video, detecta el marcador ArUco del carrito y la pelota roja, calcula las velocidades de cada rueda y las envía por **Bluetooth**.
- El **ESP32** recibe los comandos por Bluetooth, los interpreta y aplica PWM al puente H TB6612FNG.
- Si la PC deja de enviar comandos, el ESP32 **detiene los motores** por seguridad.

---

## 3. Referencia de la bitácora original

Los siguientes pasos ya se realizaron y quedan como referencia:

1. **Soldadura de pines del TB6612FNG** y prueba básica del puente H.
2. **Diseño e impresión 3D de la carcasa**, con varios intentos hasta lograr que embonara a presión.
3. **Pruebas manuales con Bluetooth y BT Car Controller**, que sirvieron para verificar cableado, motores, giros y velocidades.

En el sistema final ya no se usa la app BT Car Controller. El ESP32 se reprograma para recibir el protocolo `izq,der\n` por Bluetooth.

---

## 4. Conexiones del driver TB6612FNG

| Señal | GPIO | Función |
|---|---:|---|
| AIN1 | 26 | Dirección motor A |
| AIN2 | 27 | Dirección motor A |
| PWMA | 25 | Velocidad motor A |
| BIN1 | 14 | Dirección motor B |
| BIN2 | 4 | Dirección motor B |
| PWMB | 13 | Velocidad motor B |
| STBY | 33 | Habilitación del driver |

- Motor A = rueda izquierda.
- Motor B = rueda derecha.
- `STBY` debe estar en `HIGH` para que el driver funcione.

---

## 5. Proceso de comunicación por Bluetooth

### 5.1. Emparejamiento

1. Se enciende el carrito.
2. El ESP32 crea un dispositivo Bluetooth llamado **`ESP32test`**.
3. En la PC se empareja una sola vez con `ESP32test`.
4. En Windows se crea un **puerto COM saliente** para ese dispositivo.
5. Ese puerto es el que se pone en Python como `PUERTO_COM`, por ejemplo:

```python
PUERTO_COM = "COM4"
BAUDIOS = 115200
```

En Linux normalmente aparece como `/dev/rfcomm0` después de crear el enlace con `rfcomm`.

> El ESP32 usa **Bluetooth clásico SPP**, no BLE. Por eso la PC lo ve como un puerto serie virtual y Python puede usar `serial.Serial(...)`.

### 5.2. Formato del comando

La PC envía una línea de texto por comando:

```text
izquierda,derecha\n
```

Ejemplo:

```text
3.25,-1.80\n
```

- `izquierda` y `derecha` son velocidades angulares en **rad/s**.
- Valor positivo = hacia adelante.
- Valor negativo = hacia atrás.
- El salto de línea `\n` indica el final del comando.

### 5.3. Frecuencia de envío

Python envía comandos a **33 Hz** aproximadamente:

```python
PERIODO_BT_S = 0.03
```

Antes de enviar se aplica una rampa de aceleración para evitar tirones en los motores.

### 5.4. Recepción en el ESP32

El ESP32:

1. Lee los caracteres que llegan por Bluetooth.
2. Los acumula en un `String buffer`.
3. Cuando detecta `\n` o `\r`, procesa el comando completo.
4. Separa el texto en la coma.
5. Convierte cada valor de rad/s a PWM de 0 a 255.
6. Configura los pines de dirección de cada motor.
7. Aplica el PWM con `ledcWrite()`.
8. Si no llega ningún comando durante **500 ms**, detiene los motores.

---

## 6. Firmware del ESP32 para recibir comandos por Bluetooth

Este firmware reemplaza al del modo manual. Ya no responde a letras como `F`, `B`, `L`, `R`, etc.; ahora espera el formato `izq,der\n`.

```c++
#include <Arduino.h>
#include <BluetoothSerial.h>

BluetoothSerial SerialBT;

// Pines del TB6612FNG
#define AIN1 26
#define AIN2 27
#define PWMA 25
#define BIN1 14
#define BIN2 4
#define PWMB 13
#define STBY 33

#define PWM_FREQ       1000
#define PWM_RESOLUTION 8

// Debe coincidir con VEL_RUEDA_MAX_RAD_S del Python
const float VEL_RUEDA_MAX_RAD_S = 10.0;

// Seguridad: si no llega comando en este tiempo, detener
const unsigned long TIMEOUT_BT_MS = 500;

String buffer = "";
unsigned long ultimoComandoMs = 0;

void setup() {
  Serial.begin(115200);          // USB para debug
  SerialBT.begin("ESP32test");   // Bluetooth SPP

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(STBY, OUTPUT);

  ledcAttach(PWMA, PWM_FREQ, PWM_RESOLUTION);
  ledcAttach(PWMB, PWM_FREQ, PWM_RESOLUTION);

  digitalWrite(STBY, HIGH);
  detener();

  ultimoComandoMs = millis();
  Serial.println("ESP32 listo. Esperando comandos por Bluetooth...");
}

void loop() {
  while (SerialBT.available()) {
    char c = SerialBT.read();

    if (c == '\n' || c == '\r') {
      if (buffer.length() > 0) {
        procesar(buffer);
        buffer = "";
        ultimoComandoMs = millis();
      }
    } else {
      buffer += c;
      if (buffer.length() > 40) buffer = "";
    }
  }

  // Watchdog: si la PC deja de enviar, detener motores
  if (millis() - ultimoComandoMs > TIMEOUT_BT_MS) {
    detener();
  }

  delay(5);
}

void procesar(String cmd) {
  cmd.trim();

  int coma = cmd.indexOf(',');
  if (coma < 0) return;

  float izq = cmd.substring(0, coma).toFloat();
  float der = cmd.substring(coma + 1).toFloat();

  // Convertir rad/s a PWM 0..255
  int pwm_izq = (int)(fabs(izq) / VEL_RUEDA_MAX_RAD_S * 255.0);
  int pwm_der = (int)(fabs(der) / VEL_RUEDA_MAX_RAD_S * 255.0);

  pwm_izq = constrain(pwm_izq, 0, 255);
  pwm_der = constrain(pwm_der, 0, 255);

  // Motor A (izquierdo)
  if (izq >= 0) {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  } else {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
  }
  ledcWrite(PWMA, pwm_izq);

  // Motor B (derecho)
  if (der >= 0) {
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  } else {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
  }
  ledcWrite(PWMB, pwm_der);
}

void detener() {
  digitalWrite(AIN1, LOW);
  digitalWrite(AIN2, LOW);
  digitalWrite(BIN1, LOW);
  digitalWrite(BIN2, LOW);
  ledcWrite(PWMA, 0);
  ledcWrite(PWMB, 0);
}
```

---

## 7. Programa en Python

El programa completo está en el archivo `import math.txt`. Los cambios principales para trabajar por Bluetooth son:

```python
PUERTO_COM = "COM4"     # Puerto COM saliente del ESP32 emparejado
BAUDIOS = 115200
PERIODO_BT_S = 0.03     # 33 Hz

bt = serial.Serial(PUERTO_COM, BAUDIOS, timeout=0.1, write_timeout=0.1)
time.sleep(2.0)
```

Y el envío de comandos:

```python
def enviar_bt(bt, izquierda, derecha):
    izquierda = limitar(izquierda, -VEL_RUEDA_MAX_RAD_S, VEL_RUEDA_MAX_RAD_S)
    derecha = limitar(derecha, -VEL_RUEDA_MAX_RAD_S, VEL_RUEDA_MAX_RAD_S)
    mensaje = f"{izquierda:.2f},{derecha:.2f}\n"
    bt.write(mensaje.encode("ascii"))
```

### 7.1. Qué hace el programa

1. Abre la cámara y el puerto Bluetooth.
2. Detecta el marcador ArUco del carrito (`ID_ROBOT = 0`).
3. Detecta la pelota roja en HSV.
4. Calcula la meta a `DISTANCIA_A_PELOTA_CM` antes de la pelota.
5. Ejecuta el PID de posición y la máquina de estados `GIRAR / AVANZAR`.
6. Convierte `(V, w)` a velocidades de rueda con cinemática diferencial.
7. Aplica la corrección de sentido de los motores y la rampa de aceleración.
8. Envía `izq,der\n` por Bluetooth a 33 Hz.
9. Si pierde el ArUco o la pelota, envía ceros y el carrito se detiene.

### 7.2. Parámetros importantes

| Parámetro | Para qué sirve | Valor sugerido |
|---|---|---|
| `PUERTO_COM` | Puerto COM saliente del ESP32 emparejado | `"COM4"` |
| `ID_ROBOT` | ID del marcador ArUco del carrito | `0` |
| `PIXELES_POR_CM` | Calibración de píxeles por centímetro | medir en clase |
| `L` | Distancia entre ruedas (cm) | `15.0` |
| `R` | Radio de rueda (cm) | `5.0` |
| `Kp`, `Ki`, `Kd` | PID de posición | `2.0, 0.0, 0.0` |
| `Kp_theta` | Ganancia de orientación | `2.0` |
| `VEL_LINEAL_MAX_CM_S` | Velocidad lineal máxima | `30.0` |
| `VEL_RUEDA_MAX_RAD_S` | Velocidad máxima de rueda | `10.0` |
| `TOLERANCIA_CM` | Radio en el que se detiene | `2.0` |
| `TOLERANCIA_REANUDAR_CM` | Radio para volver a moverse | `5.0` |
| `ANGULO_ALINEADO_RAD` | Ángulo para dejar de girar y avanzar | `20°` |
| `ANGULO_REALINEAR_RAD` | Ángulo para volver a girar | `60°` |
| `INVERTIR_MOTOR_IZQUIERDO` | Corrige si el motor izquierdo gira al revés | `True` |
| `INVERTIR_MOTOR_DERECHO` | Corrige si el motor derecho gira al revés | `False` |
| `INVERTIR_GIRO` | Corrige si el carrito gira al lado contrario | `False` |
| `AUTO_DETECTAR_GIRO` | Detecta solo si el giro está invertido | `True` |

---

## 8. Proceso de puesta en marcha

1. **Cargar el firmware** del ESP32 con `BluetoothSerial`.
2. **Encender el carrito** y verificar que el LED del ESP32 encienda.
3. **Emparejar la PC** con `BMO`.
4. **Identificar el puerto COM saliente** en Windows o `/dev/rfcomm0` en Linux.
5. **Ajustar `PUERTO_COM`** en Python.
6. **Calibrar `PIXELES_POR_CM`** midiendo cuántos píxeles hay por centímetro en la mesa.
7. **Medir `L` y `R`** del carrito real.
8. **Colocar el ArUco** con ID 0 sobre el carrito.
9. **Ejecutar el programa Python**.
10. **Verificar en pantalla** que se detectan el ArUco y la pelota.
11. **Probar primero con velocidades bajas** y ajustar `Kp_theta` y `Kp`.
12. **Presionar `q`** para cerrar; el programa envía ceros antes de salir.

---

## 9. Seguridad implementada

- **Watchdog en el ESP32:** si no llega ningún comando en 500 ms, los motores se detienen.
- **Detección de pérdida en Python:** si se pierde el ArUco o la pelota por más de `TIEMPO_PERDIDA_S` o `TIEMPO_PERDIDA_PELOTA_S`, se envían velocidades cero.
- **Rampa de aceleración:** evita cambios bruscos de PWM.
- **Límites de velocidad:** `VEL_RUEDA_MAX_RAD_S` y `VEL_LINEAL_MAX_CM_S`.
- **Corrección de sentido:** permite invertir motor izquierdo, motor derecho o el sentido de giro sin recablear.

---

## 10. Evidencia visual

> Agregar aquí:
>
> - Video del carrito siguiendo la pelota roja de forma autónoma.
> - Foto del montaje con la cámara, el campo de juego y el carrito.
> - Captura de pantalla del programa Python mostrando la detección del ArUco y la pelota.

---

## 11. Observaciones finales

- La bitácora original queda como **referencia** de soldadura, carcasa y pruebas manuales.
- El modo final ya no usa BT Car Controller; el ESP32 recibe comandos por Bluetooth desde Python.
- El protocolo es simple: `izquierda,derecha\n` en rad/s.
- La calibración de `PIXELES_POR_CM` y de los sentidos de giro es lo que más afecta el desempeño.
- El PID de posición y el lazo de orientación se ajustan por separado: primero el giro en sitio (`Kp_theta`) y después la velocidad de avance (`Kp`).
- El sistema es seguro por diseño: si se pierde el marcador, la pelota o la comunicación Bluetooth, el carrito se detiene.