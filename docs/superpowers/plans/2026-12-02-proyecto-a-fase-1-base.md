# Proyecto A · Fase 1 (Base) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dejar funcionando el esqueleto del motor de simulación Tisma: parámetros de vehículo validados, marco de etapas con caché, geometría paramétrica de carrocería y zonas de paquete, modelo de energía/desempeño, informe HTML con semáforo de metas, entorno reproducible con las herramientas externas y diagnóstico `tisma doctor`.

**Architecture:** Paquete Python `tisma` con CLI. Cada etapa (`geometry`, `energy`, luego `aero`, `fea`, `crash`…) implementa una interfaz común, lee la configuración del vehículo y las salidas de etapas previas, y escribe en `runs/<id>/<etapa>/`, cacheada por hash de entradas. Las herramientas pesadas (OpenFOAM, CalculiX, OpenRadioss) viven en una imagen Docker con versiones fijas; en esta fase solo se instalan y verifican, no se usan.

**Tech Stack:** Python ≥ 3.11, pydantic v2, PyYAML, Typer, CadQuery (OpenCASCADE), trimesh, Jinja2, pytest; Docker (Ubuntu 24.04) con OpenFOAM, CalculiX, OpenRadioss.

**Spec:** `docs/superpowers/specs/2026-12-01-tisma-simulador-design.md`

## Global Constraints

- El motor es **genérico**: nada específico de un vehículo fuera de las plantillas en `templates/` (§5.20). Tipos de chasis admitidos en el esquema: `waam_monocoque`, `tubular`, `ladder`, `composite_monocoque`.
- Identificadores de código y claves YAML en inglés (proyecto público); textos para el usuario (CLI, informe) en español. *(Decisión del plan: el spec nombraba `vehiculo.yaml`; se usa `vehicle.yaml` y plantillas en `templates/`.)*
- Nunca usar en silencio un valor de material de catálogo; todo resultado lleva nivel de confianza y supuestos (§2, §5.14).
- Reproducibilidad: cada corrida registra los parámetros, la versión de Tisma y las versiones de herramientas externas (§2, §5.10).
- No usar el nombre, logo ni íconos de SolidCraft (§5.16).
- Unidades SI en todo el motor (m, kg, s, W, J); la plantilla puede escribir km/h y kWh solo en campos cuyo nombre lo indique (`_kmh`, `_kwh`).
- Valores de la plantilla XL1 (§3): motor 14 kW continuo / 20 kW pico; batería LFP 10 kWh, 96 kg; material de chasis parámetro (`ER70S-6` o `ER5356`).
- Metas por defecto (§5.12): rigidez torsional ≥ 12 kN·m/°; intrusión en batería 0 mm con margen ≥ 20 mm; pulso medio frontal ≤ 30 g; fatiga 200 000 km al 97,5 %; autonomía ≥ 150 km a 90 km/h.

## Review Focus

1. Un YAML con clave mal escrita, unidad equivocada o valor fuera de rango → error en español que nombra la clave y el valor esperado, nunca un traceback.
2. Parámetros geométricamente imposibles (batería más larga que la distancia entre ejes, ocupante que no entra bajo el techo) → error de validación claro antes de generar geometría.
3. Cambiar un parámetro invalida solo las etapas que dependen de él; cambiar un comentario o el orden de claves del YAML **no** invalida la caché.
4. Falta una herramienta externa o tiene otra versión → `tisma doctor` dice cuál, qué versión espera y cómo instalarla; las etapas que no la necesitan siguen funcionando.
5. Rutas con espacios y caracteres no ASCII (`~/Diseños/mi auto ñ/`) → todo funciona igual.

Cada punto tiene su prueba en la tarea que lo posee (Tareas 2, 2, 3, 7, 3).

---

## File Structure

