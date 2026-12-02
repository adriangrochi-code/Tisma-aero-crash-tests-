# Tisma — Simulador de aerodinámica, estructura y choque (diseño)

Fecha: 2026-12-01 · Estado: **aprobado por el usuario (2026-12-02)** como proyectos A y B

## 0. Visión completa y división en proyectos
Visión del usuario: **Tisma CAE**, un CAD + simulación muy completo, desde el diseño y la
simulación detallada de un motor hasta el auto completo; app libre, biblioteca pública para
usar, compartir y derivar diseños, desarrollo abierto y colaborativo; negocio = cálculo en
la nube (el motor local sigue siendo libre y gratuito).

Se divide en proyectos independientes, en este orden (acordado con el usuario):

| # | Proyecto | Documento |
|---|---|---|
| A | Motor de simulación + plantillas de vehículo | este documento |
| B | App Tisma sobre SolidCraft + Fable opcional | este documento (§5.0, 5.16–5.19) |
| C | Nube de cálculo de pago + biblioteca pública | por diseñar |
| D | Tren motriz detallado (eléctrico, batería, combustión) | por diseñar |
| E | Dinámica vehicular, NVH, otros vehículos | por diseñar |

Implicaciones ya conocidas para C: motor remoto con cuentas, cola, cobro y transmisión de
resultados; publicar las modificaciones de OpenRadioss (AGPL); distribución pública con
marca e íconos propios.

## 1. Intención

Construir un programa basado en herramientas open source de calidad industrial que permita
diseñar con coherencia un vehículo real y manejable: un eléctrico inspirado en la idea y
estética del VW XL1 (sin copiar su diseño), algo más grande y cómodo, con asientos normales,
y con el **chasis completo fabricado por WAAM** (Wire Arc Additive Manufacturing).

El programa existe para que cada decisión del auto (forma, tamaño, material, estructura)
quede respaldada por simulación antes de imprimir metal: aerodinámica, consumo/autonomía,
rigidez, fatiga, choque y deformación de impresión. Prioridad del usuario: **calidad de los
resultados por encima del tiempo de cálculo.**

El producto es **una sola aplicación de escritorio, Tisma**, con interfaz de CAD estándar
que cualquier persona pueda usar, construida sobre el CAD open source SolidCraft. La IA
(Claude Fable 5.2) es una ayuda **opcional** para diseñar y testear: sin ella, el programa
funciona completo. El motor es genérico (plantillas de vehículo); la primera plantilla es
el auto del usuario.

## 2. Objetivos, no-objetivos y anti-objetivos

**Objetivos**
- Una única fuente de verdad: un archivo de parámetros del vehículo del que sale todo.
- Cadena completa: geometría → aerodinámica → cargas → optimización topológica del chasis
  → reglas WAAM → verificación (rigidez, fatiga, choque, distorsión de impresión) → informe.
- Iterar: cambiar un parámetro y volver a correr solo lo que se ve afectado.
- Resultados trazables y reproducibles (mismas entradas → mismos resultados, versiones de
  herramientas fijadas).
- Cada herramienta validada contra un caso de referencia conocido antes de confiar en ella.

**No-objetivos (v1)**
- Aviones y vehículos no terrestres (más adelante). El alcance es **vehículos terrestres
  de todo tipo**; la primera plantilla es el auto del usuario y las demás llegan por fases.
- Homologación o certificación: el programa orienta el diseño, no certifica.
- Dinámica vehicular detallada (suspensión multibody) — fase posterior.
- Modelos de ocupante (dummies) — v1 mide pulso de aceleración e intrusión.

**Anti-objetivos (sería un fracaso aunque "funcione")**
- Resultados optimistas por usar propiedades de catálogo en vez de propiedades WAAM reales.
- Números sin validar presentados como verdad: todo resultado indica su nivel de confianza
  y los supuestos usados.
- Un flujo que solo entiende quien lo escribió: cada etapa documentada y ejecutable sola.
- Que la IA sea obligatoria, o que pueda saltarse metas o márgenes de seguridad.
- Usar la marca, el logo o los íconos de SolidCraft (licencia de marca aparte).
- Copiar la forma exacta del XL1: la carrocería es original, inspirada en su concepto.

