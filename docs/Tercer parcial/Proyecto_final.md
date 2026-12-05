# Proyecto tercer parcial — Carrito autónomo que lleva una pelota verde a la portería

**Asignatura:** Introducción a la Mecatrónica  
**Periodo:** Noviembre – Diciembre 2026

---

## Índice

1. [Objetivo](#1-objetivo)
2. [Componentes](#2-componentes)
3. [Cómo funciona el sistema](#3-cómo-funciona-el-sistema)
4. [Proceso por etapas](#4-proceso-por-etapas)
   - [Etapa 1 — Comunicar la computadora con el carrito](#etapa-1--comunicar-la-computadora-con-el-carrito)
   - [Etapa 2 — Ubicar el carrito y llevarlo a un punto](#etapa-2--ubicar-el-carrito-y-llevarlo-a-un-punto)
   - [Etapa 3 — Hacerlo más rápido](#etapa-3--hacerlo-más-rápido)
   - [Etapa 4 — Seguir la pelota verde](#etapa-4--seguir-la-pelota-verde)
   - [Etapa 5 — Llevar la pelota a la portería](#etapa-5--llevar-la-pelota-a-la-portería)
5. [Programa final](#5-programa-final)
6. [Parámetros que se pueden ajustar](#6-parámetros-que-se-pueden-ajustar)
7. [Puesta en marcha](#7-puesta-en-marcha)
8. [Seguridad](#8-seguridad)
9. [Problemas encontrados y soluciones](#9-problemas-encontrados-y-soluciones)
10. [Conclusiones](#10-conclusiones)

---

## 1. Objetivo

Construir un carrito que, guiado por una **cámara conectada a una computadora**, sea capaz de:

1. Saber dónde está y hacia dónde mira, gracias a un **marcador ArUco** pegado encima.
2. Encontrar una **pelota verde** por su color.
3. Ir hacia la pelota de forma rápida y fluida.
4. **Empujar la pelota hasta una portería** que el usuario dibuja con el mouse.

---

## 2. Componentes

| Componente | Para qué se usa |
|---|---|
| ESP32 | Recibe las órdenes de la computadora y controla los motores |
| 2 motores DC con caja reductora | Mueven las ruedas |
| Puente H TB6612FNG | Da la dirección y la velocidad a cada motor |
| Rueda loca | Tercer punto de apoyo |
| Protoboard, cables calibre 22 e interruptor | Montaje del circuito y encendido |
| Power bank tipo C, batería de 9 V y fuente reducida (50 × 30 × 12 mm) | Alimentación |
| Carcasa de PLA impresa en 3D | Estructura del carrito |
| Cámara web conectada a la computadora | Ve la pista desde arriba |
| Marcador ArUco impreso (4x4, ID 50) | Indica la posición y el ángulo del carrito |
| Pelota verde | Objeto que el carrito persigue y lleva a la portería |

![Carrito](../recursos/imgs/pib.jpg)

> **Antecedentes.** Antes de este proyecto ya se habían soldado los pines del TB6612FNG, impreso la carcasa y probado el carrito a mano con la app BT Car Controller. Esa app ya no se usa: ahora el carrito recibe las órdenes de la computadora.

---

## 3. Cómo funciona el sistema

```text
   Cámara fija ──► Computadora (Python + OpenCV) ──Bluetooth──► ESP32 "BMO" ──► Motores
                   · ve el carrito, la pelota      "izq,der"     · convierte las
                     y la portería                 50 veces       velocidades en PWM
                   · decide cómo moverse           por segundo
```

- **La cámara** está fija sobre la pista; no va en el carrito.
- **La computadora** hace todo el trabajo "inteligente": analiza cada imagen, decide el movimiento y manda por Bluetooth la velocidad que debe tener cada rueda.
- **El carrito (ESP32)** solo obedece: recibe las velocidades y mueve los motores. Si deja de recibir órdenes, se detiene.

---

## 4. Proceso por etapas

### Etapa 1 — Comunicar la computadora con el carrito

**Qué se buscaba:** que la computadora pudiera mover cada rueda del carrito sin cables.

#### Conexiones del driver TB6612FNG

| Señal | GPIO ESP32 | Función |
|---|---:|---|
| AIN1 / AIN2 | 26 / 27 | Dirección del motor izquierdo |
| PWMA | 25 | Velocidad del motor izquierdo |
| BIN1 / BIN2 | 14 / 4 | Dirección del motor derecho |
| PWMB | 13 | Velocidad del motor derecho |
| STBY | 33 | Enciende el driver (debe estar en `HIGH`) |

#### Conectar el ESP32 a la computadora por Bluetooth

El ESP32 se conecta a la computadora de dos formas, cada una con un uso distinto:

| Conexión | Puerto (ejemplo) | Para qué sirve |
|---|---|---|
| **Bluetooth** | `COM4` | Por aquí llegan las órdenes que mueven los motores. Es la que usa Python. |
| **USB** | `COM3` | Solo para cargar el programa al ESP32 y ver qué recibe (monitor serie). |

Pasos (solo la primera vez):

1. Cargar el firmware al ESP32 desde Arduino IDE, por USB.
2. Encender el carrito. El ESP32 aparece como un dispositivo Bluetooth llamado **`BMO`**.
3. En Windows: **Configuración → Bluetooth y dispositivos → Agregar dispositivo → Bluetooth** y elegir **`BMO`**.

   ![Emparejamiento Bluetooth con BMO](../recursos/imgs/bluetooth.png)

4. En **Más opciones de Bluetooth → Puertos COM** aparecen dos puertos de `BMO`. Usar el **Saliente**.
5. Escribir ese puerto en Python:

   ```python
   PUERTO_COM = "COM4"   # puerto SALIENTE de BMO
   ```

> Si Python no puede abrir el puerto, revisa que el carrito esté encendido, que sea el puerto **saliente** y que ningún otro programa lo esté usando.

#### Las órdenes que recibe el carrito

La computadora envía **50 veces por segundo** una línea de texto con la velocidad de cada rueda en rad/s (positivo = adelante, negativo = atrás):

```text
izquierda,derecha        ejemplo: 3.25,-1.80
```

Con cada orden, el ESP32:

1. **Decide el movimiento** según hacia dónde gira cada rueda:

   | Rueda izquierda | Rueda derecha | Estado | Movimiento |
   |---|---|---|---|
   | adelante | adelante | `RECTO` / `CORRIG` | Avanza (en curva si una rueda va más rápido) |
   | atrás | atrás | `REVERSO` | Avanza en reversa |
   | atrás | adelante | `GIR-IZQ` | Gira a la izquierda sin moverse de lugar |
   | adelante | atrás | `GIR-DER` | Gira a la derecha sin moverse de lugar |
   | casi 0 | casi 0 | `PARADO` | Se detiene |

2. **Convierte la velocidad en potencia (PWM de 0 a 255):** `PWM = 40 + 215 × (velocidad / 10)`, pero **nunca menos de 100**, porque con menos potencia los motores no alcanzan a arrancar.
3. **Se detiene solo** si pasan 400 ms sin recibir órdenes (por ejemplo, si se corta el Bluetooth).

#### Comprobación en el monitor serie

Con el ESP32 conectado también por USB, en Arduino IDE (**Tools → Serial Monitor**, 115200 baud) se ve cada orden recibida:

```text
16:36:24.257 -> Rcv=1.71,10.00 -> CORRIG | PWM=100,255
```

- `Rcv=1.71,10.00` → orden recibida: rueda izquierda a 1.71 rad/s y derecha a 10 rad/s.
- `CORRIG` → las dos ruedas van hacia adelante a distinta velocidad, así que avanza en curva (aquí, hacia la izquierda).
- `PWM=100,255` → potencia aplicada a cada motor.

![Monitor serie: órdenes recibidas por Bluetooth](../recursos/imgs/comando.png)

**Resultado:** la computadora controla cada rueda por Bluetooth, y el monitor serie permite comprobar que las órdenes llegan.

<details>
<summary><b>Ver código del ESP32</b></summary>

```c++
#include <BluetoothSerial.h>

BluetoothSerial SerialBT;

// ===== Pines =====
#define AIN1 26
#define AIN2 27
#define PWMA 25
#define BIN1 14
#define BIN2 4
#define PWMB 13
#define STBY 33

// ===== PWM =====
#define PWM_FREQ       1000
#define PWM_RESOLUTION 8
#define PWM_MAX_VAL    255

// ===== Ajustes =====
const float VEL_RUEDA_MAX_RAD_S = 10.0;   // DEBE coincidir con el .py
const int   PWM_OFFSET          = 40;     // offset base
const int   PWM_MIN_MOVER       = 100;    // <-- CALIBRAR: PWM real con el que el motor arranca
const float UMBRAL_RAD_S        = 0.20;
const float UMBRAL_RECTO        = 0.15;   // |izq-der|/(izq+der) menor a esto -> RECTO

// ===== Watchdog =====
const unsigned long TIMEOUT_MS = 400;
unsigned long ultimoComando = 0;
bool enMovimiento = false;

String buffer = "";

void setup() {
  Serial.begin(115200);
  pinMode(AIN1, OUTPUT); pinMode(AIN2, OUTPUT);
  pinMode(BIN1, OUTPUT); pinMode(BIN2, OUTPUT);
  pinMode(STBY, OUTPUT);
  ledcAttach(PWMA, PWM_FREQ, PWM_RESOLUTION);
  ledcAttach(PWMB, PWM_FREQ, PWM_RESOLUTION);
  digitalWrite(STBY, HIGH);
  detenerMotores();
  SerialBT.begin("BMO");
  Serial.println("BMO listo");
}

void loop() {
  while (SerialBT.available()) {
    char c = SerialBT.read();
    if (c == '\n' || c == '\r') {
      if (buffer.length() > 0) { procesarComando(buffer); buffer = ""; }
    } else {
      buffer += c;
      if (buffer.length() > 40) buffer = "";
    }
  }
  if (enMovimiento && millis() - ultimoComando > TIMEOUT_MS) {
    detenerMotores(); enMovimiento = false;
    Serial.println("[WATCHDOG] Stop");
  }
}

int extraerFlotantes(const String& s, float* out, int maxN) {
  int n = 0, i = 0, len = s.length();
  while (i < len && n < maxN) {
    char c = s.charAt(i);
    bool esInicio = isdigit(c) || c == '.' ||
                    (c == '-' && i + 1 < len &&
                     (isdigit(s.charAt(i + 1)) || s.charAt(i + 1) == '.'));
    if (esInicio) {
      String num = "";
      if (c == '-') { num += '-'; i++; }
      while (i < len) {
        char d = s.charAt(i);
        if (isdigit(d) || d == '.') { num += d; i++; } else break;
      }
      if (num.length() > 0 && num != "-" && num != ".") out[n++] = num.toFloat();
    } else i++;
  }
  return n;
}

// |rad/s| -> PWM que garantiza que el motor se mueva
int pwm_para_mover(float mag) {
  if (mag < UMBRAL_RAD_S) return 0;
  if (mag > VEL_RUEDA_MAX_RAD_S) mag = VEL_RUEDA_MAX_RAD_S;
  int pwm = PWM_OFFSET + (int)((PWM_MAX_VAL - PWM_OFFSET) * (mag / VEL_RUEDA_MAX_RAD_S));
  if (pwm < PWM_MIN_MOVER) pwm = PWM_MIN_MOVER;   // nunca por debajo del umbral real
  if (pwm > PWM_MAX_VAL)   pwm = PWM_MAX_VAL;
  return pwm;
}

void aplicarRueda(int in1, int in2, int pwmPin, bool adelante, int pwm) {
  if (pwm <= 0) {
    digitalWrite(in1, LOW); digitalWrite(in2, LOW);
    ledcWrite(pwmPin, 0); return;
  }
  digitalWrite(in1, adelante ? HIGH : LOW);
  digitalWrite(in2, adelante ? LOW : HIGH);
  ledcWrite(pwmPin, pwm);
}

void detenerMotores() {
  digitalWrite(AIN1, LOW); digitalWrite(AIN2, LOW);
  digitalWrite(BIN1, LOW); digitalWrite(BIN2, LOW);
  ledcWrite(PWMA, 0); ledcWrite(PWMB, 0);
}

void procesarComando(const String& linea) {
  float vals[2];
  if (extraerFlotantes(linea, vals, 2) < 2) return;
  float izq = vals[0], der = vals[1];

  bool izq_fwd = izq >  UMBRAL_RAD_S;
  bool izq_bwd = izq < -UMBRAL_RAD_S;
  bool der_fwd = der >  UMBRAL_RAD_S;
  bool der_bwd = der < -UMBRAL_RAD_S;

  const char* estado = "PARADO";
  int pwm_i = 0, pwm_d = 0;

  if (izq_fwd && der_fwd) {
    // RECTO o CORRIGUIENDO -> adelante CON diferencial (clave para llegar al punto)
    float diff_rel = fabs(izq - der) / (izq + der + 0.001);
    estado = (diff_rel < UMBRAL_RECTO) ? "RECTO" : "CORRIG";
    pwm_i = pwm_para_mover(izq);
    pwm_d = pwm_para_mover(der);
    aplicarRueda(AIN1, AIN2, PWMA, true, pwm_i);
    aplicarRueda(BIN1, BIN2, PWMB, true, pwm_d);
  } else if (izq_bwd && der_bwd) {
    // REVERSO
    estado = "REVERSO";
    pwm_i = pwm_para_mover(-izq);
    pwm_d = pwm_para_mover(-der);
    aplicarRueda(AIN1, AIN2, PWMA, false, pwm_i);
    aplicarRueda(BIN1, BIN2, PWMB, false, pwm_d);
  } else if (izq_bwd && der_fwd) {
    // GIRANDO izquierda
    estado = "GIR-IZQ";
    pwm_i = pwm_para_mover(-izq);
    pwm_d = pwm_para_mover(der);
    aplicarRueda(AIN1, AIN2, PWMA, false, pwm_i);
    aplicarRueda(BIN1, BIN2, PWMB, true,  pwm_d);
  } else if (izq_fwd && der_bwd) {
    // GIRANDO derecha
    estado = "GIR-DER";
    pwm_i = pwm_para_mover(izq);
    pwm_d = pwm_para_mover(-der);
    aplicarRueda(AIN1, AIN2, PWMA, true,  pwm_i);
    aplicarRueda(BIN1, BIN2, PWMB, false, pwm_d);
  } else {
    detenerMotores();
  }

  ultimoComando = millis();
  enMovimiento = (strcmp(estado, "PARADO") != 0);

  Serial.print("Rcv="); Serial.print(linea);
  Serial.print(" -> "); Serial.print(estado);
  Serial.print(" | PWM="); Serial.print(pwm_i);
  Serial.print(","); Serial.println(pwm_d);
}
```

</details>

---

### Etapa 2 — Ubicar el carrito y llevarlo a un punto

**Qué se buscaba:** que el carrito llegara por sí solo a un punto fijo (el centro de la imagen).

**Cómo se resolvió:**

- **Saber dónde está:** la cámara detecta el **marcador ArUco**. Su centro es la posición del carrito, y el lado de arriba del marcador indica hacia dónde mira.
- **Decidir cómo moverse:** el programa compara hacia dónde mira el carrito con hacia dónde está el objetivo. Con esa diferencia (el **error de ángulo**) elige entre dos modos:

  | Modo | Qué hace | Cuándo cambia |
  |---|---|---|
  | **GIRAR** | Gira sin moverse de lugar | Cuando ya casi mira al objetivo (error menor a 40°) pasa a AVANZAR |
  | **AVANZAR** | Avanza corrigiendo la dirección en curva | Si se desvía mucho (error mayor a 75°) vuelve a GIRAR |

- **Convertir a ruedas:** con la velocidad de avance (V) y la de giro (ω) se calcula la velocidad de cada rueda: `izquierda = (V − L·ω) / R` y `derecha = (V + L·ω) / R`.

**Problemas y cómo se corrigieron:**

- *Se movía a tirones:* se agregó una **rampa de aceleración** (la velocidad cambia poco a poco) y se suavizó la lectura del ángulo.
- *Temblaba al llegar:* se detiene a 0.5 cm del objetivo y solo vuelve a moverse si el objetivo se aleja más de 3 cm.
- *Daba media vuelta si el objetivo quedaba detrás:* ahora usa **las dos caras** del carrito y, si conviene, avanza en reversa.
- *Se quedaba girando sin alinearse:* el giro estaba invertido. El programa ahora **lo detecta solo** (si al girar el error crece en lugar de bajar, invierte el sentido).

**Resultado:** el carrito llega al punto de forma fluida, con la cara que le quede más cerca.

---

### Etapa 3 — Hacerlo más rápido

**Qué se buscaba:** que llegara lo antes posible sin pasarse.

**Cómo se resolvió:**

- **Velocidad máxima de 15 a 50 cm/s**, lo máximo que dan las ruedas.
- **Frenar en el último momento:** en lugar de ir reduciendo la velocidad desde lejos, va a tope y frena justo a tiempo para detenerse donde debe.
- **Compensar el retraso:** entre que la cámara ve al carrito y el motor recibe la orden pasan unos 0.3 s. El programa calcula desde dónde **estará** el carrito, no desde donde se vio.
- **Menos paradas:** empieza a avanzar en curva aunque todavía no esté perfectamente alineado.
- **Imagen con menos retraso** (640×480 a 60 fps, siempre el cuadro más reciente) y órdenes 50 veces por segundo.

**Resultado:** en las pruebas simuladas llegó cerca de un 30 % más rápido sin golpear el objetivo.

---

### Etapa 4 — Seguir la pelota verde

**Qué se buscaba:** cambiar el punto fijo por una pelota que se puede mover.

**Cómo se resolvió:**

- **Encontrar la pelota:** se buscan los píxeles de color verde (rango HSV `72–93, 165–255, 131–255`) y se queda con la mancha más **redonda**, para no confundirse con otros objetos verdes. Primero se probó con una pelota roja y después se cambió a la verde.
- **Calibrar el color con un clic:** al hacer clic sobre la pelota, el programa toma su color y ajusta el rango solo. Así funciona con distinta luz.
- **Detenerse justo al llegar:** el punto de parada se calcula con el tamaño real del carrito y de la pelota en la imagen, dejando un margen de 0.8 cm.
- **Ir hacia donde va a estar:** si la pelota rueda, el carrito apunta a donde estará cuando llegue.
- **Marcador más confiable:** se cambió al **ArUco ID 50** (diccionario `DICT_4X4_100`). Si no lo encuentra, vuelve a buscar con más contraste y alrededor de donde lo vio por última vez.

![Detección del ArUco](../recursos/imgs/ArucoCODE.png)

![Programa en ejecución](../recursos/imgs/CODECODE.png)

![Seguimiento de la pelota](../recursos/imgs/pelotita.png)

**Resultado:** el carrito persigue la pelota verde y se detiene a su lado sin empujarla.

---

### Etapa 5 — Llevar la pelota a la portería

**Qué se buscaba:** que el carrito metiera la pelota en una portería.

**Cómo se resolvió:** la portería se **dibuja arrastrando el mouse** sobre la imagen. Para empujar la pelota hacia ella, el carrito primero tiene que ponerse **del lado contrario**, así que trabaja en tres fases:

| Fase | Qué hace el carrito | Qué se ve en pantalla |
|---|---|---|
| **1. Colocarse** | Va a un punto 6 cm detrás de la pelota, en línea con la portería. Si la pelota le estorba, la rodea sin tocarla. | Punto naranja (y blanco al rodear) |
| **2. Empujar** | Se alinea y empuja la pelota a 20 cm/s, corrigiendo para que no se le escape de lado. Si se le escapa, vuelve a colocarse. | Punto verde delante de la pelota |
| **3. ¡Gol!** | La pelota entró en la portería: se detiene. Si se saca la pelota, empieza de nuevo. | Portería en verde y texto **GOL!** |

Sin portería dibujada, el carrito solo persigue la pelota, como en la etapa 4.

**Resultado:** funcionamiento final en tiempo real:

<a href="https://youtu.be/Tj6Ko-UCpFM">
  <img src="https://img.youtube.com/vi/Tj6Ko-UCpFM/hqdefault.jpg" alt="Ver video en YouTube">
</a>

---

## 5. Programa final

El programa reúne todas las etapas. En cada imagen de la cámara hace lo siguiente:

1. Detecta el **ArUco** → posición y ángulo del carrito.
2. Detecta la **pelota verde** → posición y tamaño.
3. Estima dónde estará el carrito cuando le llegue la orden (compensa el retraso).
4. Decide a dónde ir: hacia la pelota o, si hay portería, según la fase (colocarse, empujar o gol).
5. Calcula el movimiento (GIRAR o AVANZAR) y la velocidad de cada rueda.
6. Aplica la rampa de aceleración y envía la orden por Bluetooth.
7. Dibuja en pantalla el estado, la pelota, la portería y los puntos de la trayectoria.

**Controles:**

| Acción | Resultado |
|---|---|
| Arrastrar con clic izquierdo | Dibuja la portería (se guarda en `porteria.json`) |
| Clic izquierdo sobre la pelota | Calibra el color |
| Clic derecho | Borra la portería |
| Tecla `q` | Cierra el programa y detiene el carrito |

<details>
<summary><b>Ver código completo en Python</b></summary>

```python
import json
import math
import os
import time

import cv2
import numpy as np
import serial

# ============================================================
# 1. PARAMETROS
# ============================================================

CAMARA = 0
PUERTO_COM = "COM4"          # <-- Cambiar al COM de tu ESP32
BAUDIOS = 115200
PERIODO_BT_S = 0.02          # 50 Hz de envio (antes 0.03)

ID_ROBOT = 50                 # ArUco 4x4, diccionario DICT_4X4_100
PIXELES_POR_CM = 10.0        # Medir en clase
L = 15.0                     # cm
R = 5.0                      # cm

# ---- CORRECCION DE SENTIDO DE GIRO ----
INVERTIR_MOTOR_IZQUIERDO = True   # <--- Cambiar a False si el motor izquierdo ya va bien
INVERTIR_MOTOR_DERECHO = False    # <--- Cambiar a True si el motor derecho gira al revés

## PID de posicion
# Distancia a la que empieza a frenar = VEL_LINEAL_MAX / Kp = 30 / 2.0 = 15 cm
Kp = 2.0                     # antes 1.2
Ki = 0.0
Kd = 0.0

# Si al girar en sitio el "Error angular" CRECE en vez de bajar
# (el carrito gira hacia el lado contrario), cambia esto a True.
INVERTIR_GIRO = False
# Si es True, el programa detecta solo cuando el giro va al reves y lo corrige
# (veras el aviso en pantalla y en la consola).
AUTO_DETECTAR_GIRO = True
UMBRAL_GIRO_MAL_RAD = math.radians(25)  # si el error crece esto mientras gira, el giro esta invertido
TIEMPO_GIRO_MAX_S = 3.0                 # si gira mas de esto sin alinearse, tambien se invierte

## Doble sentido: usa la cara de adelante o la de atras (la mas cercana al punto)
PERMITIR_REVERSA = True
HISTERESIS_CARA_RAD = math.radians(20)  # evita que cambie de cara a cada rato cerca de 90°
CAMBIO_CARA_EN_MARCHA = True            # si la pelota queda detras mientras avanza, cambia de cara sin girar

## Control de Orientacion
Kp_theta = 2.0               # correccion de angulo (antes 1.8)
ALPHA_THETA = 0.7            # filtro de angulo, mas alto = menos retraso (antes 0.6)

## Maquina de estados: GIRAR -> AVANZAR
ANGULO_ALINEADO_RAD = math.radians(40)   # al bajar de esto deja de girar y AVANZA en curva (antes 20)
ANGULO_REALINEAR_RAD = math.radians(75)  # si avanzando el error pasa de esto, vuelve a GIRAR (antes 60)
VEL_GIRO_MIN_RAD_S = 0.8     # giro minimo en sitio (para vencer la friccion de los motores)
VEL_GIRO_MAX_RAD_S = 3.3     # giro maximo en sitio = maximo que dan las ruedas (antes 3.0)

## Limites
TOLERANCIA_CM = 0.5          # se detiene al estar a esto del punto de parada (antes 2)
TOLERANCIA_REANUDAR_CM = 3.0 # vuelve a moverse si la pelota se aleja mas que esto (antes 5)
VEL_LINEAL_MAX_CM_S = 50.0   # = VEL_RUEDA_MAX x R, lo maximo que dan las ruedas (antes 30)
VEL_ANGULAR_MAX_RAD_S = 3.3  # antes 2.5
VEL_RUEDA_MAX_RAD_S = 10.0
LIMITE_INTEGRAL = 20.0

## Suavizado
ACEL_RUEDA_MAX_RAD_S2 = 80.0 # rampa de aceleracion de cada rueda (antes 50)

## Llegar lo mas rapido posible
# Va a tope y frena en el ultimo momento posible (frenado maximo), en vez de ir
# bajando la velocidad desde lejos.
FRENADO_OPTIMO = True
DECEL_FRENADO_CM_S2 = 80.0   # que tan fuerte puede frenar; si se pasa de la pelota, bajalo (ej. 80)
# Retraso camara + Bluetooth: el control calcula desde donde estara el carrito, no desde donde se vio
LATENCIA_S = 0.3             # camara + Bluetooth + motores. Si le pega a la pelota, subelo; si frena lejos, bajalo
# Si la pelota se mueve, va hacia donde VA A ESTAR (intercepcion), no hacia donde esta
PREDECIR_PELOTA = True
VEL_MIN_PELOTA_CM_S = 5.0    # por debajo de esto se considera quieta (evita ruido)
MAX_PREDICCION_S = 0.8       # no predice mas lejos que esto en el tiempo
TIEMPO_PERDIDA_S = 0.4       # si el ArUco se pierde menos de esto, sigue con el ultimo comando (antes 0.25)

## Pelota verde (HSV de OpenCV: H 0-180, S 0-255, V 0-255)
# Calibracion rapida: con el programa corriendo, haz CLIC sobre la pelota en la
# ventana principal y el rango se ajusta solo (se imprime en la consola para dejarlo fijo).
# Tambien puedes moverlo a mano en la ventana "Calibrar verde".
VERDE_BAJO = np.array([72, 165, 131])   # tu tono calibrado
VERDE_ALTO = np.array([93, 255, 255])
CALIBRAR = False                # True = ventana con barras para ajustar el color (gasta tiempo)
MARGEN_H_CLIC = 12              # al hacer clic: tono de la pelota +- esto
DESENFOQUE = 3                  # suaviza la imagen antes de filtrar (impar; 0 = sin desenfoque)
AREA_MIN_PELOTA_PX = 100        # en la imagen de 640x480
ESCALA_PELOTA = 0.5             # busca la pelota en una imagen a la mitad: 4 veces menos pixeles
CIRCULARIDAD_MIN = 0.55         # 1.0 = circulo perfecto; descarta manchas verdes no redondas
# Punto de parada: el FRENTE del carrito llega hasta el BORDE de la pelota.
# Se calcula en cada cuadro con el tamano del ArUco y el radio de la pelota en la imagen.
FACTOR_FRENTE_CARRITO = 1.15    # del centro al frente del carrito = (lado del ArUco / 2) x esto
HOLGURA_CM = 0.8                # espacio que deja con la pelota (0 = la toca, negativo = la empuja)
VEL_LINEAL_MIN_CM_S = 4.0       # velocidad minima al acercarse (para que los motores no se atoren)
ALPHA_PELOTA = 0.5              # suavizado de la posicion de la pelota (1 = sin filtro)
TIEMPO_PERDIDA_PELOTA_S = 0.3   # si la pelota desaparece menos de esto, usa su ultima posicion
FACTOR_ZONA_ROBOT = 1.0         # ignora verde dentro del cuerpo del carrito (1.0 = mismo tamano que el circulo azul)
PESO_SEGUIMIENTO_PX = 80        # prefiere la mancha cercana a donde estaba la pelota (evita saltos a otros objetos)
GUARDAR_COLOR = False           # True = guarda/carga el color de color_pelota.json (si existe, reemplaza VERDE_BAJO/ALTO)
MOSTRAR_MASCARA = False         # ventana aparte con la mascara en blanco y negro (la de calibrar ya la muestra)
ANCHO_VISTA_CALIBRAR = 480      # ancho de la vista previa en la ventana de calibrar

## Porteria (se dibuja con el mouse: arrastrar con clic izquierdo; clic derecho la borra)
GUARDAR_PORTERIA = True         # recuerda la porteria dibujada (archivo porteria.json)
DIST_PREPARACION_CM = 6.0       # se coloca esto detras de la pelota antes de empujar
TOLERANCIA_POSICION_CM = 3.0    # que tan cerca del punto de preparacion debe llegar
DIST_EVITAR_CM = 6.0            # al rodear la pelota, pasa a esta distancia para no golpearla
ANGULO_EMPUJE_RAD = math.radians(15)   # debe estar alineado asi antes de empezar a empujar
VEL_EMPUJE_CM_S = 20.0          # velocidad al empujar (mas lento = la pelota no se escapa)
ADELANTO_EMPUJE_CM = 3.0        # apunta a un punto esto mas alla de la pelota, sobre la linea a la porteria
KP_THETA_EMPUJE = 4.0           # correccion de angulo en modo porteria (mas fuerte: maniobra precisa y pelota centrada)
PERDIDA_EMPUJE_CM = 5.0         # si la pelota se aleja esto MAS que al empezar a empujar, vuelve a colocarse
ANGULO_PERDIDA_RAD = math.radians(45)  # si la pelota se desvia mas que esto de la linea, vuelve a colocarse

## Deteccion del ArUco
REINTENTO_CONTRASTE = True      # si no lo encuentra, reintenta con la imagen con mas contraste (reflejos/sombras)
REINTENTO_ZONA = True           # si no lo encuentra, busca ampliado alrededor de donde estaba
ESCALA_ZONA = 2.0               # cuanto amplia esa zona

## Logica
DESFASE_FRENTE_RAD = 0.0     # si el frente del ArUco no es el frente del carrito, ajustar (ej. math.pi)
ZONA_MUERTA_ANGULAR_RAD = math.radians(2.0)

# ============================================================
# 2. FUNCIONES MATEMATICAS
# ============================================================

KERNEL = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5, 5))
KERNEL_GRANDE = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (9, 9))
VENTANA = "Control del robot - Pelota verde"
VENTANA_CALIBRAR = "Calibrar verde"
hsv_actual = None               # ultimo cuadro en HSV (para calibrar con clic)
ARCHIVO_COLOR = os.path.join(os.path.dirname(os.path.abspath(__file__)), "color_pelota.json")
CLAHE = cv2.createCLAHE(clipLimit=3.0, tileGridSize=(8, 8))
aviso_color = ""
aviso_color_t = 0.0
ARCHIVO_PORTERIA = os.path.join(os.path.dirname(os.path.abspath(__file__)), "porteria.json")
porteria = None                 # (x0, y0, x1, y1) en pixeles de la imagen
dibujando = None                # (x0, y0, x1, y1) mientras se arrastra el mouse
inicio_arrastre = None
fase_juego = "POSICIONAR"       # "POSICIONAR", "EMPUJAR" o "GOL"
rodeando = False                # True mientras le da la vuelta a la pelota

def limitar(valor, minimo, maximo):
    return max(minimo, min(valor, maximo))

def normalizar_angulo(angulo):
    return math.atan2(math.sin(angulo), math.cos(angulo))

def rampa(actual, objetivo, max_cambio):
    """Acerca 'actual' a 'objetivo' sin cambiar mas de 'max_cambio' de golpe."""
    return actual + limitar(objetivo - actual, -max_cambio, max_cambio)

def detectar_pelota(imagen, centro_robot=None, radio_robot=0, ultima_pos=None):
    """Devuelve ((cx, cy), radio) de la pelota verde y la mascara."""
    global hsv_actual
    k = ESCALA_PELOTA
    if k != 1.0:
        imagen = cv2.resize(imagen, None, fx=k, fy=k, interpolation=cv2.INTER_AREA)
    if DESENFOQUE > 1:
        imagen = cv2.GaussianBlur(imagen, (DESENFOQUE, DESENFOQUE), 0)
    hsv = cv2.cvtColor(imagen, cv2.COLOR_BGR2HSV)
    hsv_actual = hsv
    mascara = cv2.inRange(hsv, VERDE_BAJO, VERDE_ALTO)

    # Limpieza: quita puntos sueltos y rellena brillos/sombras dentro de la pelota
    mascara = cv2.morphologyEx(mascara, cv2.MORPH_OPEN, KERNEL)
    mascara = cv2.morphologyEx(mascara, cv2.MORPH_CLOSE, KERNEL_GRANDE)

    # Ignorar cualquier verde que este sobre el propio carrito
    if centro_robot is not None:
        cv2.circle(mascara, tuple((np.asarray(centro_robot) * k).astype(int)), int(radio_robot * k), 0, -1)

    contornos, _ = cv2.findContours(mascara, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    mejor = None
    mejor_puntaje = 0.0
    for c in contornos:
        area = cv2.contourArea(c)
        if area < AREA_MIN_PELOTA_PX * k * k:
            continue
        (cx, cy), rad = cv2.minEnclosingCircle(c)
        cx, cy, rad = cx / k, cy / k, rad / k
        if rad <= 0:
            continue
        # Circularidad con la envolvente convexa: un brillo o una sombra dentro
        # de la pelota no la hacen parecer menos redonda
        area_convexa = cv2.contourArea(cv2.convexHull(c)) / (k * k)
        circularidad = area_convexa / (math.pi * rad * rad)
        if circularidad < CIRCULARIDAD_MIN:
            continue
        # Puntaje: grande y redonda; si ya se seguia una pelota, se prefiere la cercana
        puntaje = area_convexa * circularidad ** 2
        if ultima_pos is not None:
            dist = math.hypot(cx - ultima_pos[0], cy - ultima_pos[1])
            puntaje /= 1.0 + (dist / PESO_SEGUIMIENTO_PX) ** 2
        if puntaje > mejor_puntaje:
            mejor_puntaje = puntaje
            mejor = (np.array([cx, cy], dtype=float), rad)
    return mejor, mascara

# ---------------- Calibracion del color ----------------

def _nada(_):
    pass

def crear_calibracion():
    cv2.namedWindow(VENTANA)
    cv2.setMouseCallback(VENTANA, evento_mouse)
    if not CALIBRAR:
        return
    cv2.namedWindow(VENTANA_CALIBRAR, cv2.WINDOW_AUTOSIZE)
    # Mostrar una imagen desde el inicio: sin imagen, Windows acomoda las barras
    # en horizontal y deja un espacio gris vacio
    cv2.imshow(VENTANA_CALIBRAR, np.zeros((int(ANCHO_VISTA_CALIBRAR * 0.75) + 30, ANCHO_VISTA_CALIBRAR, 3), np.uint8))
    for nombre, valor, maximo in (("H min", VERDE_BAJO[0], 180), ("H max", VERDE_ALTO[0], 180),
                                  ("S min", VERDE_BAJO[1], 255), ("S max", VERDE_ALTO[1], 255),
                                  ("V min", VERDE_BAJO[2], 255), ("V max", VERDE_ALTO[2], 255)):
        cv2.createTrackbar(nombre, VENTANA_CALIBRAR, int(valor), maximo, _nada)

def leer_calibracion():
    if not CALIBRAR:
        return
    VERDE_BAJO[:] = [cv2.getTrackbarPos("H min", VENTANA_CALIBRAR),
                     cv2.getTrackbarPos("S min", VENTANA_CALIBRAR),
                     cv2.getTrackbarPos("V min", VENTANA_CALIBRAR)]
    VERDE_ALTO[:] = [cv2.getTrackbarPos("H max", VENTANA_CALIBRAR),
                     cv2.getTrackbarPos("S max", VENTANA_CALIBRAR),
                     cv2.getTrackbarPos("V max", VENTANA_CALIBRAR)]

def mostrar_calibracion(cruda, mascara, pelota):
    """Vista previa: solo lo que pasa el filtro, a color, y una barra con los tonos elegidos."""
    if not CALIBRAR:
        return
    vista = cv2.bitwise_and(cruda, cruda, mask=mascara)
    if pelota is not None:
        cv2.circle(vista, tuple(pelota[0].astype(int)), int(pelota[1]), (255, 0, 255), 2)
    alto = int(vista.shape[0] * ANCHO_VISTA_CALIBRAR / vista.shape[1])
    vista = cv2.resize(vista, (ANCHO_VISTA_CALIBRAR, alto))

    # Barra de colores: de H min a H max con la saturacion y brillo medios del rango
    h = np.linspace(VERDE_BAJO[0], max(VERDE_BAJO[0], VERDE_ALTO[0]), ANCHO_VISTA_CALIBRAR)
    s_med = (int(VERDE_BAJO[1]) + int(VERDE_ALTO[1])) // 2
    v_med = (int(VERDE_BAJO[2]) + int(VERDE_ALTO[2])) // 2
    barra_hsv = np.zeros((30, ANCHO_VISTA_CALIBRAR, 3), np.uint8)
    barra_hsv[:, :, 0] = np.clip(h, 0, 179).astype(np.uint8)
    barra_hsv[:, :, 1] = s_med
    barra_hsv[:, :, 2] = v_med
    barra = cv2.cvtColor(barra_hsv, cv2.COLOR_HSV2BGR)

    estado = "PELOTA DETECTADA" if pelota is not None else "SIN PELOTA"
    color = (0, 255, 0) if pelota is not None else (0, 0, 255)
    cv2.putText(vista, estado, (8, 22), cv2.FONT_HERSHEY_SIMPLEX, .6, color, 2)
    cv2.imshow(VENTANA_CALIBRAR, np.vstack([vista, barra]))

def region_de_la_pelota(hsv, x, y):
    """Desde el punto del clic, crece una region del mismo color: toda la pelota,
    con su parte brillante y su parte en sombra."""
    alto, ancho = hsv.shape[:2]
    mascara = np.zeros((alto + 2, ancho + 2), np.uint8)
    banderas = 4 | cv2.FLOODFILL_MASK_ONLY | cv2.FLOODFILL_FIXED_RANGE | (255 << 8)
    cv2.floodFill(hsv.copy(), mascara, (x, y), 0, (8, 90, 110), (8, 90, 110), banderas)
    region = mascara[1:-1, 1:-1] > 0
    n = int(region.sum())
    # Si se "derramo" al piso (region enorme) o quedo diminuta, usar un circulo chico
    if n > 0.15 * alto * ancho or n < 30:
        region = np.zeros((alto, ancho), bool)
        cv2.circle(region.view(np.uint8), (x, y), 10, 1, -1)
        region = region.astype(bool)
    return region

def aplicar_color(bajo, alto):
    VERDE_BAJO[:] = bajo
    VERDE_ALTO[:] = alto
    if CALIBRAR:
        for nombre, valor in (("H min", VERDE_BAJO[0]), ("H max", VERDE_ALTO[0]),
                              ("S min", VERDE_BAJO[1]), ("S max", VERDE_ALTO[1]),
                              ("V min", VERDE_BAJO[2]), ("V max", VERDE_ALTO[2])):
            cv2.setTrackbarPos(nombre, VENTANA_CALIBRAR, int(valor))

def guardar_color():
    if not GUARDAR_COLOR:
        return
    try:
        with open(ARCHIVO_COLOR, "w") as f:
            json.dump({"bajo": VERDE_BAJO.tolist(), "alto": VERDE_ALTO.tolist()}, f)
    except OSError as e:
        print("No se pudo guardar el color:", e)

def cargar_color():
    if not GUARDAR_COLOR or not os.path.exists(ARCHIVO_COLOR):
        return
    try:
        with open(ARCHIVO_COLOR) as f:
            datos = json.load(f)
        VERDE_BAJO[:] = datos["bajo"]
        VERDE_ALTO[:] = datos["alto"]
        print(f"Color cargado de {os.path.basename(ARCHIVO_COLOR)}: {VERDE_BAJO.tolist()} - {VERDE_ALTO.tolist()}")
    except (OSError, ValueError, KeyError) as e:
        print("No se pudo leer el color guardado:", e)

# ---------------- Porteria ----------------

def evento_mouse(evento, x, y, flags, param):
    """Arrastrar con clic izquierdo = dibujar porteria. Clic izquierdo sin arrastrar =
    calibrar color. Clic derecho = borrar porteria."""
    global inicio_arrastre, dibujando, porteria, fase_juego, rodeando
    if evento == cv2.EVENT_LBUTTONDOWN:
        inicio_arrastre = (x, y)
        dibujando = None
    elif evento == cv2.EVENT_MOUSEMOVE and inicio_arrastre is not None:
        dibujando = (inicio_arrastre[0], inicio_arrastre[1], x, y)
    elif evento == cv2.EVENT_LBUTTONUP and inicio_arrastre is not None:
        x0, y0 = inicio_arrastre
        inicio_arrastre = None
        dibujando = None
        if abs(x - x0) > 10 and abs(y - y0) > 10:
            porteria = (min(x0, x), min(y0, y), max(x0, x), max(y0, y))
            fase_juego = "POSICIONAR"
            rodeando = False
            guardar_porteria()
            print("Porteria dibujada:", porteria)
        else:
            clic_calibrar(cv2.EVENT_LBUTTONDOWN, x0, y0, flags, param)
    elif evento == cv2.EVENT_RBUTTONDOWN:
        porteria = None
        guardar_porteria()
        print("Porteria borrada")

def guardar_porteria():
    if not GUARDAR_PORTERIA:
        return
    try:
        if porteria is None:
            if os.path.exists(ARCHIVO_PORTERIA):
                os.remove(ARCHIVO_PORTERIA)
        else:
            with open(ARCHIVO_PORTERIA, "w") as f:
                json.dump(list(porteria), f)
    except OSError as e:
        print("No se pudo guardar la porteria:", e)

def cargar_porteria():
    global porteria
    if not GUARDAR_PORTERIA or not os.path.exists(ARCHIVO_PORTERIA):
        return
    try:
        with open(ARCHIVO_PORTERIA) as f:
            porteria = tuple(int(v) for v in json.load(f))
        print("Porteria cargada:", porteria)
    except (OSError, ValueError, TypeError) as e:
        print("No se pudo leer la porteria guardada:", e)

def dentro_porteria(punto):
    x0, y0, x1, y1 = porteria
    return x0 <= punto[0] <= x1 and y0 <= punto[1] <= y1

def plan_porteria(robot, pelota, radio_pelota_px, frente_px, robot_medido=None):
    """Decide a donde ir para llevar la pelota a la porteria.
    robot = posicion predicha (para manejar); robot_medido = la que ve la camara
    (para decidir si ya llego o si se le escapo la pelota).
    Devuelve (objetivo_px, distancia_parada_cm, vel_max, angulo_alineado, puntos_para_dibujar).
    objetivo_px = None significa quedarse quieto (GOL)."""
    global fase_juego, en_meta, modo, rodeando
    ppc = PIXELES_POR_CM
    if robot_medido is None:
        robot_medido = robot
    if dentro_porteria(pelota):
        fase_juego = "GOL"
        return None, 0.0, None, None, {}
    if fase_juego == "GOL":
        fase_juego = "POSICIONAR"     # sacaron la pelota de la porteria: otra vez

    x0, y0, x1, y1 = porteria
    centro_port = np.array([(x0 + x1) / 2.0, (y0 + y1) / 2.0])
    u = centro_port - pelota
    u /= max(np.linalg.norm(u), 1e-6)                  # direccion pelota -> porteria
    contacto_px = frente_px + radio_pelota_px          # centro carrito - centro pelota al tocarse
    preparacion = pelota - u * (contacto_px + DIST_PREPARACION_CM * ppc)
    puntos = {"preparacion": preparacion, "centro_port": centro_port}

    if fase_juego == "EMPUJAR":
        hacia_pelota = pelota - robot_medido
        separacion_cm = (np.linalg.norm(hacia_pelota) - contacto_px) / ppc
        cos_ang = np.dot(hacia_pelota, u) / max(np.linalg.norm(hacia_pelota), 1e-6)
        limite_cm = DIST_PREPARACION_CM + TOLERANCIA_POSICION_CM + PERDIDA_EMPUJE_CM
        if separacion_cm > limite_cm or cos_ang < math.cos(ANGULO_PERDIDA_RAD):
            fase_juego = "POSICIONAR"   # se le escapo la pelota: colocarse detras otra vez
            rodeando = False
            en_meta = False
            modo = "GIRAR"
        else:
            adelante = pelota + u * ADELANTO_EMPUJE_CM * ppc
            puntos["adelante"] = adelante
            return adelante, 0.0, VEL_EMPUJE_CM_S, ANGULO_EMPUJE_RAD, puntos

    # ---- POSICIONAR: ir al punto detras de la pelota ----
    if np.linalg.norm(robot_medido - preparacion) <= TOLERANCIA_POSICION_CM * ppc:
        fase_juego = "EMPUJAR"
        rodeando = False
        en_meta = False
        modo = "GIRAR"                 # primero se alinea con la linea a la porteria
        adelante = pelota + u * ADELANTO_EMPUJE_CM * ppc
        puntos["adelante"] = adelante
        return adelante, 0.0, VEL_EMPUJE_CM_S, ANGULO_EMPUJE_RAD, puntos

    # Si el camino recto pasa por encima de la pelota, darle la vuelta en orbita
    radio_evitar = contacto_px + DIST_EVITAR_CM * ppc        # radio de la orbita
    radio_choque = contacto_px + 0.5 * DIST_EVITAR_CM * ppc  # mas cerca que esto, la golpearia
    d = preparacion - robot_medido
    t = limitar(np.dot(pelota - robot_medido, d) / max(np.dot(d, d), 1e-6), 0.0, 1.0)
    distancia_al_camino = np.linalg.norm(robot_medido + t * d - pelota)
    # Histeresis: empieza a rodear si el camino esta bloqueado y deja de rodear
    # solo cuando el camino queda bien libre (evita alternar entre dos puntos)
    if distancia_al_camino < radio_choque:
        rodeando = True
    elif distancia_al_camino > radio_choque + 2.0 * ppc:
        rodeando = False
    objetivo = preparacion
    if rodeando:
        rel = robot_medido - pelota
        ang_robot = math.atan2(rel[1], rel[0])
        ang_prep = math.atan2(-u[1], -u[0])
        diferencia = normalizar_angulo(ang_prep - ang_robot)
        paso = math.copysign(min(abs(diferencia), math.radians(60)), diferencia)
        ang = ang_robot + paso
        objetivo = pelota + radio_evitar * np.array([math.cos(ang), math.sin(ang)])
        puntos["rodeo"] = objetivo
    if en_meta:
        en_meta = False                # llego a un punto intermedio: seguir
    return objetivo, 0.0, None, None, puntos

def clic_calibrar(evento, x, y, flags, param):
    """Clic sobre la pelota: toma el color de TODA la pelota y configura el rango solo."""
    global aviso_color, aviso_color_t
    if evento != cv2.EVENT_LBUTTONDOWN or hsv_actual is None:
        return
    x, y = int(x * ESCALA_PELOTA), int(y * ESCALA_PELOTA)
    alto_img, ancho_img = hsv_actual.shape[:2]
    if not (0 <= x < ancho_img and 0 <= y < alto_img):
        return
    region = region_de_la_pelota(hsv_actual, x, y)
    pix = hsv_actual[region].astype(int)
    h_bajo, h_alto = np.percentile(pix[:, 0], [3, 97])
    s_bajo = np.percentile(pix[:, 1], 5)
    v_bajo = np.percentile(pix[:, 2], 5)
    bajo = [max(0, int(h_bajo) - 6), max(40, int(s_bajo) - 30), max(30, int(v_bajo) - 40)]
    alto = [min(180, int(h_alto) + 6), 255, 255]
    aplicar_color(bajo, alto)
    guardar_color()
    h, s, v = np.median(pix, axis=0).astype(int)
    aviso_color = f"Color calibrado ({len(pix)} px de la pelota) y guardado"
    aviso_color_t = time.monotonic()
    print(f"Color de la pelota H={h} S={s} V={v} -> "
          f"VERDE_BAJO = np.array({VERDE_BAJO.tolist()})  VERDE_ALTO = np.array({VERDE_ALTO.tolist()})")

def crear_detector_aruco(tolerante=False):
    diccionario = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_100)  # DICT_4X4_50 solo llega al ID 49
    p = cv2.aruco.DetectorParameters()
    if tolerante:
        # Reintentos: mas tamanos de ventana, aguanta reflejos y sombras (mas lento, solo si falla)
        p.adaptiveThreshWinSizeMin = 3
        p.adaptiveThreshWinSizeMax = 43
        p.adaptiveThreshWinSizeStep = 4
    else:
        # Pasada normal: pocas ventanas = rapido
        p.adaptiveThreshWinSizeMin = 5
        p.adaptiveThreshWinSizeMax = 25
        p.adaptiveThreshWinSizeStep = 10
    p.minMarkerPerimeterRate = 0.02          # acepta el marcador aunque se vea mas chico
    p.polygonalApproxAccuracyRate = 0.05     # tolera bordes un poco borrosos (movimiento)
    p.cornerRefinementMethod = cv2.aruco.CORNER_REFINE_SUBPIX   # esquinas mas precisas = angulo mas estable
    if tolerante:
        # Acepta mas cuadritos danados (reflejos). Solo se usa en los reintentos.
        p.errorCorrectionRate = 1.0
    return cv2.aruco.ArucoDetector(diccionario, p)

def buscar_id(esquinas, ids):
    if ids is None:
        return None
    for id_marcador, esquina in zip(ids.flatten(), esquinas):
        if int(id_marcador) == ID_ROBOT:
            return esquina
    return None

def detectar_robot(detectores, imagen, ultima_esquina=None):
    """Busca el ArUco del carrito. Si falla, reintenta con mas contraste y
    ampliando la zona donde estaba. Devuelve (esquina, todas, ids, metodo)."""
    detector, detector_tolerante = detectores
    gris = cv2.cvtColor(imagen, cv2.COLOR_BGR2GRAY)
    esquinas, ids, _ = detector.detectMarkers(gris)
    sel = buscar_id(esquinas, ids)
    if sel is not None:
        return sel, esquinas, ids, "normal"

    if REINTENTO_CONTRASTE:
        e2, i2, _ = detector_tolerante.detectMarkers(CLAHE.apply(gris))
        sel = buscar_id(e2, i2)
        if sel is None and ultima_esquina is not None:
            # Tolerante solo si ya se sabia donde estaba y aparece cerca de ahi
            e2, i2, _ = detector_tolerante.detectMarkers(CLAHE.apply(gris))
            sel = buscar_id(e2, i2)
            if sel is not None and np.linalg.norm(sel.reshape(4, 2).mean(axis=0)
                                                  - ultima_esquina.reshape(4, 2).mean(axis=0)) > 80:
                sel = None
        if sel is not None:
            return sel, e2, i2, "contraste"

    if REINTENTO_ZONA and ultima_esquina is not None:
        pts = ultima_esquina.reshape(4, 2)
        centro = pts.mean(axis=0)
        lado = max(np.ptp(pts[:, 0]), np.ptp(pts[:, 1]))
        mitad = int(lado * 1.5) + 10
        alto, ancho = gris.shape
        x0, y0 = max(0, int(centro[0]) - mitad), max(0, int(centro[1]) - mitad)
        x1, y1 = min(ancho, int(centro[0]) + mitad), min(alto, int(centro[1]) + mitad)
        if x1 - x0 > 10 and y1 - y0 > 10:
            zona = CLAHE.apply(gris[y0:y1, x0:x1])
            zona = cv2.resize(zona, None, fx=ESCALA_ZONA, fy=ESCALA_ZONA, interpolation=cv2.INTER_CUBIC)
            e3, i3, _ = detector_tolerante.detectMarkers(zona)
            sel = buscar_id(e3, i3)
            if sel is not None:
                sel = (sel / ESCALA_ZONA + np.array([x0, y0], dtype=np.float32)).astype(np.float32)
                return sel, (sel,), np.array([[ID_ROBOT]]), "zona"

    return None, esquinas, ids, None

def obtener_pose_aruco(esquinas):
    puntos = esquinas.reshape(4, 2)
    centro = puntos.mean(axis=0)
    frente = (puntos[0] + puntos[1]) / 2.0
    theta = math.atan2(centro[1] - frente[1], frente[0] - centro[0])
    theta = normalizar_angulo(theta + DESFASE_FRENTE_RAD)
    return centro, frente, theta

# ============================================================
# 3. CONTROL PID
# ============================================================

error_anterior = np.zeros(2)
integral = np.zeros(2)
tiempo_anterior = None
theta_filtrada = 0.0
theta_inicializada = False
en_meta = False
modo = "GIRAR"               # "GIRAR" o "AVANZAR"
sentido = 1                  # +1 = adelante, -1 = reversa
giro_inicio_t = None         # para la deteccion de giro invertido
giro_min_err = None
giro_signo = 1
aviso_giro = ""

def reiniciar_pid():
    global error_anterior, integral, tiempo_anterior, theta_inicializada
    error_anterior = np.zeros(2)
    integral = np.zeros(2)
    tiempo_anterior = None
    theta_inicializada = False

def pid_posicion(error):
    global error_anterior, integral, tiempo_anterior
    ahora = time.monotonic()
    derivada = np.zeros(2)

    if tiempo_anterior is not None:
        dt = ahora - tiempo_anterior
        if dt > 1e-3:
            derivada = (error - error_anterior) / dt
            integral += error * dt
            integral = np.clip(integral, -LIMITE_INTEGRAL, LIMITE_INTEGRAL)

    error_anterior = error.copy()
    tiempo_anterior = ahora

    velocidad = Kp * error + Ki * integral + Kd * derivada
    return velocidad[0], velocidad[1]

# ============================================================
# 4. CINEMATICA Y CONTROL DE ORIENTACION
# ============================================================

def calcular_velocidades_ruedas(robot, theta, meta, distancia_parada_cm, vel_max=None, angulo_alineado=None,
                                kp_theta=None):
    global theta_filtrada, theta_inicializada, en_meta, modo, sentido
    global giro_inicio_t, giro_min_err, giro_signo, aviso_giro, INVERTIR_GIRO

    vmax = VEL_LINEAL_MAX_CM_S if vel_max is None else vel_max
    alineado = ANGULO_ALINEADO_RAD if angulo_alineado is None else angulo_alineado
    kp_ang = Kp_theta if kp_theta is None else kp_theta
    error_real = np.array([meta[0] - robot[0], robot[1] - meta[1]]) / PIXELES_POR_CM
    distancia_real = np.linalg.norm(error_real)

    # La meta es el punto donde el frente del carrito toca el borde de la pelota,
    # sobre la linea carrito-pelota
    distancia_al_punto = max(distancia_real - distancia_parada_cm, 0.0)
    if distancia_real > 1e-6:
        error = error_real * (distancia_al_punto / distancia_real)
    else:
        error = np.zeros(2)

    # Histeresis: evita que tiemble entrando y saliendo de la tolerancia
    if en_meta:
        if distancia_al_punto > TOLERANCIA_REANUDAR_CM:
            en_meta = False
    elif distancia_al_punto <= TOLERANCIA_CM:
        en_meta = True

    if en_meta:
        reiniciar_pid()
        modo = "GIRAR"       # al salir de la meta, primero se alinea
        giro_inicio_t = None
        return 0.0, 0.0, error_real, 0.0

    Vx, Vy = pid_posicion(error)
    theta_deseada = math.atan2(Vy, Vx)

    if not theta_inicializada:
        theta_filtrada = theta
        theta_inicializada = True
    else:
        dtheta = normalizar_angulo(theta - theta_filtrada)
        theta_filtrada = normalizar_angulo(theta_filtrada + ALPHA_THETA * dtheta)

    error_frente = normalizar_angulo(theta_deseada - theta_filtrada)
    error_atras = normalizar_angulo(error_frente - math.pi)   # error usando la cara de atras
    V_mag = limitar(math.hypot(Vx, Vy), 0.0, vmax)
    if FRENADO_OPTIMO:
        # Velocidad maxima con la que todavia alcanza a frenar antes del punto
        V_mag = min(vmax, math.sqrt(2.0 * DECEL_FRENADO_CM_S2 * distancia_al_punto))

    # ---- Elegir cara (adelante / atras) con histeresis ----
    # Solo se cambia de cara mientras gira en sitio, no a media marcha.
    if not PERMITIR_REVERSA:
        sentido = 1
    elif modo == "GIRAR":
        if sentido == 1 and abs(error_atras) < abs(error_frente) - HISTERESIS_CARA_RAD:
            sentido = -1
        elif sentido == -1 and abs(error_frente) < abs(error_atras) - HISTERESIS_CARA_RAD:
            sentido = 1

    elif CAMBIO_CARA_EN_MARCHA:
        # Avanzando: si la pelota quedo del lado de la otra cara (se paso o la movieron),
        # cambia de cara y sigue sin detenerse a girar
        err_actual = error_frente if sentido == 1 else error_atras
        err_otra = error_atras if sentido == 1 else error_frente
        if abs(err_actual) >= ANGULO_REALINEAR_RAD and abs(err_otra) <= ANGULO_REALINEAR_RAD:
            sentido = -sentido

    error_theta = error_frente if sentido == 1 else error_atras

    # ---- Cambio de modo con histeresis ----
    if modo == "GIRAR" and abs(error_theta) <= alineado:
        modo = "AVANZAR"
        giro_inicio_t = None
    elif modo == "AVANZAR" and abs(error_theta) >= ANGULO_REALINEAR_RAD:
        modo = "GIRAR"

    # ---- Deteccion automatica de giro invertido ----
    if modo == "GIRAR" and AUTO_DETECTAR_GIRO:
        ahora = time.monotonic()
        signo = 1 if error_theta >= 0 else -1
        if giro_inicio_t is None or signo != giro_signo:
            # Si el error cambio de signo, solo se paso del angulo (no esta invertido)
            if giro_inicio_t is None:
                giro_inicio_t = ahora
            giro_signo = signo
            giro_min_err = abs(error_theta)
        else:
            giro_min_err = min(giro_min_err, abs(error_theta))
            # Invertido = el error crece hacia el MISMO lado
            crece = abs(error_theta) > giro_min_err + UMBRAL_GIRO_MAL_RAD
            tarda = ahora - giro_inicio_t > TIEMPO_GIRO_MAX_S
            if crece or tarda:
                INVERTIR_GIRO = not INVERTIR_GIRO
                aviso_giro = f"Giro invertido detectado -> INVERTIR_GIRO = {INVERTIR_GIRO}"
                print(aviso_giro + "  (puedes dejarlo fijo en los parametros)")
                giro_inicio_t = ahora
                giro_min_err = abs(error_theta)

    if modo == "GIRAR":
        # Gira en sitio hacia el lado mas corto, sin avanzar.
        # Puede dar la vuelta que haga falta.
        V = 0.0
        w_mag = limitar(kp_ang * abs(error_theta), VEL_GIRO_MIN_RAD_S, VEL_GIRO_MAX_RAD_S)
        w = math.copysign(w_mag, error_theta)
    else:
        # Ya esta de frente: avanza y corrige suave el angulo en curva.
        exceso = abs(error_theta) - ZONA_MUERTA_ANGULAR_RAD
        if exceso <= 0.0:
            w = 0.0
        else:
            w = limitar(kp_ang * math.copysign(exceso, error_theta),
                        -VEL_ANGULAR_MAX_RAD_S, VEL_ANGULAR_MAX_RAD_S)
        V_mag = max(V_mag, VEL_LINEAL_MIN_CM_S)   # no se atora en los ultimos cm
        V = sentido * V_mag * max(0.0, math.cos(error_theta))

    if INVERTIR_GIRO:
        w = -w

    # Cinematica diferencial
    izquierda = (V - L * w) / R
    derecha = (V + L * w) / R

    # Si una rueda se pasa del maximo, se recorta primero la velocidad lineal
    # y se conserva el giro: asi sigue corrigiendo el rumbo aun yendo rapido.
    giro_ruedas = abs(L * w) / R
    if giro_ruedas > VEL_RUEDA_MAX_RAD_S:
        w = math.copysign(VEL_RUEDA_MAX_RAD_S * R / L, w)
        giro_ruedas = VEL_RUEDA_MAX_RAD_S
    V_max_disp = (VEL_RUEDA_MAX_RAD_S - giro_ruedas) * R
    V = limitar(V, -V_max_disp, V_max_disp)
    izquierda = (V - L * w) / R
    derecha = (V + L * w) / R

    # ---- APLICAR CORRECCION DE SENTIDO ----
    if INVERTIR_MOTOR_IZQUIERDO:
        izquierda = -izquierda
    if INVERTIR_MOTOR_DERECHO:
        derecha = -derecha

    return izquierda, derecha, error_real, error_theta

def velocidad_enviada(izq, der):
    """Convierte las velocidades de rueda ya enviadas a (V cm/s, w rad/s) en el marco de la imagen."""
    if INVERTIR_MOTOR_IZQUIERDO:
        izq = -izq
    if INVERTIR_MOTOR_DERECHO:
        der = -der
    V = (izq + der) / 2.0 * R
    w = (der - izq) * R / (2.0 * L)
    if INVERTIR_GIRO:
        w = -w
    return V, w

def estado_control(error_theta):
    if en_meta:
        return "EN META"
    cara = "ADELANTE" if sentido == 1 else "REVERSA"
    if modo == "GIRAR":
        return f"GIRANDO EN SITIO ({cara})"
    if abs(error_theta) <= ZONA_MUERTA_ANGULAR_RAD:
        return f"RECTO {cara}"
    return f"AVANZANDO {cara} (CORRIGE EN CURVA)"

def enviar_bt(bt, izquierda, derecha):
    izquierda = limitar(izquierda, -VEL_RUEDA_MAX_RAD_S, VEL_RUEDA_MAX_RAD_S)
    derecha = limitar(derecha, -VEL_RUEDA_MAX_RAD_S, VEL_RUEDA_MAX_RAD_S)
    mensaje = f"{izquierda:.2f},{derecha:.2f}\n"
    bt.write(mensaje.encode("ascii"))

# ============================================================
# 5. BUCLE PRINCIPAL
# ============================================================

def principal():
    global en_meta, modo, giro_inicio_t

    if PIXELES_POR_CM <= 0 or R <= 0 or L <= 0:
        raise ValueError("PIXELES_POR_CM, R y L deben ser positivos")

    global fase_juego
    detectores = (crear_detector_aruco(), crear_detector_aruco(tolerante=True))
    cargar_color()
    cargar_porteria()

    # CAP_DSHOW en Windows abre la camara mas rapido y con menos retraso
    camara = cv2.VideoCapture(CAMARA, cv2.CAP_DSHOW)
    if not camara.isOpened():
        camara = cv2.VideoCapture(CAMARA)
    if not camara.isOpened():
        raise RuntimeError("No se pudo abrir la camara")
    # Menos retraso de imagen = puede ir mas rapido sin oscilar
    camara.set(cv2.CAP_PROP_FOURCC, cv2.VideoWriter_fourcc(*"MJPG"))
    camara.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
    camara.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)
    camara.set(cv2.CAP_PROP_FPS, 60)
    camara.set(cv2.CAP_PROP_BUFFERSIZE, 1)   # usar siempre el cuadro mas nuevo

    crear_calibracion()

    bt = None
    try:
        bt = serial.Serial(PUERTO_COM, BAUDIOS, timeout=0.1, write_timeout=0.1)
        time.sleep(2.0)

        ultimo_envio = time.monotonic() - PERIODO_BT_S
        vio_marcador_antes = False
        ultima_vista = None
        meta = None                  # posicion (filtrada) de la pelota
        radio_pelota_px = 0.0        # radio (filtrado) de la pelota
        ultima_pelota = None
        ultima_esquina = None        # ultima posicion del ArUco (para buscarlo ampliado si se pierde)
        vel_pelota = np.zeros(2)     # velocidad estimada de la pelota (px/s)
        pelota_anterior = None       # (posicion, tiempo) del cuadro anterior
        t_cuadro = time.monotonic()
        fps = 0.0
        historial_aruco = []         # 1 = detectado, 0 = no (para el % en pantalla)

        # Lo que el control pide (objetivo) y lo que realmente se envia (con rampa)
        objetivo_izq = objetivo_der = 0.0
        enviado_izq = enviado_der = 0.0

        while True:
            correcto, imagen = camara.read()
            if not correcto:
                break

            ahora = time.monotonic()
            fps += 0.1 * (1.0 / max(ahora - t_cuadro, 1e-3) - fps)
            t_cuadro = ahora
            cruda = imagen.copy()    # copia limpia: los dibujos verdes no deben confundir al filtro
            leer_calibracion()
            buscar_cerca = ultima_esquina if (ultima_vista is not None and ahora - ultima_vista < 1.0) else None
            seleccionado, esquinas, ids, metodo = detectar_robot(detectores, cruda, buscar_cerca)
            if ids is not None and len(esquinas) > 0:
                cv2.aruco.drawDetectedMarkers(imagen, esquinas, ids)
            if seleccionado is not None:
                ultima_esquina = seleccionado
            historial_aruco = (historial_aruco + [1 if seleccionado is not None else 0])[-90:]
            tasa = 100 * sum(historial_aruco) / len(historial_aruco)

            # ---- Deteccion de la pelota verde ----
            centro_robot = radio_robot = None
            if seleccionado is not None:
                pts = seleccionado.reshape(4, 2)
                centro_robot = pts.mean(axis=0)
                lado_px = np.mean([np.linalg.norm(pts[i] - pts[(i + 1) % 4]) for i in range(4)])
                # Zona ignorada = cuerpo del carrito. Si fuera mas grande, al acercarse
                # borraria parte de la pelota y el carrito creeria que sigue lejos.
                radio_robot = lado_px / 2 * FACTOR_FRENTE_CARRITO * FACTOR_ZONA_ROBOT
            seguir = meta if (ultima_pelota is not None and ahora - ultima_pelota <= 1.0) else None
            pelota, mascara = detectar_pelota(cruda, centro_robot, radio_robot or 0, seguir)

            if pelota is not None:
                centro_p, radio_p = pelota
                if meta is None or ultima_pelota is None or ahora - ultima_pelota > TIEMPO_PERDIDA_PELOTA_S:
                    meta = centro_p.copy()
                    radio_pelota_px = radio_p
                else:
                    meta = meta + ALPHA_PELOTA * (centro_p - meta)
                    radio_pelota_px += ALPHA_PELOTA * (radio_p - radio_pelota_px)
                ultima_pelota = ahora
                # Velocidad de la pelota (filtrada) para predecir hacia donde va
                if pelota_anterior is not None and 0 < ahora - pelota_anterior[1] < 0.3:
                    v_inst = (meta - pelota_anterior[0]) / (ahora - pelota_anterior[1])
                    vel_pelota += 0.3 * (v_inst - vel_pelota)
                else:
                    vel_pelota = np.zeros(2)
                pelota_anterior = (meta.copy(), ahora)
                cv2.circle(imagen, tuple(centro_p.astype(int)), int(radio_p), (255, 0, 255), 2)
            pelota_valida = (meta is not None and ultima_pelota is not None
                             and ahora - ultima_pelota <= TIEMPO_PERDIDA_PELOTA_S)

            if centro_robot is not None:
                cv2.circle(imagen, tuple(centro_robot.astype(int)), int(radio_robot), (120, 120, 120), 1)

            if seleccionado is not None and not pelota_valida:
                # Se ve el carrito pero no la pelota: alto
                ultima_vista = ahora
                reiniciar_pid()
                en_meta = False
                modo = "GIRAR"
                giro_inicio_t = None
                objetivo_izq = objetivo_der = 0.0
                cv2.putText(imagen, "SIN PELOTA VERDE: ALTO",
                            (10, 25), cv2.FONT_HERSHEY_SIMPLEX, .6, (0, 0, 255), 2)

            elif seleccionado is not None:
                ultima_vista = ahora
                if not vio_marcador_antes:
                    reiniciar_pid()
                    vio_marcador_antes = True

                robot, frente, theta = obtener_pose_aruco(seleccionado)
                robot_medido = robot.copy()

                # ---- Compensar el retraso: donde estara el carrito cuando le llegue el comando ----
                if LATENCIA_S > 0:
                    V_act, w_act = velocidad_enviada(enviado_izq, enviado_der)
                    th_medio = theta + w_act * LATENCIA_S / 2
                    robot = robot + V_act * LATENCIA_S * PIXELES_POR_CM * np.array(
                        [math.cos(th_medio), -math.sin(th_medio)])
                    theta = normalizar_angulo(theta + w_act * LATENCIA_S)

                # Distancia de parada = centro->frente del carrito + radio de la pelota + holgura
                pts = seleccionado.reshape(4, 2)
                lado_aruco_px = np.mean([np.linalg.norm(pts[i] - pts[(i + 1) % 4]) for i in range(4)])
                frente_px = lado_aruco_px / 2 * FACTOR_FRENTE_CARRITO
                distancia_parada_cm = (frente_px + radio_pelota_px) / PIXELES_POR_CM + HOLGURA_CM

                # ---- Intercepcion: apuntar a donde va a estar la pelota ----
                objetivo = meta
                vel_max = angulo_alineado = None
                vel_cm = np.linalg.norm(vel_pelota) / PIXELES_POR_CM
                if PREDECIR_PELOTA and vel_cm > VEL_MIN_PELOTA_CM_S and porteria is None:
                    dist_cm = np.linalg.norm(meta - robot) / PIXELES_POR_CM
                    t_llegada = min(LATENCIA_S + dist_cm / VEL_LINEAL_MAX_CM_S, MAX_PREDICCION_S)
                    alto_img, ancho_img = imagen.shape[:2]
                    objetivo = meta + vel_pelota * t_llegada
                    objetivo = np.array([limitar(objetivo[0], 0, ancho_img - 1),
                                         limitar(objetivo[1], 0, alto_img - 1)])
                    cv2.circle(imagen, tuple(objetivo.astype(int)), 6, (0, 0, 255), -1)   # punto predicho (rojo)
                    cv2.line(imagen, tuple(meta.astype(int)), tuple(objetivo.astype(int)), (0, 0, 255), 1)

                # ---- Con porteria: colocarse detras de la pelota y empujarla ----
                hay_gol = False
                if porteria is not None:
                    objetivo, dist_par, vel_max, angulo_alineado, puntos = plan_porteria(
                        robot, meta, radio_pelota_px, frente_px, robot_medido)
                    if objetivo is None:
                        hay_gol = True
                    else:
                        distancia_parada_cm = dist_par
                    for nombre, color_p in (("preparacion", (0, 165, 255)), ("rodeo", (255, 255, 255)),
                                            ("adelante", (0, 255, 0))):
                        if nombre in puntos:
                            cv2.circle(imagen, tuple(puntos[nombre].astype(int)), 5, color_p, -1)
                    if "centro_port" in puntos:
                        cv2.line(imagen, tuple(meta.astype(int)), tuple(puntos["centro_port"].astype(int)),
                                 (0, 165, 255), 1)

                if hay_gol:
                    reiniciar_pid()
                    objetivo_izq = objetivo_der = 0.0
                    error = np.array([meta[0] - robot[0], robot[1] - meta[1]]) / PIXELES_POR_CM
                    error_theta = 0.0
                else:
                    objetivo_izq, objetivo_der, error, error_theta = calcular_velocidades_ruedas(
                        robot, theta, objetivo, distancia_parada_cm, vel_max, angulo_alineado,
                        KP_THETA_EMPUJE if porteria is not None else None
                    )
                # Contorno del frente del carrito (para ver donde va a tocar la pelota)
                cv2.circle(imagen, tuple(robot.astype(int)), int(frente_px), (255, 200, 0), 1)

                p = tuple(robot.astype(int))
                f = tuple(frente.astype(int))
                t = tuple(meta.astype(int))
                cv2.line(imagen, p, f, (0, 255, 255), 2)          # frente (amarillo)
                if sentido == -1:
                    atras = tuple((2 * robot - frente).astype(int))
                    cv2.line(imagen, p, atras, (255, 0, 255), 2)  # cara activa en reversa (morado)
                cv2.line(imagen, p, t, (140, 140, 140), 1)

                if porteria is not None:
                    # En modo porteria el objetivo no es la pelota: medir hasta la pelota
                    dist_pelota_cm = np.linalg.norm(meta - robot_medido) / PIXELES_POR_CM
                    hueco_cm = dist_pelota_cm - (frente_px + radio_pelota_px) / PIXELES_POR_CM
                else:
                    dist_pelota_cm = np.linalg.norm(error)
                    hueco_cm = dist_pelota_cm - distancia_parada_cm + HOLGURA_CM
                cv2.putText(imagen, f"Pelota a {dist_pelota_cm:.1f} cm  (hueco {hueco_cm:.1f} cm)",
                            (10, 25), cv2.FONT_HERSHEY_SIMPLEX, .55, (255, 255, 0), 2)
                cv2.putText(imagen, f"Angulo: {math.degrees(theta_filtrada):.1f}  Error angular: {math.degrees(error_theta):.1f}",
                            (10, 50), cv2.FONT_HERSHEY_SIMPLEX, .55, (255, 255, 0), 2)
                cv2.putText(imagen, f"Ruedas: {enviado_izq:.2f}, {enviado_der:.2f} rad/s",
                            (10, 75), cv2.FONT_HERSHEY_SIMPLEX, .55, (255, 255, 0), 2)

                est = "QUIETO" if hay_gol else estado_control(error_theta)
                if porteria is not None:
                    texto_fase = {"POSICIONAR": "COLOCANDOSE DETRAS DE LA PELOTA" + (" (rodeandola)" if rodeando else ""),
                                  "EMPUJAR": "EMPUJANDO A LA PORTERIA",
                                  "GOL": "GOL!"}[fase_juego]
                    cv2.putText(imagen, texto_fase, (10, 125), cv2.FONT_HERSHEY_SIMPLEX, .6,
                                (0, 255, 0) if fase_juego == "GOL" else (0, 165, 255), 2)
                if est.startswith("RECTO") or est in ("EN META", "QUIETO"):
                    color_est = (0, 255, 0)
                elif "AVANZANDO" in est:
                    color_est = (0, 200, 255)
                else:
                    color_est = (0, 0, 255)
                cv2.putText(imagen, f"Estado: {est}",
                            (10, 100), cv2.FONT_HERSHEY_SIMPLEX, .55, color_est, 2)
                if aviso_giro:
                    cv2.putText(imagen, aviso_giro,
                                (10, 150), cv2.FONT_HERSHEY_SIMPLEX, .5, (0, 0, 255), 2)

            else:
                perdido_hace = (ahora - ultima_vista) if ultima_vista is not None else float("inf")

                if perdido_hace > TIEMPO_PERDIDA_S:
                    # Perdida real: detenerse
                    reiniciar_pid()
                    vio_marcador_antes = False
                    en_meta = False
                    modo = "GIRAR"
                    giro_inicio_t = None
                    objetivo_izq = objetivo_der = 0.0

                    if ids is not None:
                        cv2.putText(imagen, f"ARUCO DETECTADO, PERO NO EL ID {ID_ROBOT}: ALTO",
                                    (10, 25), cv2.FONT_HERSHEY_SIMPLEX, .6, (0, 100, 255), 2)
                    else:
                        cv2.putText(imagen, "SIN MARCADORES: ALTO",
                                    (10, 25), cv2.FONT_HERSHEY_SIMPLEX, .6, (0, 0, 255), 2)
                else:
                    # Parpadeo de deteccion: se mantiene el ultimo comando
                    cv2.putText(imagen, "MARCADOR PERDIDO MOMENTANEAMENTE",
                                (10, 25), cv2.FONT_HERSHEY_SIMPLEX, .6, (0, 200, 255), 2)

            # ---- Envio con rampa de aceleracion ----
            if ahora - ultimo_envio >= PERIODO_BT_S:
                dt_envio = min(ahora - ultimo_envio, 0.2)
                max_cambio = ACEL_RUEDA_MAX_RAD_S2 * dt_envio
                enviado_izq = rampa(enviado_izq, objetivo_izq, max_cambio)
                enviado_der = rampa(enviado_der, objetivo_der, max_cambio)
                enviar_bt(bt, enviado_izq, enviado_der)
                ultimo_envio = ahora

            if pelota_valida:
                cv2.circle(imagen, tuple(meta.astype(int)), 6, (255, 255, 0), -1)
            # ---- Porteria ----
            if porteria is not None:
                color_port = (0, 255, 0) if fase_juego == "GOL" else (255, 255, 255)
                cv2.rectangle(imagen, porteria[:2], porteria[2:], color_port, 2)
                cv2.putText(imagen, "GOL!" if fase_juego == "GOL" else "PORTERIA",
                            (porteria[0], max(15, porteria[1] - 8)), cv2.FONT_HERSHEY_SIMPLEX,
                            1.0 if fase_juego == "GOL" else .5, color_port, 2)
            if dibujando is not None:
                cv2.rectangle(imagen, dibujando[:2], dibujando[2:], (0, 255, 255), 1)
            cv2.putText(imagen, f"{fps:.0f} FPS", (imagen.shape[1] - 80, 25),
                        cv2.FONT_HERSHEY_SIMPLEX, .55, (0, 255, 0) if fps >= 25 else (0, 0, 255), 2)
            cv2.putText(imagen, f"ArUco detectado: {tasa:.0f}% de cuadros" + (f" ({metodo})" if metodo and metodo != "normal" else ""),
                        (10, imagen.shape[0] - 32), cv2.FONT_HERSHEY_SIMPLEX, .45,
                        (0, 255, 0) if tasa >= 90 else (0, 200, 255), 1)
            if aviso_color and ahora - aviso_color_t < 3.0:
                cv2.putText(imagen, aviso_color, (10, imagen.shape[0] - 12),
                            cv2.FONT_HERSHEY_SIMPLEX, .5, (0, 255, 0), 2)
            else:
                cv2.putText(imagen, "Arrastra: porteria | Clic der: borrarla | Clic en pelota: color",
                            (10, imagen.shape[0] - 12), cv2.FONT_HERSHEY_SIMPLEX, .45, (255, 255, 255), 1)
            cv2.imshow(VENTANA, imagen)
            mostrar_calibracion(cruda, mascara, pelota)
            if MOSTRAR_MASCARA:
                cv2.imshow("Mascara Verde", mascara)

            if cv2.waitKey(1) & 0xFF == ord("q"):
                break
    finally:
        if bt is not None and bt.is_open:
            try:
                enviar_bt(bt, 0, 0)
                bt.flush()
            finally:
                bt.close()
        camara.release()
        cv2.destroyAllWindows()

if __name__ == "__main__":
    principal()
```

</details>

---

## 6. Parámetros que se pueden ajustar

| Parámetro | Dónde | Valor | Cuándo cambiarlo |
|---|---|---|---|
| `PUERTO_COM` | Python | `"COM4"` | Poner el puerto saliente de `BMO` |
| `CAMARA` | Python | `0` | Si se abre otra cámara, probar `1`, `2`… |
| `PIXELES_POR_CM` | Python | medir | Medir en la pista un objeto de tamaño conocido |
| `L` / `R` | Python | `15.0` / `5.0` | Distancia entre ruedas y radio de la rueda reales (cm) |
| `VEL_RUEDA_MAX_RAD_S` | Python **y** ESP32 | `10.0` | Debe ser igual en los dos programas |
| `INVERTIR_MOTOR_IZQUIERDO` / `DERECHO` | Python | `True` / `False` | Si un motor gira al revés |
| `VERDE_BAJO` / `VERDE_ALTO` | Python | `[72,165,131]` / `[93,255,255]` | Si no detecta la pelota (o hacer clic sobre ella) |
| `LATENCIA_S` | Python | `0.3` | Subir si golpea la pelota; bajar si frena lejos |
| `HOLGURA_CM` | Python | `0.8` | Espacio que deja con la pelota al llegar |
| `VEL_EMPUJE_CM_S` | Python | `20.0` | Bajar si la pelota se escapa al empujar |
| `PWM_MIN_MOVER` | ESP32 | `100` | Potencia mínima con la que arrancan los motores |

---

## 7. Puesta en marcha

1. Cargar el firmware al ESP32 y emparejarlo con la computadora como `BMO` ([Etapa 1](#etapa-1--comunicar-la-computadora-con-el-carrito)).
2. Escribir el puerto saliente en `PUERTO_COM`.
3. Fijar la cámara sobre la pista y medir `PIXELES_POR_CM`, `L` y `R`.
4. Pegar el ArUco ID 50 encima del carrito, plano y sin reflejos.
5. Ejecutar el programa en Python y comprobar que detecta el ArUco (porcentaje abajo ≥ 90 %) y la pelota. Si no la detecta, hacer clic sobre ella.
6. Dibujar la portería con el mouse.
7. Presionar `q` para terminar.

---

## 8. Seguridad

| Mecanismo | Qué evita |
|---|---|
| El ESP32 se detiene si pasan 400 ms sin órdenes | Que el carrito siga avanzando si se corta el Bluetooth |
| Alto si se pierde el ArUco (más de 0.4 s) o la pelota (más de 0.3 s) | Que se mueva sin saber dónde está |
| Rampa de aceleración y límites de velocidad | Cambios bruscos y velocidades excesivas |
| Envío de `0,0` al cerrar el programa | Que quede en movimiento al terminar |

---

## 9. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| Avanzaba a tirones y se pasaba del punto | Iba a máxima velocidad hasta el final | Frenado según la distancia y rampa de aceleración |
| Se quedaba girando sin alinearse | El giro estaba invertido | Detección automática del giro invertido |
| Daba media vuelta con el objetivo detrás | Solo usaba la cara de adelante | Uso de las dos caras (reversa) |
| Se detenía lejos de la pelota | Distancia de parada fija | Parada calculada con el tamaño del carrito y de la pelota |
| Empujaba la pelota al llegar | La zona que se ignora alrededor del carrito tapaba parte de la pelota | Zona del tamaño del carrito y margen de 0.8 cm |
| No detectaba el ArUco ID 50 | El diccionario `DICT_4X4_50` solo llega al ID 49 | Cambio a `DICT_4X4_100` |
| Confundía el contorno del ArUco con la pelota | El contorno se dibujaba en verde antes de buscar la pelota | Buscar la pelota en una copia limpia de la imagen |
| El ArUco se perdía a ratos | Reflejos, sombras y movimiento | Búsqueda con más contraste y en la última zona conocida; imprimir en papel mate |
| Los motores no arrancaban a baja velocidad | La potencia no vencía la fricción | PWM mínimo de 100 en el ESP32 |
| La pelota se escapaba de lado al empujar | Corrección de dirección muy suave | Corrección más fuerte mientras empuja |

---

## 10. Conclusiones

- Dividir el trabajo entre la **computadora** (ver y decidir) y el **ESP32** (mover los motores) permitió mejorar el comportamiento del carrito sin reprogramar el microcontrolador.
- Un protocolo sencillo por Bluetooth (`izquierda,derecha`) fue suficiente para controlar el carrito 50 veces por segundo.
- Lo que más influyó en el resultado fue la **calibración** (escala de la cámara, sentido de los motores y color de la pelota) y **compensar el retraso** entre la cámara y los motores.
- El sistema es seguro: si pierde el marcador, la pelota o la comunicación, el carrito se detiene.