```
pyproject.toml                    paquete, dependencias, entry point `tisma`
CLAUDE.md                         contexto para sesiones locales de Claude Code
README.md                         instalación y uso (español)
docker/Dockerfile                 imagen con herramientas externas fijadas
docker/versions.toml              versiones esperadas (fuente única para doctor)
src/tisma/__init__.py             __version__
src/tisma/cli.py                  comandos Typer
src/tisma/config/schema.py        modelos pydantic del vehículo
src/tisma/config/loader.py        carga YAML + errores legibles
src/tisma/config/checks.py        validaciones geométricas cruzadas
src/tisma/pipeline/stage.py       interfaz Stage + contexto
src/tisma/pipeline/cache.py       hash canónico de entradas
src/tisma/pipeline/runner.py      ejecución con caché y registro de corrida
src/tisma/stages/geometry/body.py         carrocería paramétrica
src/tisma/stages/geometry/package.py      zonas de paquete (ocupantes, batería, ruedas)
src/tisma/stages/geometry/stage.py        etapa `geometry`
src/tisma/stages/energy/model.py          física de resistencia y energía
src/tisma/stages/energy/stage.py          etapa `energy`
src/tisma/report/build.py         informe HTML
src/tisma/report/templates/report.html.j2
src/tisma/doctor.py               diagnóstico de herramientas
templates/xl1_waam.yaml           plantilla del auto del usuario
tests/...                         espejo de src/
```

---

### Task 1: Esqueleto del paquete y CLI

**Files:**
- Create: `pyproject.toml`, `src/tisma/__init__.py`, `src/tisma/cli.py`, `tests/test_cli.py`, `.gitignore` (incluye `runs/`, `.venv/`)

**Interfaces:**
- Produces: `tisma.__version__ = "0.1.0"`; app Typer `tisma.cli:app` con entry point `tisma`; subcomandos registrados en tareas posteriores: `run`, `report`, `doctor`, `validate`.

- [ ] **Step 1: Write the failing test** — `test_version_command`: `CliRunner().invoke(app, ["--version"])` → `exit_code == 0` y `"0.1.0"` en la salida.
- [ ] **Step 2: Run** `pytest tests/test_cli.py -v` → FAIL (módulo inexistente).
- [ ] **Step 3: Implement** `pyproject.toml` (hatchling, `requires-python = ">=3.11"`, deps: pydantic>=2, pyyaml, typer, jinja2, trimesh, numpy; extra `cad = ["cadquery"]`; extra `dev = ["pytest"]`) y `cli.py` con opción `--version`.
- [ ] **Step 4: Run** `pip install -e ".[dev,cad]" && pytest -v` → PASS.
- [ ] **Step 5: Commit** `feat: package skeleton and tisma CLI`

### Task 2: Esquema del vehículo, carga y validaciones

**Files:**
- Create: `src/tisma/config/schema.py`, `loader.py`, `checks.py`, `templates/xl1_waam.yaml`, `tests/config/test_schema.py`, `tests/config/test_checks.py`
- Modify: `src/tisma/cli.py` (comando `validate`)

**Interfaces:**
- Produces:
  - `class Vehicle(BaseModel)` con `model_config = ConfigDict(extra="forbid")` y secciones: `name: str`, `template: str`, `dimensions` (`length, width, height, wheelbase, track_front, track_rear, ground_clearance` en m), `body` (`frontal_area_m2: float | None`, `cd_estimate: float`, curvas de control: `nose_height`, `roof_height`, `tail_cut_height`, `tail_taper` adimensionales 0–1), `occupants` (`count: int`, `layout: Literal["side_by_side","tandem","staggered"]`, `percentile: Literal[50,95]`, `hip_point_x` m), `powertrain` (`motor_continuous_w`, `motor_peak_w`, `drivetrain_efficiency`), `battery` (`chemistry`, `capacity_kwh`, `mass_kg`, `usable_fraction`, `box: {length,width,height,x}` m), `mass` (`chassis_kg | None`, `body_kg`, `other_kg`, `driver_kg`), `tires` (`rolling_resistance`, `radius_m`), `chassis` (`type: Literal["waam_monocoque","tubular","ladder","composite_monocoque"]`, `material: str`, `joints: Literal["welded","bolted","mixed"] = "welded"`), `waam_cell` (`x,y,z` m | None), `targets` (claves de §5.12).
  - `load_vehicle(path: Path) -> Vehicle` — lanza `ConfigError(message_es: str)` con la ruta de la clave (`battery.box.length`) y el problema.
  - `check_geometry(v: Vehicle) -> list[str]` — lista de problemas en español; vacía si todo cabe.
  - CLI `tisma validate <yaml>` → exit 0 e "OK" o exit 1 con la lista de problemas.

