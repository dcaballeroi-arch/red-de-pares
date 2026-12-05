# Red de Pares (boceto)

Plantilla de una aplicación web instalable en el celular (PWA) para acompañar a estudiantes que llegan de otras ciudades o regiones a estudiar. Reúne una guía de llegada, actividades para conocer gente, pares acompañantes voluntarios y un acceso a los apoyos de la institución.

Este repositorio contiene **solo la estructura y las funciones**. No incluye datos de personas, respuestas de participantes ni información de una institución en particular: los textos entre [corchetes] se completan al adaptarla.

Surgió en la Cátedra Nacional «Ingeniería y paz en Colombia» de la Universidad Nacional de Colombia, sede Medellín (Grupo 24, 2026-2).

## Cómo se ve

![Pantallas de inicio, guía de llegada y pares acompañantes del boceto](capturas/capturas-boceto.png)

*Inicio, guía de llegada y pares acompañantes, con los textos de relleno del boceto.*

## Qué hace

| Pantalla | Función |
| --- | --- |
| Inicio | Ruta de cuatro paradas para la primera semana y botón para dar opinión |
| Guía de llegada | Transporte, comida, alojamiento, apoyos de la institución y campus, cada dato con fuente y fecha |
| Actividades | Anotarse a encuentros; anotarse no obliga a nada |
| Pares | Estudiantes voluntarios con correo institucional verificado; escribirles (simulado) |
| Apoyo | Hablar con un par o ver el contacto de bienestar; no ofrece atención psicológica |

- **Modo revisión:** muestra en cada pantalla qué hay que validar con la comunidad.
- **Dar mi opinión:** formulario con la matriz funcionó (+), debe cambiar (–), dudas (?) e ideas (!), que se envía por correo.
- Funciona sin conexión después de la primera visita. No guarda datos ni se conecta a servicios de terceros.

## Decisiones de diseño

- Sin billetera de horas, calificaciones ni deudas: la ayuda es voluntaria y nadie está obligado a devolver favores.
- Identidad con correo institucional y datos mínimos de cada par.
- Remite a los servicios de bienestar de la institución y no los reemplaza.
- Todo contenido de ejemplo se marca como tal.

## Cómo probarla

```
python -m http.server 8000
```

y abrir http://localhost:8000.

## Cómo adaptarla

1. Reemplazar en `index.html` los textos entre [corchetes] con información verificada. Cada dato de la guía lleva su fuente oficial y la fecha de revisión.
2. Escribir en la variable `OPINION` (al final de `index.html`) un correo del proyecto, no uno personal.
3. Cambiar el número de versión de la primera línea de `sw.js` cada vez que se publique un cambio.
4. Publicar gratis, por ejemplo en Netlify (arrastrando la carpeta en app.netlify.com/drop) o en GitHub Pages.

Para instalarla en Android: abrir el enlace en Chrome → menú ⋮ → «Instalar aplicación».

## Cuidados éticos

- **Prueba con la comunidad antes de agregar funciones.** Cada versión debe decir qué cambió y por qué.
- **No subas a este repositorio** respuestas de participantes, consentimientos, notas de campo ni fotos.
- **Datos personales:** muestra solo lo que cada par aceptó compartir por escrito. Si la app llega a guardar datos, hazlo con la institución y según la ley de protección de datos de tu país.
- **Coordina con bienestar** para no duplicar sus programas ni trasladar a los estudiantes una carga de la institución.

## Licencia

Licencia MIT. Ver `LICENSE`. Puedes usar, copiar, modificar y redistribuir este código citando la autoría.
