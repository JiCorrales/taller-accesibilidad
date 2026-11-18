# Hoja de resultados — Taller de pruebas de accesibilidad

**Integrantes de la pareja:** ______________________ y ______________________
**Fecha:** ____ / ____ / ________ **Sistema operativo:** ______________ **Versión de Node (`node -v`):** ________

## 1. Exploración manual de `sitio/antes/` (solo teclado)

¿Se pudo enviar el formulario usando solo Tab, Shift+Tab y Enter?  ☐ Sí  ☐ No

Problemas que se notaron a simple vista (mínimo 3):

1. ______________________________________________
2. ______________________________________________
3. ______________________________________________

## 2. Resultados de los casos de prueba

Marque ✔ si la prueba **pasó** y ✘ si **falló**.

| Código | Qué valida | "antes" (paso 2) | "antes" tras sus correcciones (paso 5) | "después" (paso 6) |
|---|---|---|---|---|
| CP-01 | Escaneo axe del formulario | | | |
| CP-02 | Escaneo axe de la página de ayuda | | | |
| CP-03 | Sin violaciones críticas o graves | | | |
| CP-04 | Idioma y título | | | |
| CP-05 | Campos con etiqueta | | | |
| CP-06 | Envío solo con teclado | | | |
| CP-07 | Mensaje de resultado anunciado | | | |
| CP-08 | Foco visible | | | |
| **Total que pasan** | | ___ / 8 | ___ / 8 | ___ / 8 |

## 3. Violaciones de axe en la versión "antes" (CP-01)

Abra `resultados/antes-formulario-de-citas.json` y complete una fila por regla.

| Regla (`id`) | Impacto (`impact`) | N.º de elementos (`nodes`) | Elemento afectado (`target`) |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

## 4. Errores que axe NO detectó (mínimo 2)

| Error | ¿Qué prueba o revisión lo detectó? | ¿Por qué axe no lo detecta? |
|---|---|---|
| | | |
| | | |
| | | |

## 5. Correcciones aplicadas (mínimo 3)

| N.º | Archivo y cambio realizado | Prueba que cambió de ✘ a ✔ | Criterio WCAG |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

## 6. Revisión manual final de `sitio/despues/`

- ¿Se llega al botón "Reservar" con Tab?  ☐ Sí  ☐ No
- ¿Se ve dónde está el foco en cada campo?  ☐ Sí  ☐ No
- ¿Aparece el mensaje "Listo: su cita fue reservada." al enviar?  ☐ Sí  ☐ No
- (Opcional) ¿Qué anunció el lector de pantalla (NVDA o VoiceOver)? ______________________

## 7. Reflexión (3 a 5 líneas)

¿Qué parte de la accesibilidad se puede automatizar y qué parte requiere personas?

________________________________________________________________________
________________________________________________________________________
________________________________________________________________________
________________________________________________________________________