- [ ] **Step 1: Write the failing tests**
  - `test_template_loads`: `load_vehicle("templates/xl1_waam.yaml")` → `powertrain.motor_continuous_w == 14000`, `motor_peak_w == 20000`, `battery.capacity_kwh == 10`, `battery.mass_kg == 96`, `battery.chemistry == "LiFePO4"`, `chassis.type == "waam_monocoque"`, `targets.torsional_stiffness_nm_per_deg == 12000`, `targets.range_km_at_90 == 150`.
  - `test_unknown_key_message`: YAML con `batery:` → `ConfigError` cuyo mensaje contiene `"batery"` y `"clave desconocida"`.
  - `test_out_of_range_message`: `drivetrain_efficiency: 1.4` → mensaje contiene `"powertrain.drivetrain_efficiency"` y `"entre 0 y 1"`.
  - `test_battery_longer_than_wheelbase`: `battery.box.length = wheelbase + 0.1` → `check_geometry` devuelve un ítem que contiene `"batería"`.
  - `test_occupant_head_clearance`: `dimensions.height` 0.9 m con ocupante p95 sentado → ítem que contiene `"ocupante"`.
  - `test_validate_cli_ok`: `tisma validate templates/xl1_waam.yaml` → exit 0.
- [ ] **Step 2: Run** `pytest tests/config -v` → FAIL.
- [ ] **Step 3: Implement** esquema, `load_vehicle` (traduce `ValidationError` de pydantic a mensajes en español con la ruta de la clave), `check_geometry` (altura sentada p95 = 0.97 m y p50 = 0.91 m desde el punto H, más 0.05 m de holgura y el espesor de piso 0.10 m; batería dentro de la distancia entre ejes y del ancho entre ruedas), plantilla XL1 con dimensiones iniciales propuestas (largo 4.0, ancho 1.75, alto 1.20, batalla 2.45, 2 ocupantes lado a lado, `cd_estimate: 0.20`, material `ER70S-6`), y comando `validate`.
- [ ] **Step 4: Run** `pytest tests/config -v` → PASS.
- [ ] **Step 5: Commit** `feat: vehicle schema, loader with Spanish errors, geometry checks, XL1 template`

### Task 3: Marco de etapas, caché y registro de corridas

**Files:**
- Create: `src/tisma/pipeline/stage.py`, `cache.py`, `runner.py`, `tests/pipeline/test_runner.py`
- Modify: `src/tisma/cli.py` (comando `run`)

**Interfaces:**
- Consumes: `Vehicle`, `load_vehicle` (Task 2).
- Produces:
  - `class Stage(Protocol)`: `name: str`; `depends_on: tuple[str, ...]`; `input_keys: tuple[str, ...]` (rutas de claves del vehículo que lee, p. ej. `"body"`, `"dimensions"`); `tools: tuple[str, ...]` (herramientas externas que exige, vacío si ninguna); `run(ctx: StageContext) -> StageResult`.
  - `@dataclass StageContext`: `vehicle: Vehicle`, `out_dir: Path`, `inputs: dict[str, StageResult]`.
  - `@dataclass StageResult`: `metrics: dict[str, float]`, `files: dict[str, Path]`, `confidence: Literal["alta","media","baja"]`, `assumptions: list[str]`.
  - `input_hash(stage, vehicle, upstream_hashes: dict[str,str]) -> str` — SHA-256 del JSON canónico (claves ordenadas) de los `input_keys` + hashes de dependencias + `stage.name` + `tisma.__version__`.
  - `run_pipeline(vehicle_path: Path, targets: list[str], runs_dir: Path) -> dict[str, StageResult]` — resuelve dependencias, salta etapas con hash existente en `runs_dir/<hash>/<stage>/result.json`, escribe `run.json` con parámetros, versión y herramientas usadas.
  - Registro global `STAGES: dict[str, Stage]` en `runner.py`.
  - CLI `tisma run <yaml> <etapa|all> [--runs-dir runs]`.

