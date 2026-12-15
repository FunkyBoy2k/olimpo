# Eco: rootear el Echo Dot 5

- Modelo: Echo Dot 5ª generación, **C2N6L4** ("cannoli").
- Proyecto: [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist), con su [guía del cannoli](https://github.com/Gamer92000/echo-dot-assist/blob/main/devices/cannoli/README.md) y el [reporte de una instalación completa (issue 213)](https://github.com/Gamer92000/echo-dot-assist/issues/213).
- El soporte del cannoli sigue en progreso y se instala a mano.

## Pasos

1. Despegar la base de goma y sacar los 4 tornillos Torx.
2. Soldar tres cables de un USB con datos a la matriz J9 de 3×3, que está bajo la pata de goma:
   - tierra: el punto central
   - D−: justo debajo
   - D+: la esquina inferior izquierda
3. Aislar el cable rojo de 5 V. **Nunca conectes +5 V a los puntos de prueba.** El Echo se alimenta solo con su adaptador.
4. Entrar en fastboot manteniendo el botón de acción al encender, y leer los eFuses antes de flashear.
5. Flashear con firebreak desde el repositorio clonado, no desde PyPI.
6. Agregar el Echo a Home Assistant como satélite de voz por el puerto 26053.
7. **Dejar los cables soldados**: son la única forma de recuperarlo si se rompen las dos particiones.

## Palabra de activación

El motor de Amazon mantiene "Alexa", "Echo" o "Computer". Si la versión para el cannoli permite usar openWakeWord, se puede usar "Hey Jarvis" o entrenar "Hey Hermes".
