# ✂️ Módulo Cables

En este módulo aparecen varios cables de colores. Tu tarea es **cortar** los cables correctos . ¡Un error y la bomba explota! 💥 Suerte Jugador!
Orden en que se encuentran los cables actualmente: 🔴 Naranja ⚫ Verde 🟤 Marron 🔵 Azul

## 📋 Secuencias de Corte

### Dificultad 1:

| Código | Secuencia (de izquierda → derecha)|
|--------|-----------------------------------|
|   0    | 🟠 Naranja → 🟢 Verde |
|   1    | 🟢 Verde → 🔵 Azul |
|   2    | 🔵 Azul → 🟠 Naranja |
|   3    | 🟤 Marron → 🟠 Naranja |

---

### Dificultad 2:

| Código | Secuencia (de izquierda → derecha)|
|--------|-----------------------------------|
|   0    | 🟠 Naranja → 🟢 Verde → 🟤 Marron |
|   1    | 🟢 Verde → 🔵 Azul → 🟠 Naranja|
|   2    | 🔵 Azul → 🟠 Naranja → 🟤 Marron |
|   3    | 🟤 Marron → 🟠 Naranja → 🟢 Verde |

---

### Dificultad 3:

| Código | Secuencia (de izquierda → derecha)  |
|--------|-------------------------------------|
|   0    | 🟠 Naranja → 🟢 Verde → 🟤 Marron → 🔵 Azul|
|   1    | 🟢 Verde → 🔵 Azul → 🟠 Naranja → 🟤 Marron |
|   2    | 🔵 Azul → 🟠 Naranja → 🟤 Marron → 🟢 Verde |
|   3    | 🟤 Marron → 🟠 Naranja → 🟢 Verde → 🔵 Azul|

---

> Si cortas el cable incorrecto, ¡BOOM! 💣

## Flujo de juego

1. El Cerebro (Jugador 1) mira la Wiki para saber que Cable cortar.
2. El Valiente (Jugador 2) cortar el Cable correspondiente.  
3. Suerte Jugador!, Si falla… ¡BOOM! 💣