## 3. Datos y restricciones conocidas del vehículo

| Dato | Valor | Fuente |
|---|---|---|
| Propulsión | 100 % eléctrica | usuario |
| Motor | 14 kW continuo, 20 kW pico | usuario |
| Batería | LiFePO4, 10 kWh, 96 kg (batería "M2") | usuario |
| Chasis | completo impreso por WAAM, **incluidas las zonas de deformación** (sin cajas de impacto convencionales), en segmentos unidos | usuario + mi propuesta de segmentar |
| Unión de segmentos | **pendiente**; parámetro por unión (soldada / atornillada); por defecto soldada | pendiente |
| Habitáculo | más grande y cómodo que el XL1, asientos normales | usuario |
| Material chasis | **parámetro**; se evalúa acero (ER70S-6) vs aluminio (ER5356) | mi propuesta |
| Volumen de la celda WAAM | **parámetro** (define la segmentación) | pendiente |
| País / categoría legal | **pendiente**; escenarios de choque estándar no atados a norma | mi propuesta |
| Medidas de la batería | **pendiente** (define el piso del chasis) | pendiente |

Estimaciones iniciales (mías, a confirmar con el programa): ~5 kWh/100 km a 90 km/h,
~190–200 km de autonomía, ~135–140 km/h sostenidos. Si se elige categoría cuadriciclo
pesado UE (L7e): máx. 90 km/h y ~450 kg sin batería.

## 4. Enfoques considerados

1. **Orquestador de herramientas profesionales open source** — *elegido por el usuario.*
   Máxima calidad; cálculos pesados (horas a días) y curva de aprendizaje.
2. Simulador propio simplificado en Python — rápido pero no apto para decisiones de
   seguridad de un chasis WAAM. Descartado.
3. Dos niveles (rápido + preciso) — recomendado inicialmente; el usuario prefirió priorizar
   calidad. *(Nota: el modelo de consumo/autonomía en Python del §5.9 se mantiene porque es
   barato y no compromete calidad.)*

**Interfaz** (decisiones del usuario, en orden): aplicación web local → FreeCAD →
**SolidCraft como base de una app propia** (elegido: más moderno). Para usar SolidCraft se
consideró (1) construir sobre sus módulos siguiendo sus actualizaciones y (2) un fork
independiente; **elegida la 1**, para recibir sus mejoras (p. ej. superficies) sin mantener
un CAD entero.

**IA** (elegido por el usuario): agente administrado por Anthropic (Managed Agents) con
Claude Fable 5.2, frente a un agente propio sobre la API o usar Claude Code por fuera.

## 5. Arquitectura

### 5.0 Vista general del producto
```
┌──────────── Aplicación Tisma (Rust, sobre módulos de SolidCraft) ───────────┐
│ CAD: bocetos, sólidos, árbol de operaciones, vista 3D (de SolidCraft)        │
│ + Paneles Tisma: Forma → Aero → Chasis WAAM → Choque → Fatiga → Informe,     │
│   semáforo de metas, visor de resultados (presiones, deformación, tensiones)│
│ + Panel opcional Fable 5.2 (agente administrado; mismas acciones vía MCP)    │
└───────────────────────────────┬──────────────────────────────────────────────┘
                                │ STEP + órdenes de cálculo (API local)
                ┌───────────────▼────────────────┐
                │ Motor Tisma (Python): todo §5.1–5.15 │
                └──────────────────────────────────┘
```
El motor (lo que sigue) es independiente de la interfaz: se usa desde la app, desde
línea de comandos o desde un servidor.

Paquete Python `tisma` que orquesta herramientas externas. Cada etapa: lee parámetros +
salidas de etapas previas, escribe sus resultados en una carpeta propia, y se cachea por
hash de sus entradas (si nada cambió, no se recalcula).