- [ ] **Step 1: Write the failing tests** (con dos etapas falsas `a` y `b`, `b` depende de `a`, que cuentan ejecuciones):
  - `test_second_run_is_cached`: dos corridas seguidas → cada etapa se ejecuta una vez.
  - `test_param_change_invalidates_dependents_only`: cambiar una clave que solo lee `b` → `a` cacheada, `b` re-ejecutada; cambiar una que lee `a` → ambas re-ejecutadas.
  - `test_yaml_comment_and_key_order_do_not_invalidate`: reescribir el YAML con un comentario y claves reordenadas → nada se re-ejecuta.
  - `test_run_record`: `run.json` contiene `tisma_version` y los parámetros cargados.
  - `test_non_ascii_paths`: `runs_dir = tmp_path / "Diseños" / "mi auto ñ"` → la corrida termina y escribe `result.json`.
- [ ] **Step 2: Run** `pytest tests/pipeline -v` → FAIL.
- [ ] **Step 3: Implement** los tres módulos y el comando `run`.
- [ ] **Step 4: Run** `pytest tests/pipeline -v` → PASS.
- [ ] **Step 5: Commit** `feat: stage framework with input-hash cache and run records`

### Task 4: Etapa `geometry` — carrocería paramétrica y zonas de paquete

**Files:**
- Create: `src/tisma/stages/geometry/body.py`, `package.py`, `stage.py`, `tests/stages/test_geometry.py`
- Modify: `src/tisma/pipeline/runner.py` (registrar etapa)

**Interfaces:**
- Consumes: `Vehicle`, `Stage`, `StageResult` (Tasks 2–3).
- Produces:
  - `build_body(v: Vehicle) -> cadquery.Workplane` — sólido cerrado: loft de secciones transversales tipo gota (nariz redondeada, techo según `roof_height`, cola truncada tipo Kamm a `tail_cut_height`, estrechamiento `tail_taper`); diseño original, no copia del XL1.
  - `build_package(v: Vehicle) -> dict[str, cadquery.Workplane]` con claves `"occupants"`, `"battery"`, `"wheels"` (cilindros con recorrido de suspensión ±0.08 m y giro de dirección ±30° como envolvente).
  - Etapa `geometry` (`input_keys = ("dimensions","body","occupants","battery","tires")`, `tools = ()`): escribe `body.step`, `body.stl`, `package.step`; métricas `frontal_area_m2`, `volume_m3`, `length_m`, `width_m`, `height_m`; `confidence = "alta"`.
- [ ] **Step 1: Write the failing tests**
  - `test_body_matches_dimensions`: bounding box del cuerpo de la plantilla = largo/ancho/alto del YAML ± 1 mm.
  - `test_stl_is_watertight`: `trimesh.load(body.stl).is_watertight` es `True`.
  - `test_frontal_area_reasonable`: para la plantilla XL1, `1.4 <= frontal_area_m2 <= 1.9`.
  - `test_package_inside_body`: ocupantes y batería quedan dentro del cuerpo (volumen de intersección ≥ 99 % del volumen de cada zona).
  - `test_geometry_stage_files`: `run_pipeline(..., ["geometry"])` produce los tres archivos y `step` re-importable con `cadquery.importers.importStep`.
