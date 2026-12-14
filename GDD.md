# 🎮 GDD — Run Santa Run: ¡Escapa de Krampus!

**Documento de Diseño de Juego** · Versión 1.0 · Single-file HTML5 (`index.html`)

---

## 1. Concepto

Endless runner arcade en perspectiva pseudo-3D tras de Santa (estilo *Subway Surfers*), con ambientación
de aldea nevada navideña tipo "reclam de Coca-Cola": noche azul profunda, horizonte cálido, luces doradas
y nieve continua. Papa Noel huye en su trineo por la carretera de la aldea mientras **Krampus** lo persigue:
cada choque lo frenan y el villano se acerca. Recoger regalos suma puntos; los power-ups dan ventajas
temporales. Si Krampus te pilla del todo, animación de captura y fin de partida.

**Público:** familiar / niños — tensión de persecución pero sin terror real (Krampus es caricaturesco).
**Plataforma:** navegador de escritorio y móvil (un solo archivo, sin assets externos, funciona offline).

---

## 2. Pilares de diseño

1. **Correr y esquivar en 3 carriles** con tres respuestas claras: cambiar carril, saltar, agacharse.
2. **La persecución como sistema de vida:** en vez de corazones, la cercanía de Krampus (medidor + aparición en pantalla).
3. **Dificultad por velocidad progresiva:** la pista nunca deja de acelerar; los patrones se densifican.
4. **Legibilidad caricaturesca:** formas suaves, glow, colores navideños; todo dibujado por código.
5. **Cero fricción:** arranca con un toque/tecla, récord local, reinicio instantáneo.

---

## 3. Core loop

```
Correr (velocidad creciente)
   → esquivar obstáculos (saltar / agacharse / cambiar carril)
   → recoger regalos (combo y multiplicador) y power-ups
   → los choques frenan a Santa y acercan a Krampus
   → Krampus cerca: manotea, ruge y lanza bolsas de carbón
   → Krampus al 100%: animación de captura → Game Over → récord → reintentar
```

---

## 4. Controles

| Acción | Teclado | Táctil |
|---|---|---|
| Cambiar carril | ← → / A D | swipe izquierda/derecha |
| Saltar | ↑ / W / Espacio | swipe arriba |
| Agacharse (mantener) | ↓ / S | swipe abajo (auto 1 s) |
| Pausa | P / Esc | — |
| Silenciar | M | icono 🔊 (clic) |
| Empezar / reintentar | Espacio / Enter / R | toque o clic |

Extras de feel: *jump buffering* (0.14 s), picado en el aire al agacharse en salto, auto-landing con salto encadenado.

---

## 5. Mecánicas

### 5.1 Pista y movimiento
- 3 carriles; cámara pseudo-3D con proyección en perspectiva (`FOCAL/z`), niebla por profundidad y parallax de aldea.
- Franjas de la ruta, líneas discontinuas y destellos **anclados a coordenadas de mundo**: todo se mueve
  exactamente a la velocidad del juego (sensación de velocidad coherente).

### 5.2 Velocidad y dificultad
- `velocidad = minSpeed + traveled × ramp` (tope máximo lejano): **aceleración constante, nunca deja de crecer**.
- Con la distancia crece la densidad: huecos entre patrones de 30 m → 14 m.
- Zonas temáticas (cada 900 m) que rotulan al cambiar; paleta y decorado interpolan suavemente en el
  último 18% de cada zona. Cada zona tiene identidad visual y musical propia:

| Zona | Cielo / suelo | Decorado | Extras visuales | Música |
|---|---|---|---|---|
| 1 · Las Afueras de la Aldea | azul noche, horizonte cálido | casas, farolas, pinos | guirnaldas luminosas sobre la vía | "Jingle Bells" chiptune alegre (132 BPM, square + pandereta) |
| 2 · El Bosque de Pinos | cielo oscuro verdoso | pinos **1.55×** más altos y densos | **aurora boreal verde**, nevada intensa (1.6×) | folk menor pausado (104 BPM, triangle, Am–F–C–G) |
| 3 · El Río Congelado | azul hielo, horizonte pálido | pocos árboles (bajos) | **carretera helada** con grietas, aurora violeta, poca nieve | arpegios de cristal (118 BPM, sine, Em) |
| 4 · El Pueblito de la Montana | violeta, horizonte naranja | muchas casas iluminadas | **montañas enormes con picos nevados**, guirnaldas | "We Wish You a Merry Christmas" festivo (144 BPM, square + campanas) |