```
vehiculo.yaml ─► geometría ─► aero ─► casos de carga ─► optimización topológica
                    │                                         │
                    │                                  reglas WAAM + segmentación
                    │                                         │
                    └──────────► chasis CAD final ◄───────────┘
                                      │
          ┌───────────┬───────────────┼──────────────┬──────────────┐
       rigidez     fatiga          choque     distorsión impresión  energía
          └───────────┴───────────────┴──────────────┴──────────────┘
                                      ▼
                              informe HTML + ParaView
```

### 5.1 Parámetros del vehículo
`vehiculo.yaml`: dimensiones, distancia entre ejes, vías, posición de ocupantes y batería,
masas, propulsión, material, celda WAAM, casos de carga y de choque a correr.
Validado con esquema al cargar (errores claros si falta o sobra algo).

### 5.2 Geometría — CadQuery (exportable a FreeCAD)
- Carrocería paramétrica de baja resistencia inspirada en el XL1 (gota alargada, cola
  truncada tipo Kamm, ruedas traseras carenadas), definida por curvas de control.
- "Volumen de diseño" del chasis = espacio disponible menos zonas prohibidas (habitáculo
  con maniquí de ocupantes de percentil 95, batería, ruedas con su recorrido y giro,
  motor).
- Salidas: STEP para CAD, STL limpio para mallado CFD.

### 5.3 Aerodinámica — OpenFOAM
- `snappyHexMesh` + `simpleFoam`, turbulencia k-ω SST, suelo móvil, ruedas rotantes.
- Estudio de independencia de malla obligatorio antes de dar números finales.
- Salidas: Cd, CdA, sustentación por eje (Cl delantero/trasero), mapas de presión,
  y presiones mapeadas como cargas sobre la estructura. Viento lateral (yaw 0°, 5°, 10°).

### 5.4 Casos de carga
Generados desde parámetros: bache vertical (3 g), frenada (1 g), curva (1 g),
combinados, torsión (rigidez torsional), cargas aerodinámicas a velocidad máxima,
anclajes de suspensión, cinturones y asientos.

### 5.5 Optimización topológica — CalculiX + BESO
- Herramienta open source basada en CalculiX (p. ej. `beso`), sobre el volumen de diseño.
- Restricciones WAAM: ángulo de voladizo máximo según dirección de impresión, espesor
  mínimo de pared (cordón), tamaño mínimo de detalle.
- Salida: forma optimizada → reconstruida como sólido CAD limpio (paso semi-manual
  asistido; ver §7).

### 5.6 Reglas WAAM y segmentación
- Verifica imprimibilidad (voladizos, espesores, accesos de la antorcha).
- Divide el chasis en segmentos que caben en la celda; diseña y señala las uniones
  como zonas críticas para fatiga y choque.

### 5.7 Biblioteca de materiales WAAM
- Acero ER70S-6 y aluminio ER5356 (otros añadibles).
- Propiedades **anisotrópicas** (dirección de capa vs transversal), factores de reducción
  por porosidad/defectos, curvas S-N para fatiga con superficie bruta de impresión,
  parámetros de plasticidad y rotura para choque (p. ej. Johnson-Cook).
- Valores iniciales de literatura, **cada uno con su referencia**, marcados como
  "a validar". El sistema permite reemplazarlos por resultados de probetas impresas en la
  propia celda del usuario (recomendado antes de construir).

### 5.8 Verificación estructural
- **Rigidez** (CalculiX): torsional y flexión.
- **Fatiga** (CalculiX + post-proceso Python): espectros de carga de ruta, conteo
  rainflow, daño acumulado, con factores WAAM y atención especial a uniones.
- **Choque** (OpenRadioss), escenarios estándar no atados a una norma:
  frontal total contra muro rígido 50 km/h, frontal con offset 40 % 56 km/h,
  lateral contra poste 32 km/h, lateral con barrera móvil 50 km/h, aplastamiento de techo,
  vuelco. Criterios: intrusión en el espacio de supervivencia, **intrusión en la zona de
  batería**, pulso de aceleración en el habitáculo, energía absorbida, rotura de material.
