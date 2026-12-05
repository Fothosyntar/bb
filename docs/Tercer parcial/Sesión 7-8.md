# Bitácora universitaria — Ingeniería Mecatrónica

**Autora:** Carmen Leyva López  
**Asignatura:** Introducción a la Mecatrónica

---

## Índice

- [Sesión 7 — Control PID](#sesión-7--control-pid)
  1. [¿Qué es controlar?](#1-qué-es-controlar)
  2. [El controlador PID](#2-el-controlador-pid)
  3. [P — Proporcional](#3-p--proporcional)
  4. [I — Integral](#4-i--integral)
  5. [D — Derivativa](#5-d--derivativa)
  6. [Resumen](#6-resumen)
- [Sesión 8 — Detección de marcadores ArUco y control PID](#sesión-8--detección-de-marcadores-aruco-y-control-pid)
  1. [Objetivo](#1-objetivo)
  2. [Conceptos clave](#2-conceptos-clave)
  3. [Cómo funciona el programa](#3-cómo-funciona-el-programa)
  4. [Código](#4-código)
  5. [Resultados](#5-resultados)
  6. [Conclusiones](#6-conclusiones)

---

## Sesión 7 — Control PID

| Campo | Detalle |
| :--- | :--- |
| **Fecha** | 30 de noviembre de 2026 |
| **Tema** | Qué significa controlar un sistema y cómo funciona un controlador PID |

### 1. ¿Qué es controlar?

**Controlar** es lograr que un sistema haga lo que queremos y que lo siga haciendo aunque algo lo intente desviar. Por ejemplo, mantener un motor a cierta velocidad aunque cambie la carga, o mantener un carrito sobre una línea aunque el piso no sea parejo.

Para eso se usan dos ideas:

> **Error** = lo que quiero − lo que tengo
>
> **Controlador** = la regla que decide **cuánto** corregir según ese error.

Un ejemplo cotidiano: al manejar, el error es qué tan lejos estás del centro de tu carril, y tú eres el controlador que decide cuánto girar el volante.

Explicación del PID en clase:

![Explicación del PID en el pizarrón](../recursos/imgs/pizarron.png)

### 2. El controlador PID

PID son las siglas de sus tres partes. Cada una mira el error de una forma distinta:

| Parte | Mira… | En palabras sencillas |
| :--- | :--- | :--- |
| **P** — Proporcional | el error **de ahora** | ¿Qué tan lejos estoy? |
| **I** — Integral | el error **acumulado** | ¿Cuánto tiempo llevo sin llegar? |
| **D** — Derivativa | qué tan **rápido cambia** el error | ¿Me estoy acercando demasiado rápido? |

La salida del controlador es la suma de las tres, cada una multiplicada por su ganancia (K<sub>p</sub>, K<sub>i</sub>, K<sub>d</sub>), que indica cuánto pesa cada parte:

```text
salida = Kp · error  +  Ki · (error acumulado)  +  Kd · (cambio del error)
```

### 3. P — Proporcional

**Qué hace:** corrige en proporción al error de este momento.

- Error grande → corrección fuerte.
- Error pequeño → corrección suave.
- Error cero → no corrige.

**Ejemplo:** quieres que un motor gire a 1000 rpm.
- Si va a 500 rpm (error de 500), el controlador manda un PWM alto.
- Si va a 950 rpm (error de 50), manda un PWM más bajo.

**Al ajustar K<sub>p</sub>:**
- Si lo subes, el sistema reacciona más rápido y con más fuerza.
- Si lo subes demasiado, se pasa de la meta, regresa, se vuelve a pasar… es decir, **oscila**, y puede volverse inestable.

| Ventajas | Desventajas |
| :--- | :--- |
| Fácil de entender y de programar | Casi siempre deja un **error final** (error en estado estacionario): se acerca a la meta pero no llega exacto |
| Responde de inmediato al error | |

### 4. I — Integral

**Qué hace:** va **sumando el error a lo largo del tiempo**. Si el sistema lleva rato sin llegar a la meta, esa suma crece y la corrección aumenta poco a poco hasta que el error desaparece.

**Ejemplo cotidiano:** si al manejar un viento lateral te empuja siempre hacia un lado, poco a poco vas dejando el volante un poco más girado hasta compensarlo.

**Para qué sirve:** le da **memoria** al controlador y elimina el error final que la parte P deja.

**Cuidado con un K<sub>i</sub> alto:**
- **Sobreimpulso** (*overshoot*): se pasa bastante de la meta antes de estabilizarse.
- Puede **oscilar** y tardar más en estabilizarse.
- **Saturación** (*windup*): si el error dura mucho, la suma crece demasiado y después el sistema tarda en reaccionar.

### 5. D — Derivativa

**Qué hace:** mira **qué tan rápido cambia el error** y actúa como un freno.

- Si el error cambia muy rápido, frena el movimiento.
- Al acercarse a la meta, suaviza la llegada para no pasarse.

**Ejemplo cotidiano:** al estacionarte, frenas antes de llegar a la pared porque ves que te acercas rápido, no cuando ya la tocaste.

**Para qué sirve:** se **anticipa** a lo que va a pasar, reduce el sobreimpulso y hace la respuesta más suave.

**Desventaja:** es muy sensible al **ruido del sensor**. Pequeñas variaciones en la lectura se ven como cambios rápidos y el controlador reacciona de forma brusca.

### 6. Resumen

| Parte | Qué aporta | Si se sube demasiado |
| :--- | :--- | :--- |
| **P** | Rapidez: reacciona directo al error | Oscila y puede volverse inestable |
| **I** | Precisión: elimina el error final | Se pasa de la meta, oscila y puede saturarse |
| **D** | Suavidad: frena y amortigua el movimiento | Reacciona de forma brusca por el ruido del sensor |

---

## Sesión 8 — Detección de marcadores ArUco y control PID

| Campo | Detalle |
| :--- | :--- |
| **Fecha** | 6 de noviembre de 2026 |
| **Tema** | Seguimiento visual con marcadores ArUco y cálculo del error |

### 1. Objetivo

Usar la cámara para **detectar un marcador ArUco en tiempo real**, medir qué tan lejos está del centro de la imagen (el error) y aplicar el control PID de la sesión anterior para calcular cómo habría que moverse para dejarlo centrado. Es el primer paso para que un robot pueda guiarse con la cámara.

### 2. Conceptos clave

- **Marcador ArUco:** un cuadro impreso en blanco y negro, parecido a un código QR, que la cámara reconoce con facilidad. Cada marcador tiene un **número de identificación (ID)**, así que se pueden distinguir varios al mismo tiempo. Se usó el diccionario `DICT_4X4_50` (marcadores de 4×4 cuadritos, IDs del 0 al 49).
- **Meta:** el centro de la imagen, en el punto `(320, 240)` (la imagen mide 640 × 480 píxeles).
- **Error:** la distancia entre la meta y el centro del marcador, por separado en cada eje:

  ```text
  Error X = 320 − (posición X del marcador)
  Error Y = 240 − (posición Y del marcador)
  ```

  Si el marcador está a la izquierda del centro, el error X es positivo; si está a la derecha, es negativo.
- **Control PID:** el de la [sesión 7](#sesión-7--control-pid). Aquí convierte el error en una **velocidad** (V<sub>x</sub>, V<sub>y</sub>) que indica hacia dónde y qué tan rápido habría que moverse. Se usaron las ganancias K<sub>p</sub> = 2.0, K<sub>i</sub> = 0.5 y K<sub>d</sub> = 1.0.

### 3. Cómo funciona el programa

En cada imagen de la cámara, el programa:

1. **Busca códigos QR** (opcional; dibuja su contorno y su centro).
2. **Busca marcadores ArUco** y dibuja su contorno y su ID.
3. **Calcula el centro del marcador** promediando sus cuatro esquinas.
4. **Calcula el error** entre el centro de la imagen y el centro del marcador.
5. **Mide el tiempo** transcurrido desde la imagen anterior, que se necesita para las partes I y D.
6. **Aplica el PID:**
   - **P:** el error actual.
   - **I:** suma el error multiplicado por el tiempo.
   - **D:** cuánto cambió el error, dividido entre el tiempo.
7. **Muestra los resultados:** el centro del marcador, una línea gris hasta la meta, el error en pantalla y las velocidades V<sub>x</sub> y V<sub>y</sub> en la terminal.

El programa se cierra con la tecla `q`.

### 4. Código

<details>
<summary><b>Ver código en Python (OpenCV)</b></summary>

```python
import cv2
import numpy as np
import time

# --- Configuración Inicial ---
# Coordenadas del centro de la pantalla (la meta)
mx, my = 320, 240

# Ganancias del PID (ajustables)
kp = 2.0  # Proporcional
ki = 0.5  # Integral
kd = 1.0  # Derivativa

# Variables para el cálculo del PID
error_x_ant = 0
error_y_ant = 0
integral_x = 0
integral_y = 0
anterior_tiempo = time.time()

# Inicialización de detectores
# Detector de QR (opcional, incluido en el código original)
qr_detector = cv2.QRCodeDetector()

# Detector de ArUco con diccionario 4x4 de 50 marcadores
aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

# Abrir cámara web
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("Error: No se pudo abrir la cámara")
    exit()

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # --- 1. Detección de QR (Opcional) ---
    data, points, _ = qr_detector.detectAndDecode(frame)
    if points is not None:
        pts = points.reshape(4, 2)
        cx, cy = np.mean(pts, axis=0).astype(int)
        # Dibujar QR
        cv2.polylines(frame, [pts.astype(int)], True, (0, 255, 0), 2)
        cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)
        cv2.putText(frame, f"QR: ({cx}, {cy})", (cx + 10, cy - 10),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)

    # --- 2. Detección de ArUco (Principal) ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)

    if ids is not None:
        # Dibujar todos los marcadores detectados
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id, corner in zip(ids.flatten(), corners):
            # Calcular el centro del marcador
            pts = corner.reshape(4, 2)
            cx, cy = np.mean(pts, axis=0).astype(int)

            # --- 3. Cálculo del Error ---
            # Error = Meta - Posición Actual
            error_x = mx - cx
            error_y = my - cy

            # --- 4. Cálculo del Tiempo ---
            actual_tiempo = time.time()
            dt = actual_tiempo - anterior_tiempo
            anterior_tiempo = actual_tiempo
            
            # Evitar división por cero si dt es muy pequeño
            if dt < 0.001: dt = 0.001

            # --- 5. Cálculo del PID ---
            
            # Componente Derivativo (D): Cambio en el error
            derivada_x = (error_x - error_x_ant) / dt
            derivada_y = (error_y - error_y_ant) / dt
            
            # Componente Integral (I): Acumulación del error
            integral_x += error_x * dt
            integral_y += error_y * dt

            # Componente Proporcional (P): Error actual
            # Fórmula: u(t) = Kp*e(t) + Ki*∫e(t)dt + Kd*de(t)/dt
            vx = (kp * error_x) + (kd * derivada_x) + (ki * integral_x)
            vy = (kp * error_y) + (kd * derivada_y) + (ki * integral_y)

            # Actualizar errores anteriores para la siguiente iteración
            error_x_ant = error_x
            error_y_ant = error_y

            # --- 6. Visualización ---
            
            # Dibujar centro del marcador
            cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)
            
            # Dibujar línea desde el centro de la pantalla al marcador
            cv2.line(frame, (mx, my), (cx, cy), (127, 127, 127), thickness=2, lineType=cv2.LINE_AA)
            
            # Mostrar ID y coordenadas
            cv2.putText(frame, f"ID {marker_id}: ({cx}, {cy})", 
                        (cx + 10, cy + 20), cv2.FONT_HERSHEY_SIMPLEX, 0.5, (255, 0, 0), 2)
            
            # Mostrar velocidad calculada en terminal
            print(f"ID: {marker_id} | Vx: {vx:.2f}, Vy: {vy:.2f} | Error X: {error_x}, Error Y: {error_y}")

    # Dibujar el punto central (Meta)
    cv2.circle(frame, (mx, my), 5, (255, 0, 255), -1)
    
    # Mostrar el error actual en la esquina superior izquierda
    cv2.putText(frame, f"Error X: {error_x}, Error Y: {error_y}", 
                (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1.0, (255, 0, 255), 2)

    # Mostrar frame
    cv2.imshow("ArUco PID Detector", frame)

    # Salir con la tecla 'q'
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Liberar recursos
cap.release()
cv2.destroyAllWindows()
```

</details>

### 5. Resultados

**Figura 1. Detección del marcador.** El programa reconoce el ArUco, dibuja un contorno verde alrededor de sus esquinas y muestra su ID.

![Detección inicial del marcador ArUco](../recursos/imgs/imagen.png)

**Figura 2. Centro del marcador.** Se muestran las coordenadas (cx, cy) del centro, calculadas como el promedio de las cuatro esquinas.

![Coordenadas del centro del marcador](../recursos/imgs/imagen%20(1).png)

**Figura 3. Línea hacia la meta.** La línea gris va del centro de la imagen al centro del marcador. Su largo y su dirección representan el error que hay que corregir.

![Línea entre el centro de la imagen y el marcador](../recursos/imgs/imagen%20(2).png)

**Figura 4. Salida en la terminal.** En tiempo real se ven las velocidades V<sub>x</sub> y V<sub>y</sub> que calcula el PID y los errores. Sirve para comprobar si las ganancias hacen que el error baje a cero.

![Velocidades y errores en la terminal](../recursos/imgs/imagen%20(3).png)

### 6. Conclusiones

- Se unió la **visión por computadora** con el **control**: el programa no solo ve el marcador, también sabe qué tan lejos está de la meta y calcula cómo corregirlo.
- El error se mide en píxeles por separado en X y en Y, y el PID lo convierte en una velocidad de corrección para cada eje.
- Ajustar bien K<sub>p</sub>, K<sub>i</sub> y K<sub>d</sub> es lo que hace que el movimiento sea suave y preciso, sin oscilar ni quedarse corto.