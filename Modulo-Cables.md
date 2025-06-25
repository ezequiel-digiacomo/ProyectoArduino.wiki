# ✂️ Módulo Cables

En este módulo aparecen varios cables de colores. Tu tarea es **cortar** los cables correctos . ¡Un error y la bomba explota! 💥 Suerte Jugador!
Orden en que se encuentran los cables actualmente: 🔴 Rojo  ⚫ Negro  ⚪ Blanco  🔵 Azul

## 📋 Secuencias de Corte

### Dificultad 1:

| Código | Secuencia (de izquierda → derecha)|
|--------|-----------------------------------|
|   0    | 🔴 Rojo → ⚫ Negro |
|   1    | ⚫ Negro → 🔵 Azul |
|   2    | 🔵 Azul → 🔴 Rojo  |
|   3    | ⚪ Blanco → 🔴 Rojo|

---

### Dificultad 2:

| Código | Secuencia (de izquierda → derecha)|
|--------|-----------------------------------|
|   0    | 🔴 Rojo → ⚫ Negro → ⚪ Blanco |
|   1    | ⚫ Negro → 🔵 Azul → 🔴 Rojo   |
|   2    | 🔵 Azul → 🔴 Rojo → ⚪ Blanco  |
|   3    | ⚪ Blanco → 🔴 Rojo → ⚫ Negro |

---

### Dificultad 3:

| Código | Secuencia (de izquierda → derecha)  |
|--------|-------------------------------------|
|   0    | 🔴 Rojo → ⚫ Negro → ⚪ Blanco → 🔵 Azul|
|   1    | ⚫ Negro → 🔵 Azul → 🔴 Rojo → ⚪ Blanco|
|   2    | 🔵 Azul → 🔴 Rojo → ⚪ Blanco → ⚫ Negro|
|   3    | ⚪ Blanco → 🔴 Rojo → ⚫ Negro → 🔵 Azul|

---

> Si cortas el cable incorrecto, ¡BOOM! 💣

## Flujo de juego

1. El Cerebro (Jugador 1) mira la Wiki para saber que Cable cortar.
2. El Valiente (Jugador 2) cortar el Cable correspondiente.  
3. Suerte Jugador!, Si falla… ¡BOOM! 💣