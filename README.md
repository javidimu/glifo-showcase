# glifo: imágenes convertidas en animaciones ASCII

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-d29922) ![Plataforma](https://img.shields.io/badge/Windows-consola-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

Herramienta de consola que convierte una fotografía, un GIF o un vídeo corto en una **animación hecha de caracteres**. Basta con dejar el archivo en una carpeta vigilada y el programa genera el resultado en los formatos elegidos: **GIF, HTML interactivo, MP4, PNG o TXT**.

![Animación generada por glifo](assets/glifo_reflejo.gif)

<sub>GIF real generado por glifo con la animación «reflejo»: una franja de luz recorre la carrocería en bucle continuo. 400 × 119 caracteres del juego de 70 niveles, 75 fotogramas a 15 fps.</sub>

![Imagen original y conversión ASCII](assets/antes_despues.jpg)

<sub>A la izquierda, la imagen de entrada; a la derecha, un fotograma del GIF generado a partir de ella.</sub>

## Problema

Los conversores de imagen a ASCII suelen producir una imagen estática o aplicar animaciones genéricas (ondas, parpadeos, ruido) sobre toda la imagen. El resultado se percibe artificial: el movimiento no guarda relación con el contenido de la fotografía y enturbia la imagen completa.

El objetivo era que el movimiento **surgiera de la propia imagen**: que las luces reales de la escena se estiraran y contrajeran siguiendo su forma, mientras el resto permanece inmóvil.

## Cómo funciona «luces vivas»

1. **Detección de fuentes de luz.** Se marcan las celdas que están a la vez entre el 15 % más brillante de la imagen y claramente por encima de su entorno desenfocado. Las celdas contiguas se agrupan en componentes conexas.
2. **Orientación física.** Para cada luz se calcula la matriz de covarianza ponderada por brillo, corrigiendo la proporción real de la celda de la fuente tipográfica. Su descomposición en valores propios da el **eje principal**, el alargamiento y el radio.
3. **Deformación local.** Cada luz se escala de forma anisótropa alrededor de su centroide: sobre todo a lo largo de su eje si es alargada, y por igual en todas direcciones si es redonda. La deformación se aplica solo dentro de una zona de influencia con borde suave, y la imagen se remuestrea con una transformación bilineal inversa.
4. **Latido propio.** Cada luz oscila con una suma de armónicos enteros con fases aleatorias. Así el bucle cierra sin salto y las luces no laten al unísono. El brillo acompaña al tamaño.
5. **Límites.** Las luces grandes reciben una amplitud menor y nunca se mueve más del 30 % de la imagen. Las celdas fuera de las zonas de luz quedan idénticas, bit a bit, en todos los fotogramas.

![Cuatro animaciones sobre la misma imagen](assets/animaciones.png)

<sub>La misma imagen con cuatro animaciones: reflejo, destellos, foco y pulso.</sub>

## Funcionalidades

- **20 animaciones en bucle**:
  - Basadas en las luces detectadas: luces vivas, velas, destello anamórfico, zoom hacia la luz principal y calima.
  - Ambientales: lluvia, nieve, cielo estrellado y luciérnagas.
  - Gráficas: reflejo, neón, foco, arcoíris, código, glitch, onda, escáner y pulso.
- **Mezcla de hasta 4 animaciones** en una misma salida (por ejemplo, `luces+nieve`), o **varias por separado** en una sola conversión: un archivo por animación.
- **6 apariciones opcionales** antes del bucle, que empalman con su primer fotograma sin salto.
- **Carpeta vigilada**: cada archivo nuevo de `entrada\` se convierte automáticamente.
- **Etiquetas en el nombre del archivo** para cambiar los ajustes de un archivo concreto. Por ejemplo, `foto@velas@nieve@160c@mp4.jpg`.
- **6 juegos de caracteres**, entre ellos uno de 70 niveles y uno con una palabra propia, y **6 modos de color**. Fondo oscuro o claro, resplandor y efecto CRT opcionales.
- **HTML autocontenido**:
  - Los datos van comprimidos con zlib y se dibujan en un canvas.
  - Controles de pausa, velocidad, avance fotograma a fotograma y copia del fotograma como texto.
  - Parámetro `?t=N` para fijar un instante y soporte de `prefers-reduced-motion`.
- **Interfaz de consola**: menú, panel de ajustes con ayuda contextual y galería que reproduce cada efecto en la propia terminal en color real (ANSI 24 bits) antes de aplicarlo.

```
╔═ MENÚ ═════════════════════════════════════════════════════════════════════╗
║ [V]  VIGILAR .......... suelta imágenes en entrada\ y salen solas          ║
║ [C]  CONVERTIR ........ elegir o arrastrar un archivo ahora                ║
║ [J]  AJUSTES .......... efecto, letras, color, salidas                     ║
║ [E]  EFECTOS .......... galería con vista previa en la terminal            ║
║ [A]  AYUDA                                                                 ║
║ [Q]  SALIR                                                                 ║
╚════════════════════════════════════════════════════════════════════════════╝
```

## Arquitectura

```mermaid
flowchart LR
    IN["Carpeta entrada<br/>imagen · GIF · vídeo"] --> V["Vigilante<br/>tamaño estable entre sondeos"]
    V --> F["Fuente<br/>Pillow · ffmpeg"]
    F --> C["Conversor<br/>rejilla con proporción real de celda,<br/>autonivel, contraste, juego de caracteres"]
    C --> L["Lienzo<br/>luminancia · color · índices"]
    L --> D["Detección de luces<br/>componentes conexas + eje principal"]
    D --> E["Animaciones<br/>combinables, bucle cerrado"]
    L --> E
    E --> P["Pintor<br/>atlas de glifos + composición"]
    P --> GIF["GIF / MP4<br/>ffmpeg"]
    P --> PNG["PNG · TXT"]
    E --> HTML["HTML<br/>zlib + canvas"]
```

## Stack

Python, NumPy, Pillow y ffmpeg. HTML y JavaScript sin dependencias para el visor interactivo, y pytest para las pruebas.

## Resultados

Medidos con la imagen de la demostración (400 × 119 caracteres, 75 fotogramas a 15 fps, salida de 1616 × 1089 píxeles):

| Medida | Valor |
|---|---|
| Conversión completa a GIF + HTML | **9,1 s** |
| Cálculo de la animación «reflejo» | **6,5 ms** por fotograma |
| Dibujo de los caracteres | **20,4 ms** por fotograma |
| Tamaño del GIF | **5,7 MB** |

- Unas **3.100 líneas** de Python en 13 módulos y **66 pruebas automáticas** superadas.
- Una versión anterior aplicaba un resplandor a toda la imagen y generaba GIF de hasta **35 MB**. Tres cambios redujeron el tamaño:
  - Calcular el resplandor a un cuarto de resolución.
  - Cuantizar el color de cada carácter.
  - Desactivar el tramado en la paleta del GIF.

  Con «luces vivas» a 130 columnas, un GIF ocupa en torno a 0,5 MB, porque solo cambia alrededor del 5 % de las celdas en cada fotograma.

## Conclusiones técnicas

- **El movimiento creíble es local.** Los efectos aplicados a toda la imagen restaban nitidez. Limitar el movimiento a las fuentes de luz y dejar el resto exactamente igual mejoró tanto la calidad percibida como el tamaño de los archivos.
- **La geometría de la luz importa.** Estirar cada luz a lo largo de su eje principal, obtenido de sus momentos de segundo orden, resulta natural. Un escalado uniforme se percibe como una simple pulsación.
- **Los bucles sin salto se diseñan desde la frecuencia.** Usar solo armónicos enteros del ciclo garantiza que el último fotograma empalme con el primero, incluso al mezclar varias animaciones.
- **La compresión condiciona el diseño visual.** En GIF, cualquier cambio sutil en cada píxel, como un resplandor o el tramado, multiplica el tamaño del archivo.
- **La celda de un carácter no es cuadrada.** Las medidas de la fuente real se usan para la rejilla y para la orientación de las luces. Si no, todo sale estirado en vertical.

## Estado

**En desarrollo.** Es plenamente funcional en Windows, con conversión por menú, carpeta vigilada y línea de comandos.

## ¿Por qué no está el código?

El código fuente de este proyecto es privado. Este repositorio documenta su funcionamiento, su arquitectura y los resultados obtenidos.

Bajo petición, puedo hacer una demostración técnica o estudiar colaboraciones y licencias.

## Contacto

- Correo: [frjadimu06@gmail.com](mailto:frjadimu06@gmail.com)
- LinkedIn: [Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Portfolio: [github.com/javidimu](https://github.com/javidimu)</sub>