- [ ] **Step 2: Run** `pytest tests/stages/test_geometry.py -v` → FAIL.
- [ ] **Step 3: Implement** (área frontal = área de la proyección de la malla STL sobre el plano YZ; el `cd_estimate` no se usa aquí).
- [ ] **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** `feat: parametric body and packaging zones (geometry stage)`

### Task 5: Etapa `energy` — consumo, autonomía y velocidad máxima

**Files:**
- Create: `src/tisma/stages/energy/model.py`, `stage.py`, `tests/stages/test_energy.py`
- Modify: `src/tisma/pipeline/runner.py`

**Interfaces:**
- Consumes: métricas de `geometry` (`frontal_area_m2`); en fases siguientes `aero` reemplazará el CdA estimado.
- Produces:
  - `wheel_power_w(v_ms: float, cda_m2: float, mass_kg: float, crr: float, rho: float = 1.2, g: float = 9.81) -> float` = ½ρ·CdA·v³ + Crr·m·g·v.
  - `top_speed_kmh(power_w: float, eta: float, cda_m2, mass_kg, crr) -> float` (bisección sobre `wheel_power_w = power_w·eta`).
  - `consumption_kwh_per_100km(v_ms, eta_total, ...) -> float`; `range_km(capacity_kwh, usable_fraction, consumption) -> float`.
  - Etapa `energy` (`depends_on=("geometry",)`, `input_keys=("powertrain","battery","mass","tires","body")`): métricas `consumption_90_kwh_100km`, `consumption_110_kwh_100km`, `range_90_km`, `top_speed_continuous_kmh`, `top_speed_peak_kmh`; `confidence = "baja"` con supuesto `"CdA estimado (cd_estimate × área frontal); se reemplaza con CFD en la fase 2"`. Masa total = suma de `mass` + `battery.mass_kg`; si `chassis_kg` es `None`, supuesto explícito con el valor provisional usado.
- [ ] **Step 1: Write the failing tests** (valores de referencia calculados con CdA = 0.19 × 1.5 = 0.285 m², m = 600 kg, Crr = 0.008):
  - `test_wheel_power_90kmh`: `wheel_power_w(25, 0.285, 600, 0.008) == pytest.approx(3849.1, rel=1e-3)`.
  - `test_top_speed_continuous`: `top_speed_kmh(14000, 0.9, 0.285, 600, 0.008) == pytest.approx(143.05, abs=0.1)`.
  - `test_top_speed_peak`: con 20000 W → `pytest.approx(162.98, abs=0.1)`.
  - `test_consumption_and_range`: η total 0.85 → `consumption_kwh_per_100km ≈ 5.031 (rel 1e-3)`; `range_km(10, 0.95, 5.031) ≈ 188.8 (abs 0.5)`.
  - `test_energy_stage_flags_low_confidence`: corrida de la plantilla → `confidence == "baja"` y el supuesto del CdA presente.
- [ ] **Step 2: Run** → FAIL. **Step 3: Implement.** **Step 4: Run** → PASS.
- [ ] **Step 5: Commit** `feat: energy and performance stage`

### Task 6: Informe HTML con semáforo de metas

**Files:**
- Create: `src/tisma/report/build.py`, `src/tisma/report/templates/report.html.j2`, `tests/report/test_report.py`
- Modify: `src/tisma/cli.py` (comando `report`)

**Interfaces:**
- Consumes: `run.json` y `result.json` de cada etapa (Task 3); `targets` (Task 2).
- Produces: `build_report(run_dir: Path) -> Path` (escribe `report.html`); `evaluate_targets(vehicle, results) -> list[TargetRow]` con `TargetRow(name_es, value, target, status: Literal["ok","warn","fail","pending"])` — `pending` cuando la etapa que la mide aún no existe (rigidez, choque, fatiga en esta fase); `warn` cuando cumple pero con `confidence == "baja"`. CLI `tisma report <run_dir>`.
- [ ] **Step 1: Write the failing tests**
  - `test_range_target_status`: `range_90_km = 188.8`, meta 150, confianza baja → `status == "warn"`.
  - `test_missing_stage_is_pending`: sin etapa `fea` → fila de rigidez torsional con `status == "pending"`.
  - `test_report_contains_versions_and_assumptions`: el HTML contiene `tisma_version` y el texto del supuesto del CdA.
