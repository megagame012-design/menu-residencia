# Menú Diario · Residencia

App web para ver el menú diario de la residencia (menú de invierno 26-27).

- Rotación semanal automática: **Basal 1 → Basal 2 → Basal 3 → Basal 1…** (cambia cada lunes; la semana del 30/11/2026 es Basal 1).
- Muestra la comida hasta las 16:00, la cena hasta las 22:30 y después la comida del día siguiente. Se puede cambiar entre Comida y Cena.
- Cuenta atrás en directo para desayuno (06:45–09:00), comida (13:30–16:00) y cena (20:30–22:30), hora de Madrid.
- Navegación por días y semanas (anteriores y siguientes).
- Botón **Vegetariano** (abajo a la derecha); se recuerda la elección.

Para cambiar el menú, edita el objeto `MENU` en `index.html`. Para ajustar la rotación, cambia `ANCHOR` / `ANCHOR_BASAL`.