- La **canción cambia al empezar un nuevo loop musical** al cruzar a la zona siguiente (sin cortes).

### 5.3 Krampus (sistema de persecución)
- **Medidor de cercanía (0–1):** cada choque += 0.55 y frena a Santa (recuperación suave en 2.6 s);
  se aleja lentamente si esquivas; el bastón navideño lo aleja de golpe.
- **Cerca (>30%):** aparece detrás de Santa manoteando con garras, ojos ámbar, viñeta roja proporcional.
- **Cerca (>45%):** lanza **bolsas de carbón** en arco parabólico (cada 3.5–6.5 s) que aterrizan como
  obstáculo bajo saltable, con sombra, estela de brasas y sonido de impacto.
- **Al 100%:** cutscene de captura — Krampus gigante sube por la pantalla, Santa queda girando y
  arrastrado hacia atrás con sacudida de cámara → Game Over.

### 5.4 Obstáculos
| Tipo | Ejemplos | Evasión |
|---|---|---|
| Bajo | valla nevada, remolino de nieve, trineo perdido, **bolsa de carbón**, pila de troncos | saltar |
| Alto | arco de pino con adornos, guirnalda de faroles | agacharse |
| Bloqueante | muro de hielo, roca nevada | cambiar carril |

- Patrones del director: individual + línea de regalos segura, doble con carril libre, fila baja (salto con
  arco de regalos), arco alto (agacharse con regalos debajo), slalom, y "tesoro" dorado.
- Al chocar: el obstáculo se desvía/rota, explosión de nieve, invulnerabilidad breve (parpadeo).
- Con cohete activo los obstáculos **destrozan** al contacto (+5 puntos, partículas, sacudida).

### 5.5 Regalos y power-ups
| Elemento | Efecto |
|---|---|
| 🎁 Regalo | +10 × multiplicador (combo) |
| 🎁 Dorado | +40 × multiplicador, destellos |
| 🛷 Super trineo (6 s) | vuelo + invencible + **imán amplio** (recoge regalos de carriles vecinos) |
| 🦌 Rodolfo (8 s) | **el renito vuela a recoger los regalos** y los trae al trineo + cambios de carril ultrarrápidos |
| 🍬 Bastón navideño | aleja a Krampus (−0.5 de cercanía) |
| 🚀 Cohete (4.5 s) | turbo ×1.5 + destroza obstáculos + llama y estela |

- Spawn de power-ups por **temporizador en segundos** (primero ~22 s; después cada 26–40 s, uno en campo).
- Combo: cada regalo encadena; multiplicador x1→x5 (cada 8); el choque lo resetea.

### 5.5b Repartir regalos (mecánica social)
- Cada 70–130 m aparece un **vecinito** en el borde de la vía con cara triste, enojada o llorando
  (lágrimas animadas), con abrigo de colores aleatorios.
- Si Santa pasa **pegado a él** (carril exterior, a <2.8 m de distancia), le lanza un regalo en arco:
  la carita cambia a **feliz** (sonrisa, mejillas, saltitos y brazos en alto), suena una fanfarria
  corta y Santa gana +15 × multiplicador. Se cuentan en las stats de fin de partida (💝 entregados).

### 5.5c Decorado vivo
- **Renos decorativos** (~13% del decorado): renos de pie junto a la vía con arnés luminoso,
  astas y cabeceo idle, mirando hacia el camino.
- **Cielo vivo:** cada ~40 s (intervalo irregular 25–55 s) cruza el cielo un **reno mágico** con ojitos
  tiernos (blancos con pupila negra), nariz roja luminosa y estela de chispas doradas, o una
  **estrella fugaz** (rápida, estela **tangente a su trayectoria**, alineada con sus partículas);
  la dirección de paso **alterna** en cada aparición para dar variedad. También en el menú.
- **Muñecos de nieve** (~10% del decorado): dos bolas, zanahoria, brazos de rama, bufanda roja y cubo.
- **Conejos saltarines** (~9%): saltan en ráfagas (esperan ~1 s y dan 2-3 saltitos con estiramiento),
  con orejas rosadas y colita de algodón.