- **Distorsión de impresión** (CalculiX térmico-mecánico, método de deformación inherente):
  deformación y tensiones residuales por segmento; opcionalmente se pasan a fatiga/choque.

- **Absorción de energía por metal WAAM (riesgo principal).** Como las zonas de
  deformación también son impresas, el modelo de plasticidad y **rotura** del material
  WAAM (anisotrópico, sensible a defectos) decide la validez del choque. Se exige:
  validar el modelo de rotura contra ensayos publicados de tubos/estructuras WAAM
  aplastados; estudio de sensibilidad (correr cada choque con propiedades nominales y
  reducidas); y marcar como "confianza baja" todo resultado de choque hasta tener ensayos
  propios. El diseño admite añadir cajas de impacto convencionales más adelante sin
  rehacer el flujo.
- **Uniones**: cada unión entre segmentos se modela según su tipo en `vehiculo.yaml`
  (soldada: material de zona afectada por el calor y clase de fatiga de soldadura;
  atornillada: conectores con precarga y modo de fallo propio).

### 5.9 Energía y desempeño — Python
Consumo en ciclos (WLTP clase adecuada, ciclo urbano, autopista a 90/110 km/h),
autonomía, velocidad máxima continua y pico, aceleración, usando CdA del §5.3, masa
total, resistencia a la rodadura y eficiencias del tren motriz.

### 5.10 Informes
HTML por corrida: parámetros usados, versiones de herramientas, resultados clave con
semáforo frente a objetivos, nivel de confianza y supuestos, enlaces a archivos ParaView.
Comparación entre variantes (p. ej. acero vs aluminio).

### 5.11 Validación de las herramientas (antes de usarlas en el auto)
- CFD: cuerpo de Ahmed (Cd de referencia publicado).
- Topología: viga en voladizo / MBB clásica.
- Choque: tubo de aplastamiento axial con resultado experimental publicado.
- Fatiga/FEA: casos analíticos.
Estos casos forman parte de la suite de pruebas.

### 5.12 Objetivos numéricos y función del optimizador *(mis decisiones, editables en `vehiculo.yaml`)*
- Optimizador: **mínima masa** sujeta a rigidez torsional/flexión mínimas y tensión
  admisible (con factores WAAM) en todos los casos de carga.
- Objetivos por defecto: rigidez torsional ≥ 12 kN·m/° (orden de un deportivo pequeño);
  intrusión en zona de batería = 0 mm (margen ≥ 20 mm); intrusión en espacio de
  supervivencia bajo el umbral configurable; pulso medio en habitáculo frontal ≤ 30 g;
  vida a fatiga 200 000 km con supervivencia 97,5 %; autonomía ≥ 150 km a 90 km/h.
- El informe colorea cada resultado contra estos objetivos.

### 5.13 Del resultado topológico al chasis verificado *(mi decisión)*
- Camino automático: la forma optimizada se suaviza y remalla directamente (sin CAD) y
  se verifica (rigidez, fatiga, choque preliminar). Así `tisma run all` corre de punta a
  punta sin intervención para comparar variantes.
- Camino de diseño final: la etapa de verificación acepta además un **chasis CAD
  reconstruido por el usuario** (STEP). Si cambia algo aguas arriba, el informe marca ese
  CAD como desactualizado en vez de usarlo en silencio.

### 5.14 Datos faltantes de material *(mi decisión)*
- Si falta un valor WAAM, se usa el valor base con un **factor de reducción conservador**
  documentado y el resultado se marca "confianza baja". Nunca se usa silenciosamente un
  valor de catálogo.
- Calibración de distorsión (deformación inherente) por defecto desde literatura,
  reemplazable cuando haya parámetros de proceso y probetas reales.

### 5.15 Historias de carga para fatiga *(mi decisión)*
Programa de durabilidad sintético por bloques construido desde los casos de carga del §5.4
(número de eventos por cada 1000 km de cada tipo: baches, frenadas, curvas), con regla de
Miner. Se deja el formato abierto a importar historias medidas más adelante.

