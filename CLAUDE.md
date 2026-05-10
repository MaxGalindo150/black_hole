# Black Hole CUDA Tutorial — Project Context

## Goal

Construir una serie de tutoriales en YouTube que reproduzca y **supere** [kavan010/black_hole](https://github.com/kavan010/black_hole), portando la simulación a CUDA puro sobre RTX 4060. Objetivo doble:

- **Visualmente espectacular**: Doppler relativista, blackbody temperature mapping en el disco, disco volumétrico, post-process (bloom + ACES + skybox)
- **Técnicamente superior**: paso adaptativo RKF45, ocupancia tuneada, FP32 nativo, profiling con Nsight Compute

**Repo nuevo (este proyecto, port a CUDA)**: `/Users/maxgalindo/max/projects/physics/black_hole/`
**Reference repo (kavan010 original)**: `/Users/maxgalindo/max/projects/physics/black_hole_tut/`
Files clave para referencia: `geodesic.comp` (compute shader a portar), `black_hole.cpp` (host driver), `2D_lensing.cpp` (versión 2D).

---

## Tutorial Format Rules — CRITICAL

Esta es una serie en video, no solo un proyecto de código. Reglas que mandan sobre cómo Claude colabora:

1. **El usuario escribe TODO el código de simulación.** Claude provee infra (CMakeLists, .gitignore, headers de utilidad), nunca el código de los kernels o la lógica de física.
2. **Física superficial y rápida.** Mismo tono que el video original de kavan010: 30-60 seg de intuición visual por episodio, sin derivaciones, sin profundidad académica.
3. **Código en segundo plano del video.** El episodio se centra en el money shot visual. Código solo se muestra brevemente con la línea clave resaltada.
4. **Cada episodio = un wow moment.** Self-contained, termina con una revelación visual filmable.
5. **Hints socráticos en errores.** Cuando el usuario se atora, hints progresivos, no la respuesta directa.
6. **Confirmar antes de pasos no triviales.** Outline → aprobación → siguiente paso.
7. **Spanish first** en comunicación. Tecnicismos pueden quedar en inglés.

Por episodio Claude entrega:
- 🎯 Objetivo (qué se ve al final)
- 📚 Concepto CUDA nuevo
- 🗺️ Mapa del código (signatures, estructura — sin implementaciones)
- ✅ Checkpoint (qué debería compilar/correr)
- 🐛 Pitfalls comunes

---

## Episode Plan (10 episodios)

| # | Título | Concepto CUDA nuevo | Money shot |
|---|---|---|---|
| 0 | Hello GPU | Setup CMake + nvcc + sm_89 | `nvidia-smi` + vector add corriendo |
| 1 | 2D lensing → PNG | Memoria device, debugging headless | Primera imagen del lente 2D |
| 2 | GL/CUDA interop | `cudaGraphicsGLRegisterImage`, ventana realtime | BH 2D en ventana animada |
| 3 | 3D ray casting + cámara orbital | Structs en device, constant memory | Cámara orbita esfera negra |
| 4 | Geodésicas Schwarzschild RK4 | Port directo del `.comp` original | Anillo de Einstein |
| 5 | Disco de acreción ecuatorial | — | Primer "tipo Interstellar" |
| 6 | Paso adaptativo RKF45 | Shared memory, occupancy tuning | FPS triplicado en Nsight |
| 7 | Doppler + redshift + blackbody | — | Disco con un lado azul, otro naranja |
| 8 | Disco volumétrico | Ray marching dentro del volumen | Disco con grosor + scattering |
| 9 | Bloom + ACES tonemap + skybox | Post-process kernels | Imagen final tipo Gargantua |
| 10 | Profiling + polish | Nsight Compute deep dive | Métricas finales + reel highlights |

---

## Hardware & Environment

- **GPU**: RTX 4060 (Ada Lovelace, **sm_89**, 8GB VRAM, 3072 CUDA cores, RT/Tensor cores ociosos por ahora)
- **Host**: Ubuntu Server (sin desktop env)
- **Dev workflow**: edit en macOS → SSH al server → compilar + correr en server
- **Remote access**: Cloudflare Tunnel `axol-llm` (locally configured, NO dashboard-managed)
  - Hostname existente: `llm.eigencore.ai` (apunta al endpoint LLM, protegido por Cloudflare Access)
  - **SSH aún NO expuesto** — pendiente agregar ingress al `config.yml` cuando estemos físicamente en casa

---

## Display Strategy

- **Eps 0–4 (headless)**: render a PNG/MP4, `scp` los frames al Mac para revisar y editar el video
- **Eps 5+ (interactivo)**: agregar Sunshine + Moonlight (usa NVENC del 4060) cuando necesitemos demo en vivo para grabar

Razón de separar: simplifica los primeros episodios, evita el problema de X11 sobre SSH, y nos da tiempo para configurar streaming sin bloquear el contenido.

---

## Tech Stack & Conventions

- **C++17 + CUDA 12.x** (requerido para `sm_89`)
- **CMake ≥ 3.25** con `LANGUAGES CXX CUDA`, `CUDA_ARCHITECTURES 89`
- **Naming** (de `~/.claude/rules/cuda/coding-style.md`):
  - Kernels: `verbNounKernel` (`reduceFloatKernel`)
  - Host launch wrappers: mismo nombre sin `Kernel` (`reduceFloat`)
  - Device pointers: prefijo `d_` (`d_input`, `d_output`)
  - Host pinned: prefijo `h_`
  - Shared memory: prefijo `s_`
  - Constantes de tile/block: ALL_CAPS (`BLOCK_SIZE`, `TILE_M`)
- **Error handling**: macro `CUDA_CHECK` obligatoria en toda llamada CUDA API + `CUDA_LAUNCH_CHECK()` después de cada kernel launch
- **Memoria**: RAII wrappers o `thrust::device_vector`, **nunca** `cudaMalloc`/`cudaFree` raw en código final
- **Block size**: múltiplo de 32 (warp size), preferir 128 o 256
- **Pointer args**: `const __restrict__` en lo read-only

---

## Repo Layout

```
black_hole/              # root del repo nuevo (CUDA)
├── CMakeLists.txt
├── README.md            # outline público para viewers
├── CLAUDE.md            # este archivo (interno, project context)
├── .gitignore
├── include/bh/
│   └── cuda_check.h     # macro CUDA_CHECK
├── src/
│   ├── ep00_hello.cu    # un .cu por episodio hasta Ep 3
│   ├── ep01_lensing2d.cu
│   └── ...
│   └── core/            # código compartido a partir de Ep 4
├── scripts/
│   └── build.sh         # wrapper de cmake
└── docs/episodes/
    ├── ep00_script.md   # guion del video
    └── ...
```

**Branching**: `main` = estado final. Una branch por episodio (`ep00`, `ep01`, ...) para que viewers puedan `git checkout ep05` y ver el código exacto del momento del video.

---

## Current Status

- [x] Plan acordado y memorizado en `~/.claude/projects/.../memory/`
- [x] CLAUDE.md creado (este archivo)
- [ ] **BLOQUEADO**: SSH al server. Pendiente agregar ingress al `config.yml` del Cloudflare Tunnel cuando estemos en casa.
- [ ] Estructura inicial del repo (CMakeLists, .gitignore, README, header utility)
- [ ] **Ep 0**: Hello GPU

**Próxima acción al desbloquear SSH**: instalar `cloudflared` en Mac, agregar `Host eigencore-server` en `~/.ssh/config` con `ProxyCommand cloudflared access ssh`, verificar conectividad, arrancar Ep 0.

---

## Open Decisions

- **Migración del túnel a dashboard-managed**: el dashboard de Cloudflare ofrece migrar `axol-llm` (irreversible) para gestionar ingress desde web. NO recomendado hasta verificar contenido del `config.yml` local. Esperar.
- **OpenGL vs Vulkan compute**: arrancamos sin display (headless), introducimos OpenGL en Ep 2 vía CUDA-GL interop. Si el interop se complica, plan B = Vulkan compute.
- **Public repo timing**: ¿abrir el repo desde commit 1, o esperar a que Ep 3 esté funcional? Pendiente decidir.
- **Skybox source**: NASA ESO (free, 360°) vs procedural starfield. Decidir en Ep 9.

---

## Out of Scope

- Multi-GPU
- Kerr (rotating black hole) — solo Schwarzschild en esta serie
- ML denoising (DLSS-style) — quizás bonus episode al final si queda tiempo
- Soporte para arquitecturas pre-Ampere

---

## Reference Material

- Original repo (referencia kavan010): `/Users/maxgalindo/max/projects/physics/black_hole_tut/`
- Global CUDA rules: `~/.claude/rules/cuda/coding-style.md`
- Skill: `cuda-kernel-optimization` (memoria, occupancy, profiling)
- Paper visual reference: Interstellar (2014) DNGR renderer paper for Doppler/blackbody approach