- [ ] **Step 2–4:** Run → FAIL; implement; run → PASS.
- [ ] **Step 5: Commit** `feat: HTML report with target traffic lights`

### Task 7: Entorno reproducible y `tisma doctor`

**Files:**
- Create: `docker/Dockerfile`, `docker/versions.toml`, `src/tisma/doctor.py`, `tests/test_doctor.py`
- Modify: `src/tisma/cli.py` (comando `doctor`), `src/tisma/pipeline/runner.py` (antes de ejecutar una etapa, verificar sus `tools`)

**Interfaces:**
- Produces:
  - `versions.toml` con `[tools.openfoam]`, `[tools.calculix]`, `[tools.openradioss]`: `version`, `command` para consultar versión, `install_hint_es`.
  - `check_tools(spec_path: Path = default) -> list[ToolStatus]` con `ToolStatus(name, expected, found: str | None, ok: bool, hint_es)`.
  - `run_pipeline` lanza `MissingToolError(message_es)` solo para etapas cuyas `tools` fallan; las demás corren.
  - CLI `tisma doctor` → tabla; exit 0 si todo ok, 1 si falta algo.
  - Imagen Docker: Ubuntu 24.04, OpenFOAM (versión de openfoam.org fijada en `versions.toml`), CalculiX `ccx`, OpenRadioss (binarios de release fijados), Python 3.11+ con `tisma[cad]` instalado.
- [ ] **Step 1: Write the failing tests** (con `shutil.which` y `subprocess.run` simulados):
  - `test_missing_tool_reported`: `ccx` ausente → `ToolStatus(ok=False)` y `hint_es` no vacío en la salida de `tisma doctor`, exit 1.
  - `test_wrong_version_reported`: versión distinta → mensaje con esperada y encontrada.
  - `test_stage_without_tools_still_runs`: falta todo → `geometry` y `energy` corren; una etapa falsa con `tools=("calculix",)` lanza `MissingToolError`.
- [ ] **Step 2–4:** Run → FAIL; implement; run → PASS.
- [ ] **Step 5: Verify image** `docker build -t tisma:dev docker/ && docker run --rm tisma:dev tisma doctor` → exit 0 con las tres herramientas `ok`.
- [ ] **Step 6: Commit** `feat: pinned tool environment and tisma doctor`

### Task 8: Documentación para uso local y sesiones de Claude Code

**Files:**
- Create: `README.md`, `CLAUDE.md`

**Interfaces:**
- Produces: `README.md` (español): qué es Tisma, instalación en Linux, Windows (WSL2) y macOS (Docker), `tisma validate / run / report / doctor`, aviso de que los resultados orientan y no certifican. `CLAUDE.md`: enlaces al spec y a este plan, restricciones globales de arriba, cómo correr las pruebas, convención de idioma, y la regla de que no se modifican metas ni factores de seguridad sin aprobación del usuario.
- [ ] **Step 1: Verify** en una máquina limpia siguiendo solo el README: `tisma run templates/xl1_waam.yaml all && tisma report runs/<id>` produce un `report.html` con autonomía ≈ 189 km (con CdA de la geometría puede diferir) marcada en amarillo, y filas pendientes para rigidez, choque y fatiga.
- [ ] **Step 2: Commit** `docs: README and CLAUDE.md for local sessions`

---

## Fuera de esta fase (planes siguientes)

Fase 2 aerodinámica (OpenFOAM + validación con cuerpo de Ahmed, reemplaza el CdA estimado), fase 3 estructura (CalculiX, BESO, materiales WAAM, fatiga), fase 4 choque (OpenRadioss + validación de tubo), fase 5 distorsión de impresión; luego proyecto B (app sobre SolidCraft y Fable).