### 5.16 Aplicación Tisma sobre SolidCraft
Hallazgos de la revisión del código de SolidCraft (versión 0.53, 2026-12-01):
- Espacio de trabajo Rust de 43 módulos bien separados (núcleo geométrico propio
  "SolidCore", interfaz del núcleo, vista 3D, kit de interfaz, disposición de paneles,
  intercambio de formatos, servidor MCP), por lo que es viable construir otra app sobre
  ellos. No están publicados en crates.io: se dependerá de ellos por git, fijando versión.
- Cliente Python oficial para manejar SolidCraft (útil para que el motor y Fable generen
  geometría) y servidor MCP.
- **Cómo se reutiliza (corregido tras revisión):** la interfaz CAD de SolidCraft vive casi
  entera en un módulo (`ui-egui`). Construir "sobre sus módulos" significa en la práctica
  **reutilizar ese módulo y la estructura de su app**, añadiendo los paneles Tisma, y
  sincronizar con el proyecto original de forma regular (es 0.x y publica a diario, así que
  habrá cambios que adaptar). Se fija como origen `tangency-labs/solidcraft`. *(Mi decisión.)*
- SolidCraft 0.53 ya tiene paneles y espacios de trabajo para complementos (WASM aislado,
  sin red ni procesos), pero un complemento no podría hablar con el motor ni llevar marca
  propia, así que no cumple "una sola app Tisma". Se descarta como vía principal.
- **Limitación actual:** superficies avanzadas en desarrollo (6 de 14 piezas). Por eso la carrocería aerodinámica la **genera el motor**
  de forma paramétrica (§5.2) y se abre en la app para ajustes.
- Lo que haga falta en el núcleo de SolidCraft se propone al proyecto original en vez de
  modificarlo localmente; los cambios locales se mantienen mínimos y aislados.
- Licencias: código MIT/Apache-2.0; **nombre, logo, ícono de app y los íconos de interfaz
  marcados en ATTRIBUTION.md son marca de SolidCraft** → Tisma usa su propia marca e
  íconos propios donde corresponda.
- La app habla con el motor por una API local (lanzar etapas, seguir progreso, leer
  resultados); el visor de resultados muestra mallas con campos (presión, tensión,
  deformación) y animaciones de choque.

### 5.17 IA opcional: Claude Fable 5.2
- **Agente administrado por Anthropic (Managed Agents, beta)** con `claude-fable-5-2`.
  El usuario lo activa con su propia cuenta/clave; sin ella el panel no aparece.
- Herramientas del agente = las mismas acciones de la app: leer/editar parámetros,
  modelar vía MCP de SolidCraft, lanzar etapas del motor, leer resúmenes de resultados.
  Las simulaciones largas corren en la máquina del usuario; el agente espera su resultado.
- **Diseño:** el usuario pide un objetivo ("bajar el Cd 5 % sin perder rigidez"); el agente
  propone variantes, las simula y reporta.
- **Testeo:** el agente revisa resultados como un ingeniero escéptico (convergencia de
  malla, energía de hourglass y balance de energía en choque, coherencia entre etapas,
  confianza del material) y escribe un informe de dudas.
- **Límites:** no puede cambiar metas, factores de seguridad ni la biblioteca de
  materiales sin aprobación explícita; todo cambio pasa la misma verificación y queda
  registrado; la decisión de imprimir es siempre humana.
- **Costo:** Fable 5.2 cuesta US$8 / US$40 por millón de tokens (entrada/salida); el
  agente recibe resúmenes, nunca archivos de simulación completos. Se activa el respaldo
  automático del servidor ante rechazos (`fallbacks`), como recomienda Anthropic.

### 5.18 Fuente de verdad de la geometría *(mi decisión)*
- Los **parámetros** (`vehiculo.yaml`) son la fuente de verdad. El motor genera la
  carrocería base (CadQuery/OpenCASCADE, maduro para superficies tipo loft) y la app la
  importa como "cuerpo base".
