# Oral ESP - Luis Buñuel (opcion 1): reglas y fuentes

Documento de referencia unico del deck. Fusiona las antiguas `RULES.md` y
`SOURCES.md`. Antes de editar una planche o una figura, leer este archivo.

## 1. Reglas del curso y como se cumplen

Fuente: notas de clase sesion 2 (`2_Luis_Bunuel_Cine_Surrealista_Y_Evaluacion.md`,
Gdrive_X) + Moodle LES_51201.

### Opcion elegida

**Opcion 1 : Filmografia de un realizador hispano.** Analisis tematico de la
obra de un director espanol o latinoamericano a partir de **al menos dos
peliculas**. Identificar obsesiones, temas recurrentes y estilo visual, con
extractos breves comentados en directo.

### Fechas P1

Orales del primer periodo: **18 de noviembre** y **2 de diciembre** de 2026.
(11 nov = festivo, sin clase.)

### Duracion

Ninguna regla del curso escribe una duracion. El deck no impone limite: las
notas son ligeras (espanol de principiante, frases cortas) y el orador toma su
tiempo. `deck.py` solo informa, nunca juzga.

### Contrato del deck

| Regla del curso | Donde se cumple |
|---|---|
| Al menos dos peliculas | *Un perro andaluz* (1929), *Los olvidados* (1950), *Viridiana* (1961) (+ ancla *El angel exterminador*) |
| Obsesiones / temas / estilo | Parte III + figura `obsesiones` |
| Extractos comentados en directo | Clips incrustados 06 / 07 / 08 (18 s / 40 s / 40 s), clic en sala |
| Incorporar fragmentos para apoyar | Idem: video real, no imagen |
| Dinamizar: preguntas / debate / Kahoot | Planche 11 "Para el publico" + debate 2 min |
| Individual o grupo 2-3 | Preparado en individual (ajustable) |
| Sin diapositiva "Gracias / Preguntas" | Ultima planche = conclusion abierta |
| 12 planches, sin anexos | 12 planches, 0 anexos |
| Orden fluido | Mapa cronologico planche 4, luego 1929 -> 1950 -> 1961 |
| Orientacion en cada planche | `part:` breadcrumb cronologico (ano / etapa) |

### Densidad (k-presentation / perfil academico)

- <= 6 palabras por linea proyectada
- <= 5 lineas por bloque de columna
- Markdown posee cada frase; Python solo coloca
- Template X oficial (`assets/Template_X.pptx`)
- Panel derecho: video 16:9 (planches 06-08) o foto cover-crop

### Plan B tecnico

Si la sala niega la video: el cartel (poster) queda en el panel y el orador
comenta la imagen. Los carteles viven en `assets/clips/poster_*.jpg`.

## 2. Fuentes

### Cours (fuentes primarias)

- Notas de clase sesion 2 : `Gdrive_X/Docs/Academic/X/3A/P1/Espagnol_Intermediaire-LES_51201/2_Luis_Bunuel_Cine_Surrealista_Y_Evaluacion.md`
  (opcion, corpus, hechos, vocabulario, evaluacion).
- Moodle LES_51201 : `https://moodle.ip-paris.fr/course/view.php?id=18772`
  (opcion Filmografia, dinamica con extractos, Kahoot/debate).

### Clips incrustados (YouTube, extractos cortos < 45 s, uso clase)

| Planche | Clip | Source | Duracion retenida |
|---|---|---|---|
| 06 | `clip_perro.mp4` | "Un Chien Andalou (1929) 4K UHD - Full Movie" · YouTube `9TWte4WjtUU` | 18 s (86-104 s, escena del ojo, blanco y negro) |
| 07 | `clip_olvidados.mp4` | "Escena onirica de Los Olvidados (HD)" · YouTube `PGah2dGx0Sk` | 40 s (60-100 s) |
| 08 | `clip_viridiana.mp4` | "VIRIDIANA, escena La Ultima Cena" · YouTube `pmDzWKfAuKE` | 40 s (8-48 s) |

Verificacion de identidad 2026-11-16 (extraccion de imagenes + titulo fuente):

- 06 : escena del ojo/navaja, blanco y negro. La version anterior
  (`RB5eVpRU_qA`) era una **colorizacion** amateur: reemplazada.
- 07 : escena onirica de *Los olvidados* (habitacion, madre, Pedro) - confirmada.
- 08 : Cena de los mendigos (parodia de *La ultima cena*) - confirmada: no es
  *El angel exterminador*, a pesar de la mesa puesta.

Originales crudos conservados en `assets/clips/raw/` (cero perdida, no
versionados). `raw/perro_oeil.mp4` = antigua version colorizada (conservada
para memoria), `raw/perro_bw.mp4` = corte blanco y negro utilizado. Los carteles
(`poster_*.jpg`) = poster PowerPoint + plan B si la sala rechaza la video.

### Citas proyectadas

- Andre Breton sobre *Un perro andaluz*: pelicula "totalmente surrealista"
  (via Gaceta UNAM, exa/web 2026-11-15).
- UNESCO, *Los olvidados* inscrito en el programa Memoria del Mundo (2003)
  (unesco.org, exa 2026-11-15).
- *L'Osservatore Romano* sobre *Viridiana*: "insulto sacrilego" (notas de
  clase sesion 2).

### Figuras

Generadas por `scripts/figures/style.py` (matplotlib, paleta Bunuel: negro
absoluto, marfil, ocre, rojo sangre).
