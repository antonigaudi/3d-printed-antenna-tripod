<a id="readme-top"></a>

<div align="center">

**Español** · [English](README.en.md)

<img src="images/banner_es.png" alt="Trípode de antena impreso en 3D para pruebas de campo con nodos Meshtastic y MeshCore" width="100%">

### Trípode ligero impreso en 3D para probar nodos Meshtastic y MeshCore en el campo

Antena arriba y en vertical, el nodo colgado del mástil y todo desmontado en varillas de 30 cm dentro de la mochila.

[![Licencia: CC BY-NC-SA 4.0](https://img.shields.io/badge/licencia-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE)
![Sin soportes](https://img.shields.io/badge/impresi%C3%B3n-sin%20soportes-3a4a2a)
![PLA](https://img.shields.io/badge/material-PLA-3a4a2a)
![Varillas Ø10 mm](https://img.shields.io/badge/varillas-%C3%9810%20mm-3a4a2a)
![Para nodos Meshtastic y MeshCore](https://img.shields.io/badge/nodos-Meshtastic%20%C2%B7%20MeshCore-67ea94)

[![Descargar STL](https://img.shields.io/badge/Descargar-STL-ff6b1a?style=for-the-badge)](stl/)
[![Manual de montaje (PDF)](https://img.shields.io/badge/Manual-PDF-3a4a2a?style=for-the-badge)](docs/assembly-guide_es.pdf)
[![Archivos FreeCAD](https://img.shields.io/badge/FreeCAD-FCStd-1e2618?style=for-the-badge)](cad/)

<a href="#para-qué-sirve">Para qué sirve</a> ·
<a href="#piezas">Piezas</a> ·
<a href="#material">Material</a> ·
<a href="#impresión">Impresión</a> ·
<a href="#montaje">Montaje</a> ·
<a href="#más-alto-abrazadera-universal">Abrazadera</a>

</div>

<a id="para-qué-sirve"></a>
## Para qué sirve

Cuando sales a medir el alcance de un nodo **Meshtastic** o **MeshCore**, la antena tiene que estar alta, vertical,
lejos del cuerpo y siempre igual, para que las pruebas se puedan comparar. Este trípode está pensado para eso: nodos
ligeros, montaje en un minuto y nada que no quepa en una mochila.

<table>
  <tr>
    <td width="40%" align="center"><img src="images/tripod_spin.gif" alt="El trípode montado girando" width="100%"></td>
    <td>

📡 **Antena arriba y vertical:** el cabezal lleva un pasamuros SMA hembra, con la antena encima y el cable al nodo por debajo.

🔋 **Nodo en el mástil:** la pinza con cola de milano lo sujeta a la altura que quieras (o una brida).

🎒 **Cabe en la mochila:** se desmonta en varillas de 30 cm y 8 piezas que pesan unos 100 g de PLA.

📏 **Altura modular:** unos 0,6 m con una varilla de mástil, 0,95 m con dos y más con cada empalme.

🪵 **Más alto todavía:** la abrazadera universal sube el mástil a un palo, un tubo o una barandilla.

🔩 **Solo tornillos M3:** roscan directamente en el plástico, sin tuercas ni insertos.

</td>
  </tr>
</table>

También sirve para antenas de radioafición o SDR y, con el cabezal de 3/8", para una cámara o una rótula.

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

<a id="piezas"></a>
## Piezas

Todas las imágenes a la misma escala:

![Las 8 piezas impresas a la misma escala](images/parts_same_scale.png)

| # | Pieza | Cant. | STL | Cómo reconocerla |
|---|-------|-------|-----|------------------|
| 1 | Trípode (nudo) | 1 | [`tripod_hub.stl`](stl/tripod_hub.stl) | La más grande: 3 tubos inclinados y 1 recto arriba |
| 2 | Contera | 3 | [`foot_cap.stl`](stl/foot_cap.stl) | La más pequeña: vaso con una bola debajo, a presión |
| 3 | Empalme | 1 por varilla extra | [`rod_coupler.stl`](stl/rod_coupler.stl) | Tubo recto y largo con tope en el centro |
| 4 | Cruceta | 1 | [`tee_cross.stl`](stl/tee_cross.stl) | Forma de T: tubo pasante y brazo de lado |
| 5 | Cabezal SMA | 1 | [`sma_top.stl`](stl/sma_top.stl) | Tapa con brazo plano y agujero de 6,6 mm para el pasamuros SMA |
| 6 | Cabezal 3/8" | 1 (en vez del 5) | [`camera_top_3-8.stl`](stl/camera_top_3-8.stl) | Cabeza ancha con ranura de lado para un tornillo hexagonal de 3/8"-16 |
| 7 | Pinza del nodo | 1 | [`node_clamp_dovetail.stl`](stl/node_clamp_dovetail.stl) | Tubo pasante con cola de milano para colgar el nodo |
| 8 | Abrazadera universal | 1–2 | [`pole_clamp.stl`](stl/pole_clamp.stl) | Bloque con una V por detrás y dos ranuras para las cintas |

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

<a id="material"></a>
## Material

- Varillas de Ø10 mm y 300 mm de largo (aluminio, fibra de vidrio, acero o espiga de madera): 3 para las patas, 2 o más para el mástil y 1 para el brazo de la cruceta.
- 10 tornillos M3×8, más 2 M3×10 para la abrazadera.
- Para el cabezal SMA, un pasamuros SMA hembra (rosca 1/4"-36) y un latiguillo hasta el nodo. Para el cabezal 3/8", un tornillo de cabeza hexagonal 3/8"-16.
- Para la abrazadera, 2 abrazaderas metálicas de hasta 12 mm de ancho o 2 bridas de hasta 9 mm.

<a id="impresión"></a>
## Impresión

Los STL ya vienen en la orientación correcta para imprimir. Cárgalos tal cual.

| Ajuste | Valor |
|--------|-------|
| Material | PLA (también vale PETG) |
| Boquilla / capa | 0,4 mm / 0,24 mm (primera capa 0,2 mm) |
| Paredes | **8** en el trípode, 6 en el resto y 4 en la abrazadera |
| Relleno | 40 % giroide (25 % en la abrazadera) |
| Soportes | No |
| Adherencia | **Brim** en el trípode y en el empalme; falda en el resto |

> [!TIP]
> El trípode se imprime boca abajo: es alto y apoya en poca superficie, así que no le quites el brim.

> [!NOTE]
> Los agujeros de las varillas son de Ø10,4 mm. Si tu impresora deja los agujeros pequeños más justos de lo normal,
> pásales una broca. Las paredes gruesas dejan macizo el plástico donde roscan los M3.

<details>
<summary><b>Tiempo y PLA de cada pieza</b> (medidos en una impresora delta con estos ajustes)</summary>

| Pieza | Tiempo | PLA |
|-------|--------|-----|
| Trípode | 1 h 53 min | 32 g |
| Conteras (×3) | 58 min | 15 g |
| Empalme | 50 min | 14 g |
| Cruceta | 46 min | 13 g |
| Cabezal SMA | 38 min | 10 g |
| Cabezal 3/8" | 50 min | 14 g |
| Pinza del nodo | 44 min | 12 g |
| Abrazadera | 2 h 11 min | 38 g |

</details>

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

<a id="montaje"></a>
## Montaje

El [manual gráfico](docs/assembly-guide_es.pdf) muestra cada paso. En resumen:

<table>
  <tr>
    <td align="center" width="25%"><img src="images/assembly_step1.png" alt="Paso 1: patas" width="200"><br><b>1 · Patas</b></td>
    <td align="center" width="25%"><img src="images/assembly_step2.png" alt="Paso 2: conteras" width="200"><br><b>2 · Pies</b></td>
    <td align="center" width="25%"><img src="images/assembly_step3.png" alt="Paso 3: mástil y empalme" width="200"><br><b>3 · Mástil</b></td>
    <td align="center" width="25%"><img src="images/assembly_step4.png" alt="Paso 4: cabezal y accesorios" width="200"><br><b>4 · Cabezal y accesorios</b></td>
  </tr>
</table>

En naranja, lo que se añade en cada paso.

1. **Patas:** mete una varilla hasta el fondo en cada tubo inclinado del trípode y aprieta los 3 M3. No los aprietes demasiado.
2. **Pies:** encaja una contera en la punta de cada pata, con la bola hacia abajo.
3. **Mástil:** mete una varilla en el tubo de arriba. Para más altura, añade un empalme y después otra varilla.
4. **Cabezal y accesorios:** pasa la cruceta y la pinza del nodo por el mástil y pon arriba el cabezal SMA o el de 3/8".

<a id="más-alto-abrazadera-universal"></a>
### Más alto: abrazadera universal

<img src="images/pole_clamp_mounted.png" alt="Abrazadera montada en un poste" align="right" width="140">

Apoya la V contra el poste (Ø12 a Ø50 mm: palo de escoba, tubo, barandilla vertical), pasa dos abrazaderas metálicas
por las ranuras y apriétalas. Mete la varilla del mástil por el agujero vertical y fíjala a la altura que quieras con
los 2 M3×10 de delante. Para que el mástil quede más firme, usa dos abrazaderas a distinta altura.

<br clear="right">

<p align="right">(<a href="#readme-top">volver arriba</a>)</p>

## Archivos

```
stl/     STL listos para imprimir (ya orientados)
cad/     FreeCAD 1.1: antenna_tripod_parts.FCStd (todas las piezas) y antenna_tripod_assembly.FCStd
docs/    manual de montaje en PDF (español e inglés)
images/  renders
```

## Licencia

> [!IMPORTANT]
> [CC BY-NC-SA 4.0](LICENSE): puedes imprimir, modificar y compartir el diseño si citas al autor, no lo usas con fines
> comerciales y compartes tus versiones con la misma licencia. Si quieres vender impresiones, pregunta antes al autor.

<div align="center">

¿Te ha servido para tus pruebas? Dale una ⭐ al repositorio y comparte una foto de tu montaje en *Issues*.

</div>
