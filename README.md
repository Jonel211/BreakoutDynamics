# BreakoutDynamics 🧱

Clásico juego arcade estilo **Breakout** desarrollado en **Swift** utilizando únicamente **UIKit** y el motor de física **UIKit Dynamics** (`UIDynamicAnimator`), sin necesidad de motores externos como SpriteKit.

---

## 🎮 Características del Juego

* **Física con UIKit Dynamics:** Colisiones elásticas (`UICollisionBehavior`), gravedad (`UIGravityBehavior`), impulsos (`UIPushBehavior`) y rotación de escombros al destruir ladrillos (`UIDynamicItemBehavior`).
* **Ladrillos de doble resistencia:** Las dos filas superiores (color púrpura) requieren **2 impactos** para romperse, girando y cambiando a color cian en el primer golpe.
* **Sistema de Power-Ups:** 20% de probabilidad de que un ladrillo destruido suelte una cápsula rosa que expande el ancho de la paleta durante **10 segundos**.
* **Progresión infinita de niveles:** Al limpiar el tablero, avanzas al siguiente nivel aumentando la velocidad de la pelota en un **15%**.
* **Persistencia de Récord:** Guarda automáticamente la puntuación máxima (`High Score`) de forma local usando `UserDefaults`.
* **Controles táctiles fluidos:** Desliza (`UIPanGestureRecognizer`) para mover la paleta y toca (`UITapGestureRecognizer`) para lanzar la pelota o reiniciar la partida.

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Swift 5
* **Framework:** UIKit & UIKit Dynamics
* **Arquitectura:** Programmatic UI (Auto Layout por código, sin Storyboards para los elementos de juego)
* **Persistencia:** `UserDefaults`

---

## 🚀 Instalación y Ejecución

1. Clona este repositorio en tu Mac:
   ```bash
   git clone https://github.com/Jonel211/BreakoutDynamics.git

   ```

2. Abre el proyecto en Xcode:
    ```bash
    cd BreakoutDynamics
    open BreakoutDynamics.xcodeproj

    ```


3. Selecciona un simulador de iPhone (iOS 15.0 o superior recomendado) y presiona **`Cmd + R`** para compilar y jugar.

---

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.


---

<div align="center">

Dev [Jonel Villanueva](https://github.com/Jonel211)

</div>