- Farolas con charco de luz, casitas con ventanitas encendidas y pinos nevados completan la aldea.

### 5.6 Puntuación y progreso
- Puntos = regalos × multiplicador + distancia + bonus de coctel/destrozos.
- **Récord persistente** en `localStorage` (`santaRun.best`), con Celebración "¡NUEVO RÉCORD!" y fanfarria.
- Stats de fin de partida: puntos, metros, regalos, 💝 entregados, combo máximo.

---

## 6. Estilo visual

- Cartoon vectorial con glow: degradados radiales para luces (farolas, ventanas, ojos), paleta
  rojo navideño / blanco nieve / dorado / azul noche + horizonte cálido.
- Fondo en capas: cielo estrellado con luna y halo, dos cadenas de montañas, silueta de aldea con
  ventanitas encendidas, decorado procedural a los lados (pinos nevados, casitas, farolas con charco de luz).
- Partículas: nevada en dos capas con parallax, estela del trineo, explosiones, brasas del carbón, destellos de la ruta.
- Santa y renos dibujados de espaldas con animación (galope, cabeceo, inclinación al girar, agacharse, llama del cohete).

## 7. Audio (100% procedural, Web Audio API)

- Música: **una canción chiptune por zona** (ver tabla de 5.2) construida con un generador común
  (`makeSong`: melodía + bajo + percusión configurables por BPM/timbre). El scheduler con lookahead
  cambia de canción en el límite de cada loop; se detiene en pausa/captura y se reinicia en cada partida.
- SFX: recoger, dorado, salto, swipe, agacharse, choque, gruñido de Krampus, power-up, curación,
  cohete (throw/thud/smash), fanfarrias de récord y game over.
- Silencio conmuteable (M o icono), preferencia guardada. Autoplay respetado (audio tras primer gesto).

## 8. UI / HUD y pantallas

- HUD: puntos ★ + metros + 🎁 regalos + 😊 caritas felices entregadas (arriba-izq), récord (arriba-der),
  icono de sonido con aviso al mutar, combo centrado,
  medidor "👿 KRAMPUS" abajo con pulso cuando urge, iconos de power-ups con temporizador circular, cartel de zona.
- Pantallas: **menú** (título con glow, instrucciones, mundo animado en vivo detrás), **juego**, **pausa**,
  **captura** (cutscene), **game over** (stats + récord + reintento).
- Textos flotantes de puntos y eventos (+10, ¡COHETE!, ¡KRAMPUS LEJOS!, ¡OUCH!).

## 9. Flujo de estados

`menu → playing → (paused) → caught → gameover → playing…`
Auto-pausa al perder el foco de la ventana.

## 10. Técnica

