# Módulo RGB

El LED RGB parpadea alternando entre Rojo, Verde, Azul y Amarillo.  
Tu misión: **mantener pulsado** el botón Principal hasta que el color coincida con la siguiente información. Suerte Jugador! 

| Código     | Dificultad | Color objetivo | Descripción                         |
|------------|------------|----------------|-------------------------------------|
| 1          | Fácil      | 🔴 Rojo        | Suelta cuando veas rojo.            |
| 2          | Medio      | 🟢 Verde       | Suelta cuando veas verde.           |
| 3          | Difícil    | 🔵 Azul        | Suelta cuando veas azul.            |

> Si sueltas en otro color, perdes una vida ❤️.

---

## Flujo de juego

1. El sistema enciende el LED RGB, una vez seleccionada la dificultad con el Botón Principal.  
2. El Cerebro (Jugador 1) mira la Wiki para saber el **color objetivo**.  
3. El Valiente (Jugador 2) presiona el **botón del color** y lo suelta al ver el color correcto.  
4. Si acierta, pasa al siguiente módulo; si falla, pierde una vida.