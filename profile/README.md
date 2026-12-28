# GTOpt Community

<img src="banner.png" width="100%"
     alt="GTOpt Community: open-source energy-system optimization / optimización abierta de sistemas energéticos. Electricity, water, fuels, hydrogen, ammonia and heat, from 15 minutes to 30 years.">

**GTOpt** is an open-source optimizer for **planning and operating
energy systems**: generation, transmission, storage and demand expansion,
hydrothermal scheduling with SDDP, and unit commitment and dispatch. It
builds sparse LP/MIP models in C++ and solves them with the solver of
your choice (HiGHS, CBC/CLP, SCIP, cuOpt, CPLEX, Gurobi, MindOpt).

### One consistent model, from minutes to decades

The same formulation of electricity, water, fuels and LNG, hydrogen,
ammonia and heat is used from **daily operation** (15-minute to hourly
blocks) through the **medium term** (months to years, SDDP) to
**expansion planning** (decades). The scales are coupled through SDDP
optimality cuts (water values, storage opportunity costs) and
feasibility cuts (reservoir levels, water rights), so results agree
across horizons.

### Highlights

- **National scale**: built and validated on the Chilean national system
  (SEN), with its network, hydro cascades and irrigation agreements;
  [real cases](https://github.com/gtopt-community/gtopt-cases) from
  Australia, Chile, Guatemala, Ireland, Peru and Poland are public.
- **Storage and water values**: reservoirs, cascades, pumped hydro and
  batteries, with water values and opportunity costs per block.
- **Emissions**: CO₂-eq and local pollutants, caps and prices by zone,
  marginal emission factors per bus and hour, and the CO₂ impact of
  storage.
- **Constraints without code**: PAMPL, an AMPL-like language for
  operating rules such as irrigation agreements.
- **Open and auditable**: published formulation, exportable LP files, LP
  fingerprints, and JSON + Parquet data readable by any tool.
- **Interoperable**: converters from PLP, PLEXOS, PSR SDDP, PSS/E,
  pandapower and more.
- **From laptop to server and GPU**, with careful memory use.
- **Next**: offer-based electricity markets (energy and ancillary
  services, capacity, transmission rights).

### Dynamics: gtopt-dynamics

**[gtopt-dynamics](https://github.com/gtopt-community/gtopt-dynamics)**
is the open-source RMS (phasor) time-domain simulator of the ecosystem,
the role PowerFactory RMS, PSS®E or ANDES play in a study: the dynamic
simulation runs on **the same network the optimizer plans and
dispatches**, so there is no second model to keep in sync.  Generator,
exciter, governor, stabilizer, renewable (WECC) and load models; three
integrators (BDF, trapezoidal, Chebyshev); under-frequency load shedding
and other protections; frequency metrics (nadir, RoCoF); validated
against published results and independent references.

<p align="center">
  <img src="ieee9_classical_swing.png" width="49%"
       alt="IEEE 9-bus rotor angles after a cleared fault">
  <img src="ieee39_ufls_frequency.png" width="49%"
       alt="IEEE 39-bus frequency after losing 830 MW, with and without load shedding">
</p>

*Left: the textbook IEEE 9-bus system (Anderson & Fouad, Example 2.6),
rotor swings after a fault cleared in 83 ms.  Right: the IEEE 39-bus
system loses an 830 MW unit; without under-frequency load shedding the
frequency collapses towards 55 Hz, with the scheme of Li et al. (IEEE
TPWRS 2020) three stages shed 1,006 MW and it recovers.*

### Repositories

**[gtopt](https://github.com/gtopt-community/gtopt)** is the optimization core,
**[gtopt-cases](https://github.com/gtopt-community/gtopt-cases)** has real
power-system cases ready to run with it, and
**[gtopt-dynamics](https://github.com/gtopt-community/gtopt-dynamics)**
is the time-domain simulator.  Three numerical projects support them:
**[gtlu](https://github.com/gtopt-community/gtlu)**, sparse LU,
**[HiGHS-dse](https://github.com/gtopt-community/HiGHS-dse)**, the HiGHS
fork that gtopt releases ship, and
**[cuOpt-plx](https://github.com/gtopt-community/cuOpt-plx)**, an
independent fork of NVIDIA cuOpt for GPUs.

| Repository | What it is |
|---|---|
| [gtopt](https://github.com/gtopt-community/gtopt) | Optimization core for the operation and expansion of energy systems: solver, Python tools, browser GUI and web service |
| [gtopt-cases](https://github.com/gtopt-community/gtopt-cases) | Real power-system cases built from data published by system operators: Australia (NEM week from the AEMO 2026 ISP), Chile (14 daily operation programmes, each scheduling one week, SDDP of 2, 5 and 23 years with the Laja and Maule irrigation agreements, the CEN PET 2027 transmission planning bases), Guatemala (NCP dispatch, PSS®E network, annual SDDP), Ireland (SEM unit-commitment week, fetched and converted on demand), Peru (COES SDDP 2026-2029) and Poland (3,374-bus DC OPF). Inputs only |
| [gtopt-dynamics](https://github.com/gtopt-community/gtopt-dynamics) | RMS (phasor) time-domain simulator on the same network as gtopt: machines, controls, renewables, protections and frequency metrics |
| [gtlu](https://github.com/gtopt-community/gtlu) | Generation and Transmission LU: sparse LU and Cholesky library in C++26 (MIT or Apache-2.0), optimised for the matrices of electric generation and transmission models but not limited to them. Its licence is separate from gtopt's, so other projects can include it, as HiGHS-dse and cuOpt-plx do |
| [HiGHS-dse](https://github.com/gtopt-community/HiGHS-dse) | Fork of the [HiGHS](https://github.com/ERGO-Code/HiGHS) LP/MIP solver (MIT), based on [1.16.1](https://github.com/ERGO-Code/HiGHS/releases/tag/v1.16.1), with patches for fast warm re-solves in SDDP and for large LPs |
| [cuOpt-plx](https://github.com/gtopt-community/cuOpt-plx) | Independent fork of [NVIDIA cuOpt](https://github.com/NVIDIA/cuopt) 26.10.01 (Apache-2.0; not an NVIDIA product), with corrections for large LPs and unit commitment on a GPU |

### Get started

- [README and quick start](https://github.com/gtopt-community/gtopt#quick-start)
- [Documentation](https://gtopt-community.github.io/gtopt/)
- [Real cases to run: gtopt-cases](https://github.com/gtopt-community/gtopt-cases)
  (Australia, Chile, Guatemala, Ireland, Peru, Poland)
- [Questions and ideas: Discussions](https://github.com/gtopt-community/gtopt/discussions)
  ([announcements](https://github.com/gtopt-community/gtopt/discussions/categories/announcements))
- [Contributing](https://github.com/gtopt-community/gtopt/blob/master/CONTRIBUTING.md)
  (a CLA is required for pull requests)
- [Licensing](https://github.com/gtopt-community/gtopt/blob/master/LICENSING.md):
  AGPL-3.0-or-later with a solver plugin exception, or a commercial
  licence; the Extension SDK is Apache-2.0
- **[White paper](https://github.com/gtopt-community/gtopt/blob/master/docs/white_paper/main.pdf)**:
  *GTOpt: Open-Source Energy-System Optimization, Consistent from
  Minutes to Decades* (preprint, 2026): formulation, methods,
  multi-scale coupling, validation and the comparison with the Chilean
  daily schedule
- [Publications](https://github.com/gtopt-community/gtopt/blob/master/PUBLICATIONS.md):
  the white paper, the FESOP paper
  ([IEEE KPEC 2022](https://doi.org/10.1109/KPEC54747.2022.9814781))
  and related work
- [Who uses GTOpt](https://github.com/gtopt-community/gtopt/blob/master/USERS.md):
  add your organization or group
- [Friends and collaborators](https://github.com/gtopt-community/gtopt/blob/master/FRIENDS.md)
- [Service providers](https://github.com/gtopt-community/gtopt/blob/master/PROVIDERS.md):
  maintenance and development of GTOpt, and energy studies and
  consulting, by
  [Black Bear Engineering SpA](https://www.blackbeareng.cl)

---

### En español

**GTOpt** es un optimizador abierto para **planificar y operar sistemas
energéticos**, desarrollado en Chile: expansión de generación,
transmisión, almacenamiento y demanda; programación hidrotérmica con
SDDP; y predespacho y despacho.

- **Un mismo modelo, de minutos a décadas**: la operación diaria
  (bloques de 15 minutos a una hora), el mediano plazo (meses a años) y
  la planificación (décadas) usan la misma formulación de electricidad,
  agua, combustibles y GNL, hidrógeno, amoníaco y calor, acoplados con
  cortes de optimalidad y factibilidad de SDDP.
- **Escala nacional**: probado en el SEN, con su red, cuencas y
  convenios de riego (Maule, Laja).
- **Valores del agua y costos de oportunidad** de embalses y baterías.
- **Emisiones** de CO₂ y contaminantes locales, factores marginales por
  barra y hora, e impacto del almacenamiento en la reducción de CO₂.
- **Abierto y auditable**: formulación publicada, LP exportable y datos
  en JSON y Parquet.
- **Próximo paso**: mercados con ofertas (energía y servicios
  complementarios, suficiencia, derechos de transmisión).

**Dinámica.** **[gtopt-dynamics](https://github.com/gtopt-community/gtopt-dynamics)**
es el simulador RMS en el dominio del tiempo del ecosistema (el rol de
PowerFactory RMS, PSS®E o ANDES), sobre la misma red que gtopt optimiza:
máquinas, controles, renovables, protecciones (EDAC por baja frecuencia)
y métricas de frecuencia (nadir, RoCoF), validado contra resultados
publicados y referencias independientes.  Las figuras de arriba muestran
el IEEE 9 barras clásico tras una falla y el IEEE 39 barras perdiendo
830 MW, con y sin desconexión automática de carga (EDAC).

**Repositorios.** Están disponibles
**[gtopt](https://github.com/gtopt-community/gtopt)**, el núcleo de
optimización de la operación e inversión de sistemas energéticos, y
**[gtopt-cases](https://github.com/gtopt-community/gtopt-cases)**, casos
reales listos para correr: Australia (una semana del NEM del ISP 2026 de
AEMO), Chile (14 programas diarios de operación del CEN, cada uno de una semana, SDDP de 2, 5 y 23 años
con los convenios de riego del Laja y del Maule, y las bases PLP de la
planificación de la transmisión PET 2027 del CEN), Guatemala (despacho NCP,
red PSS®E y SDDP anuales del AMM), Irlanda (una semana de unit commitment
del SEM, que se descarga y convierte en tu máquina), Perú (SDDP del COES
2026-2029) y Polonia (OPF DC de 3.374 barras).

Tres proyectos numéricos los apoyan:

- **[gtlu](https://github.com/gtopt-community/gtlu)** (Generation and
  Transmission LU): factorización LU y Cholesky de matrices dispersas en
  C++26 (MIT o Apache-2.0), optimizada para las matrices de los modelos de
  generación y transmisión eléctrica, pero no limitada a ellas.  Su
  licencia es distinta de la de gtopt para que otros proyectos puedan
  incluirla, como hacen HiGHS-dse y cuOpt-plx.
- **[HiGHS-dse](https://github.com/gtopt-community/HiGHS-dse)**: variante de
  [HiGHS](https://github.com/ERGO-Code/HiGHS)
  [1.16.1](https://github.com/ERGO-Code/HiGHS/releases/tag/v1.16.1) (MIT)
  que incluyen las versiones de gtopt, con mejoras para resolver de nuevo
  más rápido en SDDP y para LP grandes.
- **[cuOpt-plx](https://github.com/gtopt-community/cuOpt-plx)**: variante
  independiente de [NVIDIA cuOpt](https://github.com/NVIDIA/cuopt) 26.10.01
  (Apache-2.0; no es un producto de NVIDIA), con correcciones para LP
  grandes y predespacho en GPU.

**White paper.** La referencia del proyecto es
[*GTOpt: Open-Source Energy-System Optimization, Consistent from Minutes
to Decades*](https://github.com/gtopt-community/gtopt/blob/master/docs/white_paper/main.pdf)
(preprint, 2026), con la formulación, los métodos, la validación y la
comparación con el programa diario del CEN. Más publicaciones en
[PUBLICATIONS.md](https://github.com/gtopt-community/gtopt/blob/master/PUBLICATIONS.md).

¿Usas GTOpt? Agrega tu organización o grupo en
[USERS.md](https://github.com/gtopt-community/gtopt/blob/master/USERS.md). Los amigos y colaboradores del
proyecto están en
[FRIENDS.md](https://github.com/gtopt-community/gtopt/blob/master/FRIENDS.md),
y los servicios de mantenimiento y desarrollo de GTOpt, y de estudios
y consultorías en energía, de
[Black Bear Engineering](https://www.blackbeareng.cl), en
[PROVIDERS.md](https://github.com/gtopt-community/gtopt/blob/master/PROVIDERS.md).

Las contribuciones son bienvenidas; las preguntas pueden hacerse en
español en
[Discussions](https://github.com/gtopt-community/gtopt/discussions).