- Un solo `index.html` (~73 KB): canvas 2D, sin librerías ni assets; DPR limitado a 2; `requestAnimationFrame`
  con delta clamp; entidades ordenadas por profundidad (painter's algorithm) con niebla por distancia.
- Proyección: `screen = f(mundo / z)`; sprites dibujados en unidades de mundo escaladas por `FOCAL/z`.
- Audio con osciladores + noise buffer; música por scheduler de eventos.
- Guardado: `localStorage` (récord y mute) con try/catch.
- Hook de depuración en consola: `__santaDebug.krampus(v)`, `__santaDebug.power('sleigh'|'rudolf'|'rocket')`,
  `__santaDebug.crash()`, `__santaDebug.state()`.

## 11. Parámetros de ajuste clave (`CFG`)

| Parámetro | Valor | Descripción |
|---|---|---|
| `minSpeed / maxSpeed / ramp` | 15 / 60 / 0.008 | velocidad inicial, tope y aceleración por metro |
| `krampusPerCrash` | 0.55 | cercanía ganada por choque (¡se siente el golpe!) |
| `krampusRecover` | 0.04 /s | recuperación de cercanía esquivando |
| `jumpV / gravity` | 10.2 / 26 | altura y aire del salto |
| Duraciones power-ups | 6 / 8 / 4.5 s | trineo / Rodolfo / cohete |
| Spawn power-ups | 26–40 s | intervalo del temporizador |
| Tiradas de carbón | 3.5–6.5 s | con Krampus > 45% |

## 12. Ideas futuras

- Trineos-rampa con saltos largos y trucos en el aire (bonus por estilo).
- Krampus lanzando troncos rodantes o congelando tramos de pista.
- Metas de distancia por zona con recompensas; misiones diarias.
- Personajes desbloqueables (Mrs. Claus, renos de tira) y trineos con skins.
- Modo "día de Nochebuena" con fogatas y niños que saludan al pasar.
- Logros/conquistas ("repartidor oficial", "esquiva 100 obstáculos"…).

## 13. Registro de decisiones y changelog

Decisiones de diseño tomadas durante el desarrollo (por qué está como está):

1. **Perspectiva trasera pseudo-3D** elegida sobre vista lateral: más inmersiva y estilo *Subway Surfers*.
2. **Krampus como sistema de vida** en vez de corazones: la persecución es la mecánica central;
   cada choque += 0.55 de cercanía (subido desde 0.34 porque "apenas se acercaba") y recuperación lenta
   (0.04/s) para que la tensión persista.
3. **Cercanía de Krampus en pantalla**: aparece asomando (no tapona la vía: escala ×0.8 por pedido del
   jugador), manotea sin atrapar; la captura completa solo ocurre al 100% (cutscene con arrastre de Santa).
4. **Bastón navideño aleja a Krampus** en vez de curar vida: da identidad propia al power-up.
5. **Cohete** añadido como respuesta ofensiva: turbo ×1.5 + destroza obstáculos (+5 puntos).
6. **Power-ups por temporizador en segundos** (no por distancia): el jugador pedía que no estuvieran
   siempre activos; primero ~22 s, después cada 26–40 s.
7. **Velocidad sin techo bajo**: arranque 15 m/s con rampa 0.008 (subida pedida "un poquito más rápido"),
   tope lejano 60 m/s; densidad de patrones escala con la distancia.
8. **Todo anclado a coordenadas de mundo** (franjas, líneas, destellos, guirnaldas): el jugador notó que
   las franjas se movían a otra velocidad y rompía la sensación de velocidad.
9. **Música por zona** (4 canciones) con cambio en el límite de cada loop musical para no cortar notas.
   Se diagnosticó un "no se oye la música": era la pausa automática al perder foco + mute accidental
   del icono → se añadió aviso visual al mutar y +25% de volumen de la música.
10. **Zonas con identidad visual propia** (aurora, hielo con grietas, montañas nevadas, guirnaldas):
    el jugador pedía zonas más distinguibles; todo interpola en el último 18% de cada zona.
11. **Bolsas de carbón de Krampus** (>45% de cercanía, cada 3.5–6.5 s): arco parabólico + estela de
    brasas; aterrizan como obstáculo bajo saltable. Reducidas al 60% de tamaño por pedido (leía mejor).
12. **Madera saltable**: la pila de troncos pasó de bloqueante a obstacle bajo (pedido del jugador).
13. **Vecinitos + reparto de regalos**: cara triste/enojada/llorando cada 70–130 m; al pasar pegado,
    Santa lanza un regalo en arco, la carita se pone feliz y da +15 × multiplicador. Contador 😊 en HUD.
14. **Cielo vivo**: reno mágico o estrella fugaz cada ~40 s (irregular 25–55 s), dirección alterna;
    ojitos tiernos en el reno (pedido: "que no parezca demonio") y estela de la estrella **tangente a
    su trayectoria real** (alineada con sus partículas en todo el arco).
15. **Rodolfo recolector**: con el power-up, el renito vuela de verdad — elige el regalo más cercano del
    imán, lo engancha y lo trae al trineo; si el poder expira en vuelo, suelta la carga.
16. **Estilo caricaturesco para niños**: Krampus da un sustito pero con colmillos grandes y ojos
    brillantes amables; nada de terror real.
17. **Audio 100% procedural** (Web Audio): sin assets, un solo archivo, funciona offline.
18. **Single-file** `index.html` por simplicidad de distribución; DPR limitado a 2 para rendimiento.
19. **Decorado vivo extra**: muñecos de nieve y conejitos saltarines junto a la vía para que los
    costados nunca se vean vacíos (pedido del jugador).