- Los parámetros se editan en un panel de la app. Las ediciones libres en el CAD se guardan
  como una **versión manual** del cuerpo; si cambian los parámetros, la app la marca como
  desactualizada (como el chasis en §5.13) y nunca la sobrescribe en silencio.
- La caché de etapas usa el hash del cuerpo realmente usado (base o manual).

### 5.19 Cómo alcanza el agente las herramientas locales *(mi decisión)*
- El motor Tisma corre como **servicio local** (siempre activo mientras haya trabajos).
  Las herramientas del agente administrado son herramientas propias ("custom tools") que
  ese servicio ejecuta y responde; así el agente puede esperar simulaciones de horas sin
  que la ventana de la app deba quedar abierta.
- Para modelar, el servicio reenvía al MCP de SolidCraft dentro de la app (solo con la app
  abierta).
- **Privacidad:** Fable 5.2 exige retención de datos de 30 días en Anthropic; al activar la
  IA, la app avisa que los resúmenes del vehículo que vea el agente se envían a Anthropic.

### 5.20 Plantillas de vehículo (alcance genérico, pedido del usuario)
El usuario quiere diseñar "desde un kart hasta un F1, un auto, una camioneta o lo que sea",
empezando por vehículos terrestres. Cada plantilla define tipo de chasis, materiales, casos
de carga, escenarios de choque y metas propias; el motor no supone nada de un tipo concreto.
Orden *(mi propuesta)*:
1. Auto liviano eléctrico tipo XL1, chasis WAAM (la del usuario).
2. Kart: chasis tubular modelado con vigas; su flexión hace de suspensión.
3. Camioneta: chasis de largueros, carga útil, remolque, torsión, vuelco.
4. Monoplaza tipo F1/sport: monocasco de fibra de carbono (modelo de material compuesto
   y su rotura en choque) y aerodinámica con carga vertical y efecto suelo.
Tipos de chasis que el motor debe soportar: monocasco/WAAM, tubular, largueros, compuesto.

## 6. Ejecución y entorno
- Todas las herramientas empaquetadas en un **contenedor Docker** con versiones fijas,
  para correr igual en el PC del usuario o en un servidor en la nube.
- Interfaz principal: la app Tisma (Windows, macOS, Linux). También línea de comandos:
  `tisma run <etapa>`, `tisma run all`, `tisma report`.
- Cálculo en paralelo (MPI) donde las herramientas lo soportan.
- *(Mi decisión:)* v1 corre el motor **localmente**: nativo en Linux, WSL2 en Windows,
  Docker en macOS (en Apple Silicon los solvers x86 van emulados o compilados para ARM).
  La API del motor se diseña para poder usarse en remoto más adelante (autenticación y
  envío de mallas grandes), pero el motor remoto no entra en v1.
- *(Mi decisión: el hardware del usuario es desconocido; se diseña para una estación Linux
  de ≥16 núcleos y ≥64 GB RAM o equivalente en la nube, y corre más lento en menos.)*

## 7. Lo que queda a criterio del constructor
- Estructura interna de carpetas y módulos del paquete.
- Formato de caché y de resultados intermedios.
- Parámetros numéricos concretos de mallado y solvers (dentro de lo validado en §5.11).
- Cómo se reconstruye el resultado topológico como CAD (automático donde se pueda,
  asistido donde no).
- Orden de construcción, siempre que la validación de cada herramienta preceda a su uso.

## 8. Decisiones pendientes (del vehículo, no bloquean el programa)
- Nombre comercial y marca de la app (por ahora "Tisma").
- **Distribución** (uso propio vs. público): define si hay que redibujar ~526 íconos de
  interfaz con licencia de marca de SolidCraft o pedir permiso, instaladores por sistema
  y cumplimiento de licencias GPL de los solvers incluidos.
- Método de unión de los segmentos (soldado / atornillado / mixto).
- País y categoría legal (cuadriciclo L7e vs auto completo).
- Material final del chasis (el programa compara).
- Volumen de la celda WAAM.
- Medidas y formato de la batería M2.
- Disposición exacta de asientos y dimensiones del habitáculo.
