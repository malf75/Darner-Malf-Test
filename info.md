# Guia de Otimizações do Darner (Roadmap Técnico para Devs)

> **Base da análise:** Auditoria completa do repositório (~472 mil linhas de Rust em 429 arquivos `.rs`, distribuídas em 11 crates) combinada com as medições reais já registradas em `docs/findings.md`, `docs/unified-memory-audit.md`, `docs/copy-bridges.md`, `docs/windows-memory.md`, `docs/wave64-folded.md`, `docs/simd.md` e `docs/fork-ray-tracing.md`.

---

## 1. Mapa do Projeto e Onde Estão os Gargalos Reais

| Crate | Arquivos `.rs` | Linhas | `shortcut:` | Papel no perfil de performance |
|---|---:|---:|---:|---|
| `darner-gpu` | 213 | 264.188 | 90 | **Principal gargalo de CPU e VRAM/RAM** (`host.rs` 1,1 MB, `shadow.rs` 664 KB, `descriptor/host.rs` 599 KB, `resource.rs` 492 KB, `draw.rs` 475 KB, `watch.rs` 417 KB) |
| `darner-shader` | 73 | 95.424 | 52 | **Principal gargalo de compile-time/stutter** e eficiência de GPU em cenas GPU-bound (`emit/lower.rs` 663 KB, `emit/bitcode/opt.rs` 353 KB) |
| `darner-hle` | 55 | 54.236 | 35 | Streaming DirectStorage/arquivos, áudio (Opus/XMA/DSP), mapeamento `xmem` e polling de input |
| `darner-formats` | 16 | 23.661 | 4 | Detiling de texturas, decodificação BCPack e áudio XMA |
| `darner` (CLI) | 19 | 13.223 | 0 | Fluxos de `preload`, `warm`, `translate` e bootstrap |
| `darner-loader` | 25 | 12.466 | 2 | Emulação de instruções Zen 2 (VEH em Intel), thunks TLS (53k sites) e `callhook` |
| `darner-game` | 6 | 3.845 | 0 | Descompressão `sgd5` e hooks específicos |
| `darner-core` | 9 | 1.631 | 0 | Logging (`tracing`) e config |
| `darner-pe` | 4 | 1.509 | 0 | Parse PE/COFF no startup |
| `darner-simd` | 7 | 942 | 0 | Kernels SIMD compartilhados (hoje com apenas **2 consumidores** no workspace) |
| `darner-pipeline` | 2 | 608 | 0 | Cache em disco content-addressed (77k+ arquivos soltos em NTFS) |

### Diagnóstico de Hardware Já Medido no Projeto

1. **Em GPUs fortes (RTX 4070 SUPER / 5080 / 5090 D) o emulador é severamente CPU-bound na thread de submissão:**
   - **RTX 5090 D + 9800X3D (4K DLSS Bal + FG 4x):** `46,8–51,1 ms/frame` (20–22 fps base) com espera pela GPU de apenas **0,0–0,2 ms**. A thread de submissão consome **42,8–47,6 ms/frame**: `lists' steps` 23–24,6 ms (sendo **15–16,7 ms em refreshes onde 85–88% dos 7,1k–9,6k flushes não copiam nada**), planejamento de `card_steps` 6,7–7,8 ms, `card copies` 6,5–7,0 ms e `write watch` 4,2–4,7 ms. O maior lock restante (`TextureQueue`) acumula **226–278 ms de espera a cada 5 s (pico de 666 ms)**.
   - **RTX 5080 + 9950X3D (1440p DLSS Perf, sem RT):** `26–29 ms/frame` (34–38 fps), com `preparing` levando **20–22 ms** e a GPU ficando ociosa **8–9 ms/frame** esperando a CPU.
2. **Em GPUs intermediárias ou resoluções nativas altas, barreiras, PCIe e código DXIL passam a limitar a GPU:**
   - **RTX 3080 10 GB (1440p nativo):** `69 ms/frame` (GPU-bound, `waiting for flights` 20,5 ms).
   - **RTX 4070 SUPER 12 GB (água aberta):** `~47 ms/frame` (GPU-bound).
   - **RTX 3050 Laptop 4 GB (Series S):** `~435 ms/frame` por estourar o orçamento de VRAM (sem `Evict`/residency e com reserva de render targets de 3 GiB nunca liberada).
   - **Largura de banda medida (`host/bus.rs`, RTX 5080):** escrita de shader em RAM do sistema (`L0`) roda a **2,0 GB/s** contra **300,1 GB/s** em VRAM (**152× mais lenta**); leitura em `L0` é **32,2 GB/s** contra **931,7 GB/s** em VRAM (**29×**).
3. **Stutter de compilação e consumo de RAM/VRAM:**
   - **Preload/Warmup:** 25.758 shaders traduzidos em 155 s no 9800X3D; `warm --used` leva 567 s (p99 de **10,7 s**, máximo **19,4 s** por pipeline); preload completo (~7.500 pipelines) leva **850–900 s**. Em sessões frias, compilação em runtime causou **270–660 s de frames > 200 ms**.
   - **Commit de RAM:** **30–32 GB** em PCs de 32 GB (OOM sem pagefile) e **40–46 GB** em PCs de 64 GB (9 GB só em command allocators, 7 GB em janelas, 2,1–5,2 GB em staging de texturas retido, 5,7 GB em espelhos de CPU).

---

## 2. Matriz de Priorização (Por Onde Começar)

| Prioridade | Frente | Ação Principal | Impacto Principal | Esforço | Risco |
|---|---|---|---|---|---|
| **P0 (Quick Win)** | Build / Core | Habilitar `-C target-cpu=x86-64-v3` + `tracing/release_max_level_info` | CPU global (+5–15% grátis) e I-cache | Baixo | Muito baixo |
| **P0 (Quick Win)** | `darner-gpu` | Refatorar `TextureQueue` (`BTreeMap` → array denso + split hot/cold) | Elimina maior contenção de lock (226–666 ms/5 s) | Baixo | Baixo |
| **P0 (Quick Win)** | `darner-gpu` | Agrupar `ResourceBarrier` (batch) + validar `DARNER_NARROW_BARRIERS` e `DARNER_UAV_FOLD` | Reduz drenagens globais de GPU (FPS GPU-bound) | Baixo–Médio | Médio |
| **P0 (Quick Win)** | `darner-gpu` | Tirar `CreateCommittedResource`/`Map`/`MakeResident` de dentro de locks globais (`STAGING`, `BUFFERS`/`LOOSE`, `PLACED_TEXTURES`, `HEAPS`) | Elimina travamentos entre threads de gravação | Médio | Baixo |
| **P0 (Quick Win)** | `darner-gpu` | Cachear `DARNER_PANEL_SEE` / `DARNER_DLSS_RANGE`, tirar `SeqCst` fence de `shadow::found()` (99M hits), dirty tracking de VB/IB | Reduz overhead CPU por draw e por frame | Baixo | Muito baixo |
| **P0 (Quick Win)** | `darner-shader` | Pular `Shader::finish()` em tentativas Wave64 descartadas + tirar `io::raise` de `widen()` + cachear `DARNER_LDS_BOUNDS` | Reduz tempo de tradução/preload e stutter | Baixo | Muito baixo |
| **P0 (Quick Win)** | `darner-shader` | Tratar `Tag::ViewMetadata` como `Effect::Pure` em `opt.rs` + `DARNER_LICM_CBUF=2` | Tira loads de stride + `getDimensions` de dentro de loops na GPU | Baixo | Baixo |
| **P0 (Quick Win)** | `darner-hle` / `formats` | Eliminar `memset(0)` de 32 MiB em `dstorage::Scratch::zeroed`, 244× `GetAsyncKeyState`/8 ms em `gameinput.rs`, cachear `XorAxes::new` e fast-path de 8B em `walk_xor` | Reduz CPU de streaming, input e detiling | Baixo | Muito baixo |
| **P1 (Alto Impacto)** | `darner-gpu` | Validar e promover switches já prontos (`DARNER_FAST_LIST_VIEWS`, `DARNER_LIST_VIEWS_FRAME`, `DARNER_DIRECT_DYNAMIC_CBV`, `DARNER_ROOT_ARG_SKIP`, `DARNER_SWEEP_AHEAD`, `DARNER_TEXTURE_TURN_SPREAD`, `DARNER_LIBRARY_LOAD_HOLD`, `DARNER_TABLE_COPY`, `DARNER_ALLOCATOR_TRIM`) | Ganhos de 5–25 ms/frame + corte de freezes de 15–20 s + corte de 9 GB RAM | Médio (A/B em rig) | Médio |
| **P1 (Alto Impacto)** | `darner-gpu` | Pré-computar resumos por command list ao fechar + eliminar 85–88% de refreshes vazios | Corta parte central dos 23 ms de `lists' steps` na thread de submissão | Médio–Alto | Médio |
| **P1 (Alto Impacto)** | `darner-gpu` / `pipeline` | Persistir metadados no cache `VSH1` (evitar zlib em cache hit), streaming hash sem `.concat()`, migrar 77k arquivos NTFS para packfile + corrigir `warm.rs` (`AT_ONCE=40`) | Corta tempo de startup, warmup e I/O em NTFS | Médio | Baixo |
| **P1 (Alto Impacto)** | `darner-gpu` / Memória | Detiling/upload apenas de mips/slices sujos, liberar staging retido (2–5 GB), validar `DARNER_LEVELS_ON_DEMAND=1` e `DARNER_WC_BAR=1` (ReBAR), adicionar D3D12 `Evict`/residency | Economia de 2–6 GB de VRAM/RAM e menos tráfego PCIe | Médio–Alto | Médio |
| **P1 (Alto Impacto)** | `darner-shader` | Eliminar `op.clone()` em `opt.rs:merge()`, `dominates()` O(1), corrigir passes O(B²–B³), adicionar abreviações no LLVM Bitcode writer (DXIL 2–4× menor) | Acelera tradução e compilação de PSO no driver | Médio | Baixo |
| **P1 (Alto Impacto)** | `darner-shader` | Levantar `GS_ALLOC_REQ` em Mesh Shaders, omitir watchdog em loops com trip constante, levantar sequência `v_div_scale/fixup` (~100 insts → 1 `fdiv`), corrigir contenção LDS em `exchange_halves`/`pair_leave` | Reduz pressão de registradores/TGSM e aumenta ocupação na GPU | Médio | Médio |
| **P1 (Alto Impacto)** | `darner-loader` | Patch estático no carregamento de instruções Zen 2 em Intel (`console_insn.rs`) | Elimina ~3.700 exceções VEH/s em CPUs Intel | Médio | Médio |
| **P2 (Estrutural)** | `darner-gpu` | Pipelining de 2 estágios em `Host::submit` (preparar próxima submissão durante o envio) | Único caminho conhecido para aproximar `preparing` de ~10 ms (rumo a 60 fps) | Alto | Alto |
| **P2 (Estrutural)** | `darner-gpu` | Sub-hashes de 4 KiB no readback (6× menos fetch) + `DARNER_READ_WATCH` + validação de `DARNER_INPLACE*` e `DARNER_HW_RT=1` em hardware NVIDIA | Reduz tráfego GPU→CPU e acelera RT em ~24 ms/frame (RTX 4090) | Alto | Médio–Alto |
| **P2 (Estrutural)** | `darner-shader` / `formats` | Native 16-bit (`half`) DXIL para cadeias `v_pk_*_f16`, BCPack rANS SIMD/SoA, `darner-simd` AVX-512, RFFT 1024-pt no DSP e IMDCT `f32` SIMD no XMA | Aumenta throughput de GPU FP16, descompressão de assets e áudio | Médio–Alto | Médio |

---

## 3. Trilha 1 — Build, Toolchain e Switches Já Prontos

### 3.1 Compilação e Runtime Global

1. **Habilitar `-C target-cpu=x86-64-v3` (`.cargo/config.toml`)**
   - **Problema:** `apps/darner/src/run.rs:31-39, 164-174` já **exige AVX2** para iniciar o título (e jogos Xbox Series / Zen 2 exigem AVX2 + FMA + BMI1/2 + F16C + POPCNT + LZCNT = `x86-64-v3`). Porém `.cargo/config.toml` não define `rustflags`, compilando todas as 472k linhas para baseline `x86-64` (SSE2). O LLVM gera loops de software para `popcnt`/`tzcnt`/`lzcnt` (usados em `texture.rs`, `darner-shader`, bitmaps de `hwrt.rs`) e bloqueia auto-vetorização AVX2/FMA/VEX.
   - **Ação:** Adicionar `[target.x86_64-pc-windows-msvc] rustflags = ["-C", "target-cpu=x86-64-v3"]` (ou nos scripts de build release).

2. **Remover `tracing::debug!`/`trace!` em compile-time (`Cargo.toml:31`, `crates/darner-core/src/logging.rs:31-35`)**
   - **Problema:** `logging.rs` limita `CAP = LevelFilter::INFO` em builds sem `diagnostics`, mas `Cargo.toml` não ativa `tracing/release_max_level_info`. Cada `debug!`/`trace!` continua compilando metadados de callsite, cargas atômicas e branches frios no `.text` de release.
   - **Ação:** Ativar `release_max_level_info` condicionalmente quando `diagnostics` não estiver habilitada. Adicionalmente, em `logging.rs:57-126, 177-188`, evitar alocar `Vec::with_capacity(256)` + clonar `SyncSender` por linha, evitar formatar **duas vezes** quando `DARNER_LOG_FILE` está ativo (duas `fmt::layer()` separadas) e usar `BufWriter` com flush quando o canal esvazia (`try_recv`).

3. **Avaliar `panic = "abort"` em `[profile.release]` (`Cargo.toml:73-79`)**
   - **Problema:** O build release mantém `panic = "unwind"`, gerando tabelas `.pdata`/`.xdata` e landing pads nas hot loops de `darner-gpu` e `darner-formats`. Existem apenas 2 usos de `std::panic::catch_unwind` no workspace: `crates/darner-hle/src/mousehook.rs:263` (na hot path de câmera!) e `apps/darner/src/translate.rs:472`.
   - **Ação:** Remover `catch_unwind` de `mousehook.rs` e isolar panics do `translate` apenas em modo diagnóstico/subprocesso, permitindo `panic = "abort"` em release.

4. **Otimizar o fluxo de PGO já existente (`scripts/pgo.ps1`)**
   - **Estado atual:** `scripts/pgo.ps1` já existe, mas combina PGO com `lto = "fat"` e `codegen-units = 1`, levando **45–70 minutos em 1 núcleo** no passo `use`.
   - **Ação:** Combinar PGO com `-C target-cpu=x86-64-v3` nas builds oficiais de release e testar `lto = "thin"` + PGO para reduzir o tempo de linkagem para poucos minutos no ciclo dos devs, mantendo o ganho de layout de código/branches no dispatch de `darner-gpu` e `darner-shader`.
   - **Atenção ao `[profile.fast]` (`Cargo.toml:97-101`):** `scripts/play-nvidia.ps1` usa `-Build fast` por padrão (`lto = false`, `codegen-units = 256`), impedindo inlining cross-crate entre `darner-gpu`, `darner-hle`, `darner-formats` e `darner-simd`. **Nunca usar `fast` para medir performance.**

### 3.2 Switches de Otimização Já Implementados (Mas Desligados por Padrão)

Há uma divergência importante entre os defaults do código Rust (`darner run`) e o launcher (`scripts/play-nvidia.ps1`, que já liga `DARNER_THIN=1`, `DARNER_RELAY_COPY=1`, `DARNER_CARD_STEPS=2`, `DARNER_WC_NO_BACK=1`, `DARNER_HEAP_SYNC_FIRST=1`, `DARNER_POOL_SMALL=auto`, etc.). Os switches abaixo continuam **desligados inclusive nos launchers** (ou no default do código) e oferecem alto retorno após validação A/B:

| Switch | Local | O que faz e ganho documentado/esperado |
|---|---|---|
| `DARNER_NARROW_BARRIERS` / `DARNER_UAV_FOLD` | `darner-gpu/src/list.rs:1184, 1258` | Troca `UAV_BARRIER(NULL)` global por barreiras por recurso e deduplica barreiras UAV consecutivas. |
| `DARNER_FAST_LIST_VIEWS` + `DARNER_LIST_VIEWS_FRAME` + `DARNER_DIRECT_DYNAMIC_CBV` + `DARNER_TABLE_SAME` | `darner-gpu/src/draw.rs:6712`, `descriptor/host.rs:6116, 6597` | Mantém cache TLS de descritores ao longo do frame, pula retenção redundante em `kept` e evita `CopyDescriptorsSimple` em CBVs dinâmicos. |
| `DARNER_ROOT_ARG_SKIP` | `darner-gpu/src/draw.rs:3215`, `root_args.rs:29` | Pula re-envio de root constants e root views idênticos entre draws. |
| `DARNER_TABLE_COPY=2` | `darner-gpu/src/host/card_copy.rs:1-45` | Evita ~12 ms/frame de latência PCIe em ~205 draws de decals (1,2 KB cada). |
| `DARNER_SWEEP_AHEAD=1` | `darner-gpu/src/host.rs:6215, 12216` | Evita `self.settle()` drenando toda a GPU a cada ~1,5 s para varrer objetos aposentados. |
| `DARNER_TEXTURE_TURN_SPREAD=1` | `darner-gpu/src/texture.rs:311-323` | Mistura bits do endereço para acabar com o pico de CPU a cada 64 frames (texturas 4 MiB alinhadas caindo no mesmo turno). |
| `DARNER_LIBRARY_LOAD_HOLD` + `DARNER_LIBRARY_SAVE_AFTER_LOADS` | `darner-gpu/src/pipeline/library.rs:658, 1194` | Elimina travamento de **15–20 s** quando o save da pipeline library colide com `LoadPipeline` concorrente. |
| `DARNER_ALLOCATOR_TRIM=1` (no código) | `darner-gpu` (hoje só nos launchers) | Segura o crescimento de até **9 GB** de command allocators em RAM. |
| `DARNER_LEVELS_ON_DEMAND=1` | `darner-gpu/src/texture.rs` (`docs/unified-memory-audit.md:622`) | Bug de bypass do pool já foi corrigido; potencial de **2,2–3,0 GB** menos VRAM (precisa A/B em jogo). |
| `DARNER_UNIFIED_BACK` / `DARNER_WC_BAR=1` / `DARNER_WINDOWS_BAR_MB` | `docs/unified-memory-classes.md`, `unified-memory-audit.md:471` | Filtra ~650 compare passes/frame em WC (-5% a -8% frame time na 5090) e ativa escrita direta via ReBAR (`GPU_UPLOAD`) sem espelho de CPU. |
| `DARNER_LDS_BATCH=1`, `DARNER_GUARD_LIVENESS=1`, `DARNER_EARLY_DEPTH=1`, `DARNER_UNIFORM_LOADS=1`, `DARNER_LICM_CBUF=2` | `darner-shader/src/emit/` | Colapsa até 400 barreiras de wave em 1, reduz pressão de VGPRs em escritas guardadas, ativa early-Z e iça handles/CBVs de loops. |
| `DARNER_HW_RT=1` | `darner-gpu/src/hwrt.rs`, `docs/fork-ray-tracing.md` | DXR 1.1 `RayQuery` em hardware: na RTX 4090 (Series X 1440p) cai de **70 ms → 46 ms** (-24 ms/frame) frente ao BVH em software. |
| `DARNER_VIEW_READ_WINDOW=1` | `darner-hle/src/modules/xmem.rs:4282-4315` | Combate 4.192 soft page faults/frame que disputam o working-set lock com `GetWriteWatch`. |

---

## 4. Trilha 2 — `darner-gpu`: CPU de Submissão, Locks e Gravação D3D12

Esta é a frente de **maior ganho de FPS base** em placas RTX 40/50 e CPUs modernas, onde a GPU já passa 8–15 ms/frame ociosa esperando a thread de submissão.

### 4.1 Contenção de Locks Críticos

1. **`TextureQueue` — maior contenção de lock restante no projeto** (`crates/darner-gpu/src/descriptor/host.rs:2018, 2250`)
   - **Sintoma medido (`docs/findings.md:325-339`):** Espera de **226–278 ms a cada 5 s (pico de 666 ms)**; lock adquirido 34k–78,6k vezes a cada 5 s; `due_and_census` segura o `Mutex` por 51–70 ms/5 s varrendo `BTreeMap<u32, Waiting>` enquanto as threads de gravação se empilham atrás.
   - **Otimização:** Substituir `BTreeMap<u32, Waiting>` por vetor denso contíguo + índice O(1) (ou slotmap) e separar o campo frio `Checked` (40 bytes) dos campos quentes de varredura (SoA), reduzindo cache misses e tempo dentro do lock em ~5–10×.

2. **Remover alocações/chamadas D3D12 de dentro de locks globais exclusivos**
   - **`texture.rs::STAGING`** (`crates/darner-gpu/src/texture.rs:331, 1741-1765, 3672-3812`): `Mutex<Option<HashMap<usize, Arc<Staging>>>>` (SipHash!) é mantido travado durante `texture_layout`, `GetCopyableFootprints`, `gpudetile::*`, `CreateCommittedResource`, `Map` e `MakeResident`. Em `upload_from()`, checar `list.first_use(...)` **antes** de pegar `HOST_WRITTEN.read()`, e evitar travar `STAGING` duas vezes seguidas (`staged_from` + `staging`). **Melhor solução:** guardar `OnceLock<Arc<Staging>>` diretamente na struct da textura/recurso ou usar `RwLock` + `AddressHash` criando o `Staging` fora do write lock.
   - **`shadow.rs::BUFFERS` e `LOOSE`** (`crates/darner-gpu/src/shadow.rs:12291-12460, 12922-12959`): `lookup_buffer()` e `loose()` seguram `BUFFERS.write()` / `LOOSE.write()` durante `CreateCommittedResource`/`CreatePlacedResource`/`MakeResident`/`Map`. Além disso, `window_trim()` (`:7594`) e `spans()` (`:12093`) pegam `LOOSE.write()` para leitura! **Otimização:** criação de recursos D3D12 fora do lock (reserva por intervalo em voo ou criação especulativa + reconciliação) e rebaixar `window_trim`/`spans` para `read()`.
   - **`resource.rs::PLACED_TEXTURES` e `r.host.made`** (`crates/darner-gpu/src/resource.rs:3005-3240, 7856, 8191-8275`): `PLACED_TEXTURES` é `Mutex<BTreeMap<(u64, [u32; 14]), usize>>` mantido durante `create_at_address`; trocar por `RwLock<HashMap<..., FxHash>>` e liberar antes da criação. Em `hosted_with()`, publicar `HostTexture` via `OnceLock` (ou ponteiro atômico/seqlock) em vez de travar `r.host.made.lock()` a cada transição de textura e verificação `readable()`.
   - **`hwrt.rs::HEAPS` e `BLOCKS`** (`crates/darner-gpu/src/hwrt.rs:2530-2685, 2807-2892`): `take_units()` segura `HEAPS` durante `device.CreateHeap` e `arena_write()` segura `BLOCKS` durante `CreateCommittedResource` de 32 MiB + `Map`; `first_free_run()` faz varredura linear a partir da word 0. **Otimização:** alocar fora do lock e manter cursor *next-fit* no bitmap.
   - **`memory.rs::MEMORY`** (`crates/darner-gpu/src/memory.rs:296, 583-603, 755-816, 928-1006`): `Mutex` único segurado durante write-watch, cópias de 64 KiB (`copy_mapped`) e `VirtualAlloc`. Separar o diretório imutável de arenas (`RwLock`/snapshot) do estado mutável de páginas sujas e executar `VirtualAlloc`/`copy_mapped` fora do lock.

3. **Eliminar `SeqCst` fence em 99 milhões de hits de `shadow::found()` e cachear `LOOSE` no TLS** (`crates/darner-gpu/src/shadow.rs:11776-11782, 11928-11939, 12291-12325`)
   - **Problema:** `found()` dispara `fence(Ordering::SeqCst)` (`mfence`) + segunda carga `SeqCst` em **todo** hit do cache TLS (~99M/execução), mesmo após `Weak::upgrade()` já fazer RMW `AcqRel`. Toda inserção/remoção (`11776, 11782`) zera o `BufferIndex` inteiro (`OnceLock::new()`, forçando rebuild O(N)) e invalida o cache TLS de **todas** as threads. E janelas `LOOSE` (~1/3 das consultas) nunca entram no cache TLS `FOUND`.
   - **Otimização:** Usar `Acquire`/`Release` pareado com `BUFFERS_CHANGED`; cachear `LOOSE` em `FOUND` com época própria `LOOSE_CHANGED`; manter uma pequena cauda linear de inserções recentes checada junto ao `BufferIndex` antes de disparar rebuild completo.

4. **Resolver *false sharing* em `HostHeap::kept` (1 milhão de mutexes)** (`crates/darner-gpu/src/descriptor/host.rs:267, 5073-5129, 5931-6668`)
   - **Problema:** `kept: Box<[Mutex<Option<ID3D12Resource>>]>` empacota 4 mutexes por cache line de 64 B. Threads de gravação disputam as mesmas cache lines ao gravar slots dinâmicos adjacentes, geram churn de refcount COM e forçam `slots_showing`/`slots_stamped` a varrer e travar até 1M de mutexes. Pior: manter referências em `kept` para slots dinâmicos impede que buffers colocados caiam a refcount 0, bloqueando `DARNER_PLACED_REUSE` (34.454 buffers criados em 10 min, 126 s criando + 37 s de residency em `host/place.rs:66-76`!).
   - **Otimização:** Não reter em `kept` slots dinâmicos (`index >= self.count`) já pinados por `HostList::keep()` até o fim da submissão (generalizando `DARNER_FAST_LIST_VIEWS`) e espelhar ponteiros brutos em `Box<[AtomicUsize]>` para filtragem lock-free em `slots_showing`/`slots_stamped`.

5. **Outros locks de alta frequência em `darner-gpu`**
   - **`SHADER_HEAPS.read()`** (`descriptor.rs:668-882`): mantido durante toda a rodada paralela `sync_heaps()`; clonar o pequeno `Vec<Arc<HostHeap>>` e soltar o `read()` imediatamente para não bloquear writers no `SRWLOCK`.
   - **`SharedTables`** (`draw.rs:779, 800-843, 8141-8313`): `tables_done`/`Drop` liberam uma entrada por vez (pegando `SHARED_TABLES`, `SHADER_HEAPS` e `next` a cada item) e usam SipHash. Criar `let_go_batch` agrupando por heap para chamar `release_dynamic_batch` uma única vez, e migrar para `AddressHash`/`FxHasher`.
   - **`LINE` em `relay_land()`** (`host.rs:11201-11252`): mantido durante `Vec` allocs, `hot_within` e dois `join_ranges` sorts; fazer snapshot mínimo e ordenar fora do lock.
   - **`watch.rs`** (`watch.rs:1759, 1802, 1868-1878`): tirar `RES_CACHE.lock()` de dentro do loop em `reset_now()` e fundir as duas travas `JOURNAL.write()` em `ask_once_body()`.

### 4.2 Gravação de Command Lists, Barreiras e Redundância de Estado

1. **Batching de `ResourceBarrier` + Fim da barreira global `UAV(NULL)`** (`list.rs:1184, 1258-1272, 1394-1426`, `draw.rs:2928-2967, 8439, 8479`, `host.rs:14034-14058`)
   - Hoje cada transição de textura chama `ResourceBarrier(&[barrier])` isolada (+ `flush_activations()`), e qualquer barreira em buffer emite `UAV_BARRIER(pResource = NULL)`, drenando toda a GPU. Além disso, `list.rs:1258-1265` trava `list.state` 3–4× na mesma chamada `barrier()`.
   - **Ação:** Acumular barreiras do draw/dispatch/settle num buffer de pilha (`Few<D3D12_RESOURCE_BARRIER, 16>`) e submeter em um único `ResourceBarrier`; travar `list.state` uma única vez; validar e ligar `DARNER_NARROW_BARRIERS` + `DARNER_UAV_FOLD` por padrão.
   - **Complemento (`draw.rs:7927`, `list.rs:1067`, `host.rs:14070`):** Rastrear estado por subresource (evita falsos conflitos em cadeias de mips/atlas) e não marcar DSVs *read-only* (`D3D12_DSV_FLAG_READ_ONLY_DEPTH` / `DepthWriteMask == ZERO`) como escritos (evita cópias desnecessárias de depth twin).

2. **Dirty tracking de Vertex/Index Buffers e `RootArgs` sem alocação** (`draw.rs:2381-2405, 2886-2925, 3215`, `root_args.rs:29-109`)
   - A cada draw, `prepare_for` zera `[D3D12_VERTEX_BUFFER_VIEW; 32]` (512 B), varre todos os 32 slots, faz `shadow::find_any` + `refresh` e re-chama `IASetVertexBuffers`/`IASetIndexBuffer` sem dirty mask.
   - `RootArgs` usa `Vec<(u32, Vec<u32>)>` com busca linear e alocações de heap descartadas a cada `SetGraphicsRootSignature`.
   - **Ação:** Adicionar `vb_dirty_mask: u32`, `vb_max_slot`, `ib_dirty` com views cacheadas por época da lista; reescrever `RootArgs` com array fixo `[Option<(u16, u16)>; 64]` sobre um único `Vec<u32>` reaproveitado (`clear()` sem desalocar) e ativar `DARNER_ROOT_ARG_SKIP`.

3. **Unificar lookups TLS de `ListViews` (maior custo nas 8 threads de lista em áreas externas)** (`draw.rs:4564-4600, 6712-6799`, `descriptor/host.rs:6116-6345, 6597-6669`)
   - Em exteriores, **2/3 dos 450–1.200 ms** distribuídos nas 8 threads de lista vão para tabelas de descritores (hashing + alocação de `Vec` por draw, 3 borrows/lookups separados em `LIST_VIEWS` por slot + clone de `View` de 136 B + segundo `views.made.get(&words)` duplicado em `descriptor/host.rs:6306`).
   - **Ação:** Colapsar os 3 borrows TLS em uma única operação que retorna o entry, remover o lookup duplicado na linha `6306`, reutilizar scratch `Vec` no hashing de tabelas em `draw.rs:4564` e promover `DARNER_FAST_LIST_VIEWS`, `DARNER_LIST_VIEWS_FRAME`, `DARNER_DIRECT_DYNAMIC_CBV` e `DARNER_TABLE_SAME`.

### 4.3 Arquitetura da Thread de Submissão (`Host::submit` e `darner-relay`)

1. **Pré-computar resumos por command list ao fechar nas threads de lista (`docs/unified-memory-audit.md:577-583`)**
   - Hoje `Host::submit` varre todos os steps **5–6 vezes** por submissão (20.000 refreshes / 4.500 cópias, 5,8–18,5 ms de planejamento), **85–88% dos 7,1k–9,6k flushes de refresh não copiam nada**, e 29 submissões pequenas gastam 253 µs cada em bookkeeping sequencial de refresh (10,9 ms/frame no benchmark `frame_of_refreshes` no 9950X3D).
   - **Ação:** Quando cada command list fecha (em paralelo nas 8 threads de lista), consolidar e deduplicar seus `spans`, faixas escritas, origens de fill e flag `has_copy` em um resumo imutável; pular completamente refreshes cujas páginas não foram tocadas no `GetWriteWatch` da submissão.

2. **Fechar lacunas que ainda causam `settle` / bloqueios na thread de submissão**
   - **Lacunas do `DARNER_CARD_STEPS` (`docs/unified-memory-audit.md:428-447`):** Estender para root CBs não alinhados a 256 B (via `fill_scratch`), leituras de textura, gaps > 4 MiB, > 12.288 steps, staging de texturas e cópias placed; deixar table CBs alinhados a 256 B lerem cópias diretamente em vez de copiar (`draw.rs:4735-4746`).
   - **Sinais e esperas pontuais:** `settle_now(WHY_VALUE)` hoje espera **todos** os voos em vez de apenas os voos que declararam aquela faixa; `relay_land` aterrissa o lote inteiro antes de atualizar faixas escritas (deveria liberar em sub-lotes quando há waiter bloqueado); `darner-relay` compartilha o pool de threads com refreshes/fills, gerando stalls de 2–4 ms em fork-join (criar pool dedicado de merge); `relay_card_back` (`host.rs:10738-11114`) aloca 3 `HashMap`/`HashSet` SipHash por landing e faz busca linear O(N·M) com `Arc::ptr_eq` (reusar scratch maps `AddressHash` e indexar por `Arc::as_ptr`).
   - **Remover polling de 1 ms na fila de submissão** (`queue/behind.rs:278, 314`) em favor de wakeup por evento/condvar.

3. **Pipelining de 2 estágios em `Host::submit` (Estrutural — alvo de 60 fps)**
   - **Contexto:** Mesmo eliminando locks, `preparing` ainda leva ~21 ms na RTX 5080 + 9950X3D. Dividir `Host::submit` após `send::take` — desbloqueando o preparo da próxima submissão enquanto a atual é enviada — é o único caminho estrutural mapeado para aproximar `preparing` de ~10 ms (exige desacoplar `PREPARED`, `CARD_WORK` e o lock único que hoje fica segurado durante o sleep de `relay_wait`).
   - **Ritmo de Present (`docs/unified-memory-audit.md:611-618`):** Hoje `Present(0, ALLOW_TEARING)` dispara assim que o pipeline termina, expondo todo jitter de `preparing`; limitar voos por *frames* (não por listas) e apresentar em ritmo regular suaviza o frame pacing.

4. **Afinidade de núcleos em CPUs homogêneas e multi-CCD (`cores.rs:36-40`)**
   - Hoje `DARNER_FAST_CORES` não faz alocação de afinidade quando todos os núcleos têm a mesma classe de eficiência (ex.: Ryzen 9950X3D/7950X com 2 CCDs), deixando threads críticas migrarem entre CCDs/L3 diferentes ou competirem no mesmo núcleo físico SMT.

### 4.4 Present, Overlays, DLSS/FSR 3 e Hardware Ray Tracing

1. **Overlays e Present (`host/overlay.rs:88, 144-210`, `panel.rs:1407`, `menu.rs:3852`)**
   - `overlay::solid()` chama `std::env::var("DARNER_PANEL_SEE")` (syscall Win32 + alocação + parse float) **todo frame** em `Panel::draw` e `Menu::draw`. Cachear em `AtomicU32` atualizado só quando o menu altera a opção.
   - O present faz ping-pong de até **5 barreiras** no back-buffer (`RT → COPY_DEST → RT → COPY_DEST → PRESENT`). Manter o back-buffer em `RENDER_TARGET` durante compose + todos os overlays translúcidos, transicionando direto para `PRESENT` (ou uma vez para `COPY_DEST` só se houver overlay sólido).

2. **Streamline / DLSS / FSR 3 (`streamline.rs:2689-2960`, `draw.rs:7033-7047`, `streamline/fsr.rs:992`)**
   - Cachear `DARNER_DLSS_RANGE` em `OnceLock` (`:2727`), trocar os 4 pequenos `Vec`s por frame (`:2746, 2823-2834`) por arrays de pilha (`[_; 8]`), e estreitar o lock `CALLS` (`:2689`).
   - Com Frame Gen ligado, `draw.rs:7033` chama `streamline::before_target_draw` → `host_resource(target)` (mutex + clone COM) em **todo draw gráfico de 1 target sem depth**, antes mesmo de checar `triangle` ou igualdade de handle do título. Checar `triangle` e o handle console antes de tocar `host_resource`.
   - Em `streamline/fsr.rs:992`, `allow_async_workloads` está fixo em `false`, serializando optical flow + interpolação FSR 3 na fila Direct; habilitar em fila Compute dedicada (`D3D12_COMMAND_LIST_TYPE_COMPUTE`).
   - Liberar o contexto FidelityFX do título quando DLSS estiver ativo (hoje ambos ficam alocados em VRAM simultaneamente, `docs/dlss.md:392-406`).

3. **Hardware Ray Tracing (`crates/darner-gpu/src/hwrt.rs:2195-2214, 5592-5630`)**
   - A cada unmap de memória do título, `title_memory_freed_many()` adquire 5 write-locks exclusivos (`as_map`, `hidden`, `queue`, `lru`, `decoded_ibs`, `validated_ibs` — com SipHash!) e executa varreduras lineares `.retain()` sobre ~11k–13k entradas. Trocar `as_map` e `validated_ibs` para `BTreeMap` por endereço virtual e usar `.range(lo..hi)` reduz de `O(N)` para `O(K log N)`.
   - Priorizar estabilização de `DARNER_HW_RT=1` (DXR 1.1 `RayQuery`) e tradução dos 5 shaders faltantes de shadow-mask RT (`docs/fork-ray-tracing.md:192-195`): na RTX 4090, corta **24 ms/frame** sobre o BVH em software (que também impõe +10 ms de CPU em landing/cópias na RTX 5080).

---

## 5. Trilha 3 — Memória Unificada (UMA), PCIe, Detiling, VRAM e RAM

### 5.1 Reduzir Tráfego PCIe e Readbacks

1. **Sub-hashes de 4 KiB no readback + `DARNER_READ_WATCH` (`docs/unified-memory-audit.md:193-201, 409-416, 504-512`)**
   - Hoje o compare em chunks de 64 KiB lê **98 MB/frame** da GPU para mesclar apenas **16 MB** de dwords realmente alterados (**6× over-fetch**), e o título lê apenas **2,5–5,5%** das páginas escritas por shader enquanto o próprio emulador lê 30–44% (majoritariamente `copy_mapped`).
   - **Ação:** Implementar `DARNER_READ_WATCH` (mencionado em `texback.rs:7`, mas inexistente) para separar demanda real da CPU vs camada; testar granularidade de 4 KiB nos hashes de readback; filtrar `texback.rs:29` por demanda observada de leitura em vez de tipo da textura; limitar root CBVs/UAVs sem tamanho (`draw.rs:1865, 3414`) usando análise estática de offsets ou páginas sujas de write-watch.

2. **Detiling e upload parcial por subresource + GPU Detile com XOR (`texture.rs:13, 3136-3209`, `gpudetile.rs:38-156`)**
   - Qualquer única página suja hoje provoca detiling e re-upload da **textura inteira** ("3.000 uploads/s, todos detilados inteiros"). Mapear `[lo, hi)` sujo contra intervalos de bytes de cada mip/slice e subir apenas os subresources alterados.
   - Em `gpudetile.rs`, mudar `[numthreads(64,1,1)]` para `[numthreads(8,8,1)]`, carregar as tabelas pequenas de micro-tile em `groupshared`/CBV (hoje faz até 12 loads `ByteAddressBuffer` sem cache por thread), reutilizar staging do pool (hoje aumenta RAM!) e adicionar suporte aos modos XOR (apenas 16×3 máscaras `u16` avaliáveis com `countbits(v & m) & 1`).
   - **Atenção ao `blake3` em texturas (`docs/unified-memory-audit.md:995-1007`):** No 9950X3D, `blake3` de uma textura de 5,6 MB leva **0,51 ms** — **mais caro que o próprio detiling em CPU (0,42 ms)**! Quando `GetWriteWatch` já comprova que a faixa não mudou (ou com hash não-criptográfico SIMD/XXH3 quando colisão não é problema de segurança), economiza-se mais CPU do que portar o detile.

3. **Generalizar `DARNER_TABLE_COPY` e validar ReBAR / In-Place em hardware real**
   - Generalizar `host/card_copy.rs` (hoje restrito a 2 hashes hardcoded de decals) para qualquer pequeno buffer-tabela lido sobre o barramento (`<= 4 KiB`).
   - Validar em hardware NVIDIA real (nunca testado fora do WARP): `DARNER_WC_BAR=1` / `DARNER_WINDOWS_BAR_MB` (ReBAR single-sided `GPU_UPLOAD`, eliminando espelhos de CPU + cópias + hashes para ~5,4 GB de regiões WC e 3,3 GB de janelas) e `DARNER_INPLACE_VIEW`/`DARNER_INPLACE` (`OpenExistingHeapFromAddress1`).

4. **Alocação por striping sem heap em `shadow.rs:8349-8371`**
   - `merge_read_pages` e `merge_write_pages` alocam um `Vec<RwLockGuard>` no heap a cada chamada; trocar por array/smallvec na pilha.

### 5.2 Controle de VRAM (GPUs 4–12 GB) e Corte no Commit de RAM (30–46 GB)

1. **Gestão ativa de VRAM e Residency D3D12 (`docs/unified-memory-audit.md:694-711`, `docs/windows-memory.md:61-63, 112-139`)**
   - O projeto tem **zero chamadas** a `ID3D12Device::Evict`, `SetResidencyPriority` e `IDXGIAdapter3::SetVideoMemoryReservation`.
   - Buffers recusados da VRAM ficam presos em RAM do sistema **pelo resto da sessão** mesmo depois de VRAM ser liberada (`shadow.rs:291` — implementar fila de promoção para buffers quentes).
   - Tiles de texturas reservadas nunca são recuperados enquanto a cópia existe (`tiles.rs:41` — adicionar LRU quando o título desmapeia tiles).
   - Em GPUs de 4–8 GB, a reserva fixa de **3.072 MiB** para render targets nunca é solta; escalar dinamicamente com base no `DXGI_QUERY_VIDEO_MEMORY_INFO::Budget` e checar orçamento antes de criar render targets.
   - Evitar cópia do colour twin inteiro a cada draw em depth+UAV targets e cópia de todos os mips em cross-format UAV views.

2. **Cortar o commit de RAM de 30–46 GB para caber confortavelmente em 32 GB**
   - **Staging de texturas retido (2,1–5,2 GB):** hoje buffers de staging ficam retidos só para checar mudanças apesar de já existirem digests separados; devolvê-los ao pool de 64 MiB após upload limpo.
   - **Command allocators (até 9 GB):** promover `DARNER_ALLOCATOR_TRIM=1` no default do código e reduzir pools ociosos (512 listas / 256 preludes) em sistemas ≤ 32 GB.
   - **Janelas e buffers de upload:** habilitar `DARNER_WINDOW_TAILS` / `DARNER_WINDOW_KB` (hoje janelas fixas de 4 MiB alocam 3.236 MB para copiar 1.988 MB); definir teto padrão em `DARNER_SEND_MOST_MB` (ex.: 64–128 MiB) em vez de 1 buffer monolítico de 1–2 GiB por submissão (`host/send.rs:539`); permitir liberação de `Buffers made ahead` (256 MB RAM + 256 MB VRAM) e arenas de 4 MiB (nunca liberadas).
   - **Retenção permanente de shaders e PSOs (`pipeline.rs:87-141`, `pipeline/library.rs:1599-1607`):** `SHADERS` mantém `container: Vec<u8>` e `dxil: Vec<u8>` em RAM para sempre, e `LIVE` clona e pina **todo** `ID3D12PipelineState` (pois `keep_bytes()` default = 3072 MiB). Descartar `container`/`dxil` após compilar o PSO (exceto se necessário para mesh linking ou dump) e não pinar PSOs em `LIVE` quando não houver compactação iminente.
   - **Reportar memória própria do título (`xmem.rs:4672`):** `XMemGetWorkingSetStatistics` reporta o commit do processo inteiro (~27 GB contra limite de 13,5 GB do console), o que provavelmente sufoca o streamer interno do jogo; avaliar `DARNER_TITLE_MEMORY=own` como padrão.

---

## 6. Trilha 4 — `darner-shader`: Velocidade de Tradução e Eficiência do DXIL

### 6.1 Aceleração do Compile-Time (Stutter, Warmup e Preload)

1. **Acabar com trabalho jogado fora na cascata de retry Wave64-on-Wave32 (`emit/mod.rs:859-1395, 1860-1981`, `emit/lower.rs:2845-2876`)**
   - `Lower::run()` (`lower.rs:2871`) **sempre** executa `self.s.finish()` (4 rodadas de `bitcode::Module::optimise`, `Module::write`, PSV0, `container::build` e MD5) **mesmo quando `s.wave_size == Some(64)` em host Wave32**, cujo resultado `emit_strict`/`widen` joga no lixo imediatamente! **Fix:** retornar antes de `finish()` se a saída Wave64 será rejeitada.
   - `widen()` (`emit/mod.rs:1901-1980`) re-executa `io::raise(p, native)` em **todas** as até 29 iterações do loop, embora `io::raise` seja 100% invariante ao loop. **Fix:** içar `io::raise` para fora de `widen()`.
   - `emit_strict` (`emit/mod.rs:1064-1313`) calcula `without_skips(p, false)` antes de saber se `without_early_outs` falhou, e recalcula `without_skips(p, true)` + `structure` + `io` + `resource` **até 3 vezes** para o mesmo shader. **Fix:** cálculo lazy e cache local por chamada.
   - Passar o hash `blake3` do container já calculado pelo chamador para `translate()` em vez de re-hashear em `program_loop_limit_in` (`emit/mod.rs:585`) e evitar scans repetidos com `windows()`.

2. **Eliminar `std::env::var` sem cache na hot path de tradução**
   - **Pior caso:** `lds_bounds()` (`emit/lower/analysis.rs:235-238`, chamado em `lower.rs:6544`) invoca `std::env::var("DARNER_LDS_BOUNDS")` (syscall Win32 + alocação `String`) em **cada instrução LDS (`ds_read`/`ds_write`/`ds_atomic`)** traduzida!
   - Outros ~20 pontos em `emit/mod.rs`, `lower.rs`, `lds.rs:211` e `ir.rs:1101` repetem `env::var` por shader/retry. **Fix:** `OnceLock` em todos (mantendo override `#[cfg(test)]`).

3. **Eliminar alocações e algoritmos O(N²)/O(B³) no otimizador e análises**
   - **`emit/bitcode/opt.rs`:**
     - `merge()` (`:1938`) chama `self.insts[i].op.clone()` — clonando `Vec<V>` no heap em **cada instrução** × 4 rodadas — e `key()` (`:1693, 1935`) clona `Vec<V>` duas vezes. Emprestar `&Op` / usar chaves por slice/hash.
     - `dominator_tree()` e `reached()` são recalculados **12 vezes por shader** (3× por rodada × 4 rodadas). Compartilhar entre passes quando o CFG não muda.
     - `dominates()` (`:146-160`) sobe a árvore `idom` linearmente dentro de loops quentes (`operands_invariant`, `licm`, `simplify_guarded_uses`); computar timestamps DFS Euler `(tin, tout)` na construção para `dominates()` em **O(1)**.
     - `simplify_cfg` (`:3528-3573`) faz loop O(B²–B³) varrendo todos os blocos para cada trampolim (usar union-find de redirecionamento em 1 passada linear).
     - `bounded(v, 12)` e `assumed_finite()` (`:706-822`) fazem recursão em DAG **sem memoização** (exponencial `2^12` em diamantes). Memoizar por `Value`.
     - Compactar `self.insts` e `self.consts` mortas antes de serializar (`opt.rs:3659`, `bitcode.rs:943`) — hoje constantes mortas ainda vão para o `CONSTANTS_BLOCK` final!
   - **`emit/lower/analysis.rs` e frontend (`gfx10`, `ir`, `structure`, `io`, `resource`):**
     - `control_regions()` (`analysis.rs:111-171`) usa bitset iterativo O(B³/64) + DFS por branch, e é recomputado do zero em vários chamadores — inclusive **por instrução `v_permlane16_b32`** (`lower.rs:10539`)! Trocar por Cooper-Harvey-Kennedy no CFG reverso (O(B+E)) e cachear no `Lower`.
     - `once_per_thread()` (`analysis.rs:37-79`, O(B²)) → Tarjan SCC + post-dom reverso (O(B+E)); `uav_order()` (`:1664-1765`) reinicia o fixpoint inteiro após cada única barreira inserida → agrupar por passada RPO; `wave_local()` (`:889-998`) clona o `HashMap` inteiro por iteração em vez de flag `changed` e recalcula `wave::sections` que `Lower::run` calcula de novo.
     - `Shader::op()` (`shader.rs:453-472`) aloca `format!("dx.op.{name}")` + 2 `Vec`s realocando em **toda instrução intrínseca** emitida. Internar por enum/chave emprestada e pré-alocar `Vec::with_capacity(1 + args.len())`.
     - `Instruction::words: Vec<u32>` (`gfx10/mod.rs:58`) → inline `[u32; 5]` + `u8`; `gfx10::decode` `BTreeMap` → `Vec` indexado por `offset/4`; `Exit::successors` (`ir.rs:91`) → `[usize; 2]` na pilha; eliminar double-decode entre `unspill()` e `build()` em `ir.rs`; `Bools::vars()` (`structure.rs:145`) trocar `Vec::contains` O(N²) por bitset; pular `io::raise` maps em estágios sem `v_interp_*`; trocar SipHash por `FxHashMap` ou `Vec` denso por `Value.0`.

4. **Adicionar abreviações LLVM Bitcode em `bitcode.rs:write()` (`emit/bitcode.rs:828-1190`)**
   - Hoje o writer emite **zero `DEFINE_ABBREV`** (todos os registros são `UNABBREV_RECORD`), deixando os binários DXIL **2×–4× maiores**. Isso desacelera `Module::write`, MD5, I/O do cache em disco e o parse de DXIL feito pelo driver NVIDIA/AMD na compilação de PSOs.

5. **Corrigir invalidação excessiva de `DARNER_SHADER_SOURCE_HASH` (`crates/darner-shader/build.rs:46-65`)**
   - Enquanto `darner-gpu/build.rs` já foi melhorado para remover comentários, linhas em branco e módulos de teste do `DARNER_TRANSLATOR`, `darner-shader/build.rs` ainda faz hash bruto de **todos** os `.rs` em `darner-shader/src` (incluindo comentários e `*_tests.rs`) e injeta isso em `emit::translation_fingerprint` (`emit/mod.rs:629`). Reaplicar a mesma filtragem (ou unificar) evita invalidar caches e fingerprints em edições de testes/docs.

### 6.2 Eficiência do Código DXIL na GPU (Cenas GPU-bound, Compute, Mesh e RT)

> **Calibração importante:** Como registrado em `docs/findings.md:73-78`, micro-otimizações isoladas de ALU têm efeito pequeno (~0–0,8 ms) quando o jogo está CPU-bound, mas **ocupação (registradores/TGSM), acessos de memória dentro de loops, barreiras de wave, mesh payload e 16-bit/divisões** têm impacto direto em cenas GPU-bound (1440p/4K nativo, água aberta, RT e GPUs de 10–12 GB).

1. **Içar `Tag::ViewMetadata` (`SLOT_STRIDES` + `getDimensions` + handles) para fora de loops (`emit/bitcode/opt.rs:455, 1666, 2448-2471`, `lower/viewstart.rs:17-137`)**
   - `view_start_remainder` (ligado por padrão) emite `rawBufferLoad` da tabela de strides + `createHandleFromHeap` + `getDimensions` + 10 ALUs de bounds check (`view_byte`) em todo raw buffer load/store/atomic e em cada chunk de `bvh_node_words`.
   - Como `opt.rs:1666` classifica `rawBufferLoad` como `Effect::Reads` mesmo quando marcado `Tag::ViewMetadata` (apesar de ser tabela CPU read-only), o load nunca faz GVN entre blocos, é invalidado por qualquer store UAV e **nunca é içado pelo LICM**.
   - **Ação:** Classificar `Tag::ViewMetadata` como `Effect::Pure` e especulável no `can_hoist`, elevar `DARNER_LICM_CBUF` para `2`, e elidir `view_bounds`+`view_byte` quando o view é comprovadamente alinhado a 16 B (`bias == 0`).

2. **Mesh Shaders alocando sempre o pior caso (`emit/lower.rs:5804-5875`)**
   - `mesh_prologue` (`shortcut:`) sempre chama `setMeshOutputCounts(max_vertices, max_primitives)` (até 32 KiB por meshlet → derruba ocupação de workgroups na GPU) e roda um loop inicial zerando todos os slots de primitiva via `emitIndices(0, 0, 0)`.
   - **Ação:** Levantar `s_sendmsg(GS_ALLOC_REQ)` (onde `m0` contém `(prim_count << 12) | vert_count`) e emitir os counts reais, eliminando o loop de zero-cull e liberando memória de payload de mesh.

3. **Omitir contadores watchdog em loops com trip count constante (`emit/lower.rs:2683-2697, 14668-14960`)**
   - `run()` cria um phi contador de watchdog para todo header de loop **antes** de `find_trips()` rodar. Mesmo quando `trips::constant_trip` prova `n <= loop_cap(h)`, o contador continua ativo — queimando 1 VGPR por nível de aninhamento, 3–4 ALUs/iteração e bloqueando loop unrolling do driver.
   - **Ação:** Rodar `find_trips()` antes e omitir o watchdog em loops comprovadamente limitados.

4. **Sincronização Wave64-on-Wave32 e contenção em LDS (`emit/lower.rs:5310-5383, 10748-10776`, `lower/pair.rs:128-302`, `lower/analysis.rs:497-576`)**
   - `exchange_halves` (`:5351`): todas as 32 lanes gravam no **mesmo** dword de LDS (conflito de escrita 32-way!) e emite sempre 2 barreiras mesmo para storage single-use fora de loop. Guardar por `lane_in_half == 0` e reutilizar slots de LDS em vez de alocar globals estáticos separados até 32 KiB (que derrubam ocupação).
   - `pair_leave` (`pair.rs:147-155`): todas as 32 lanes executam `atomicrmw add` no mesmo dword de LDS; trocar por `WaveActiveCountBits(true)` + 1 atomic em `WaveIsFirstLane`. Em `meet_pair` (`:231-257`), empacotar os 3 loads + 3 `waveReadLaneFirst` do spin-wait. Em `pair_zero` (`:128-142`), guardar `flat < dwords`.
   - `v_readfirstlane_b32` com guard (`lower.rs:10760`): faz 2 chamadas `exchange_halves` (**4 barreiras de grupo**); empacotar `(has, mine)` em 1 troca (2 barreiras).
   - `lane_uniform` (`analysis.rs:497`): única passada RPO nunca propaga uniformidade através de phis de loop; usar fixpoint iterativo otimista para evitar barreiras em `v_readfirstlane` de invariantes de loop.

5. **Substituir expansões explosivas de instruções e melhorar `opt.rs` / `PSV0`**
   - **Divisão IEEE RDNA2 (`lower.rs:10010-10155`):** `v_div_scale_f32` + `v_rcp_f32` + `v_div_fmas_f32` + `v_div_fixup_f32` são abaixadas literalmente para **~100+ instruções DXIL mais um `fdiv` IEEE completo**! Fazer pattern-match da sequência para 1 único `fdiv(num, den)`.
   - **Float / fast-math em NVIDIA (`minmax.rs:28-132`, `lower.rs:4677, 10181, 10217`, `bitcode.rs:1133`):**
     - `v_med3_f32(x, 0.0, 1.0)` cai em 14–20 instruções porque `med3_clamp` rejeita `0.0` → emitir 1 instrução `dx.op.unary.f32(Saturate, 7)`.
     - `v_rcp_f32` emite `fdiv` estrito (~10–15 insts Newton-Raphson na NVIDIA) por falta do flag LLVM `arcp` em `FUNC_CODE_INST_BINOP` (`bitcode.rs:1133`) → adicionar suporte seletivo a fast-math (`arcp` → 1 ciclo `MUFU.RCP`, preservando estrito em BVH).
     - `v_mad_f32`/`v_mac_f32` emitem `Mul`+`Add` separados em vez de `dx.op.tertiary.f32(FMad, 46)`.
     - `v_min_f32`/`v_max_f32(x, 0.0)` emitem 9 instruções (18 para `min3`/`max3`) só para preservar ordem de `-0.0` vs `+0.0`; relaxar quando consumidores não inspecionam bit de sinal.
   - **16-bit / `v_pk_*_f16` (`lower.rs:11096-11610`):** cada `v_pk_fma_f16` gera ~23 instruções (unpack + `legacyF16ToF32` + f32 + `legacyF32ToF16` + repack) e perde 2× throughput FP16 (`HFMA2`). Curto prazo: cancelamento de `legacyF16ToF32(legacyF32ToF16(x))` e máscaras de bitfield em `opt.rs:simplify()` + cache unpacked no `Lower`. Médio prazo: emitir `half` nativo (`ENABLE_16BIT_TYPES`) em cadeias f16.
   - **Instruções específicas:** `v_bfe_u32/i32` → DXIL `UBfe`/`IBfe` (hoje 9–16 insts); `v_min/max_i32/u32` → DXIL `IMin`/`IMax`/`UMin`/`UMax`; `v_ldexp_f32` (`:10315`) remover `SDiv` por 3; `ds_write_b64/b96/b128` (`:6725`) usar 1 bounds check para os 2–4 stores em vez de 4 branches aninhados; `buffer_load_dwordx2..x4` CBV (`:13860`) coalescer para 1 `raw_dwords(h, byte, count)`; `ds_permute_b32` (`:6372`, hoje ~320–640 insts!) usar scatter/gather em LDS quando possível ou permutação direta; `v_movrel*` (`:9856`, cadeia de até 256 selects) limitar via range de `m0` ou alloca privada; constant-folding de `dx.op.binary.i32(UMin, const, limit)` em `heap_handle_at`.
   - **Dependências exatas em `dx.viewIdState` / `PSV0` (`shader.rs:1088-1123`):** Hoje marca toda saída dependente de toda entrada (all-ones), impedindo o driver de eliminar interpolantes mortos entre VS/MS → PS. Passada simples de bitset reverso após `optimise()`.
   - **Ampliar `LOADS` e `LICM` em `opt.rs` (`:1804-1817, 2297, 2405-2475, 2618-2668`):** Distinguir handles SRV (read-only) de UAV em `read_mem` para que stores UAV não invalidem loads SRV/textura; permitir LICM de loads SRV/LDS em loops sem escritas naquele domínio; permitir threading em `simplify_cfg` para alvos com phis triviais.

---

## 7. Trilha 5 — Cache de Shaders, `warm`/`preload` e Pipeline de Disco

1. **Eliminar parse + descompressão zlib em cache hit e `.concat()` em toda consulta (`darner-gpu/src/pipeline.rs:256-286`, `shader_cache.rs:230-240, 465-503`, `darner-pipeline/src/cache.rs:18-25, 107-142, 207-218`)**
   - `pipeline::translate()` hoje faz `Container::parse` + `native_programs` (zlib!) **antes** de checar o cache de disco só para obter `stores`/`threads`/`writes`/`used` — e em cache miss, `emit::translate_plain` faz tudo **pela segunda vez**! **Fix:** gravar esses metadados no cabeçalho `VSH1` do cache para pular parse+zlib em 100% dos hits.
   - `shader_cache.rs:471` faz `[&build[..], container].concat()` copiando o container inteiro em **toda consulta** (mesmo em hit!). **Fix:** `CacheKey::from_parts` com streaming `blake3::Hasher`.
   - Cachear o hash finalizado de `FIXED` (`shader_cache.rs:230`), cachear `canonicalize(&self.root)` uma vez em `Cache::open()` (`cache.rs:120`), não chamar `create_dir_all` em todo miss (`cache.rs:142`), e abrir o arquivo de cache uma só vez (`File::open` + `file.metadata()`, cortando syscalls NTFS pela metade).
   - **Cachear shaders recusados (`docs/unified-memory-audit.md:826-828`):** Hoje shaders recusados reexecutam toda a cascata de retry em toda inicialização.

2. **Migrar 77.000+ arquivos soltos em NTFS para Packfile + Índice mmap (`darner-pipeline/src/cache.rs:101-104`)**
   - 77.082 arquivos soltos (~2,7 GB) causam sobrecarga severa de MFT, `CreateFile`/`CloseHandle` e escaneamento em tempo real do Windows Defender.
   - **Ação:** Packfile append-only (ou particionado em 16 shards) + índice compacto `blake3[0..16] → (offset, len)` em `mmap`, opcionalmente comprimido com LZ4 (DXIL comprime 3–4× com decode > 4 GB/s).

3. **Reformar `darner warm` e `darner translate` (`apps/darner/src/{warm,translate}.rs`, `darner-game/src/sgd5.rs`)**
   - `warm.rs:19, 265, 630-652` cria um **novo processo `darner.exe` a cada `AT_ONCE = 40` pipelines** (1.500 inicializações completas de processo + D3D12 + leitura de `known-pipelines.bin` para 60k pipelines!), usa particionamento estático (`step_by(threads)`) gerando cauda de stragglers, e reescreve **o arquivo inteiro de 1–2 GB `host-pipelines.bin` a cada 1.000 pipelines** (escrita O(N²)!). **Fix:** workers persistentes (respawn só em crash/OOM), work-stealing com `AtomicUsize` e salvamento incremental/no final.
   - `translate.rs:171-352, 567-622`: ler arquivos de até 2 GiB via `mmap` em vez de `std::fs::read` inteiro para RAM; não recriar thread pool + `Validator` + `Host` D3D12 por arquivo em `run()`; usar `available_parallelism()` em `warm()` (hoje fixo em 4 threads); evitar hashear cada shader 3× em `precompile()`.
   - `sgd5.rs:31-79`: reutilizar `zlib_rs::Inflate` por thread (`reset(false)` em vez de alocar ~64 KiB por registro) e pré-alocar `out` com `self.unpacked_size` em vez de `resize(..., 0)` dobrando.

4. **Reduzir stutter na criação de PSOs (`pipeline/make.rs:2100`, `pipeline/host.rs:1250-1425`, `pipeline/library.rs:350, 1103`)**
   - Reservar 1–2 workers dedicados para PSOs urgentes (`DARNER_PIPELINE_ASKED_WORKERS`) para que computes frios de fundo não façam draws travarem.
   - Ajustar `wait_budget` default (hoje **500 ms/frame**, garantindo travadas > 200 ms durante compilação — ver `DARNER_PIPELINE_WAIT_MS`).
   - Em `ROOT_SIGNATURES` (`pipeline/host.rs:1340`), usar chave na pilha + `FxHasher` em vez de `Vec` + SipHash.
   - Persistir e pré-aquecer static samplers junto da pipeline library (`library.rs:350`), e colocar `CALLS` (`:1103` — 2 locks + alocação `String` por operação) atrás de `diagnostics`.

---

## 8. Trilha 6 — `darner-formats`, `darner-simd`, `darner-hle` e `darner-loader`

### 8.1 `darner-formats` & `darner-simd`

1. **Detiling de texturas (`crates/darner-formats/src/texture.rs:1250-1375, 1460-1484`)**
   - **Bug de perf imediato em `walk_xor` (`:1336`):** Reconstrói `XorAxes::new(pattern, bits)` (2 LUTs de 256 × `u64` = 4 KiB, ~4.000 iterações) **em toda chamada `detile`/`tile`**, embora só existam 120 padrões fixos. Cachear com `OnceLock` (como `shared_pattern:625`).
   - **Fast-path ausente para 8 bytes (`:1366`):** `walk_xor` só especializa `bytes == 16`, deixando de fora `bytes == 8` — justamente o caso de elementos de 4 B em `SW_64KB_R_X`/`SW_64KB_Z_X` (`run = 2` → 8 B), caindo no `copy_run` dinâmico em cada bloco! Especializar `4/8/16/32` B e separar loops em head/aligned-body/tail.
   - **`Layout::walk` (`:1250-1297`):** Aloca `Vec` sem `with_capacity` em toda chamada e itera em ordem linear (espalhando acessos entre vários tiles de 4 KiB/64 KiB). Migrar para ordem *tile-major* (micro-tiles de 256 B) e kernels AVX2 de transposição/unpack para micro-tiles Morton.

2. **BCPack (`crates/darner-formats/src/bcpack.rs:741-884, 1052-1095, 1257-1466, 1743-1876`)**
   - **rANS escalar (`lanes_strip:741-884`):** Decodifica 12–16 lanes independentes sequencialmente em structs AoS (~512 B/lane) com 4 branches + busca linear nos buckets. Mudar para **SoA 4-wide/8-wide SIMD (AVX2/SSE2)** e pré-computar ponteiros base por registro.
   - **Memória/L1d:** `decode_bc1..bc5` e todos os decoders zeram 14–18 KiB na pilha (`history` + `strip_buf`) a cada chamada sem necessidade → usar `MaybeUninit`. Reduzir `BC7_HISTORY`/`BC6_HISTORY` de `i16` para `i8` (corta quase pela metade os ~30 KiB de histórico, melhorando L1d).
   - **Vetorização de blocos:** Portar `decode_bc2` (`:1052`) para SWAR (como BC1/BC3); vetorizar `decode_index_set` (`[i16; 16]` = 1 registrador `ymm` AVX2!) e reconstrução de endpoints BC7 (`[u16; 8]` = 1 `xmm`); usar `pdep` (BMI2 com `x86-64-v3`) no bit-packing de BC6H (`:1867`). Para texturas grandes (>1 MiB), paralelizar lanes/tiras entre threads ou fundir reconstrução + detile em compute shader.

3. **Expandir `darner-simd` (`crates/darner-simd/src/{features,dispatch,float,memory}.rs`)**
   - Adicionar detecção e kernels **AVX-512** (Zen 4/5, dobrando largura para 64 B / 16 `f32`).
   - Corrigir `complex_mac_fused` (`float.rs:207-223`): hoje usa 6 ops vetoriais (2 `mul` + 2 `fma` + 2 `add`) em vez de **4 FMAs encadeados** direto no acumulador; adicionar kernel FMA para `butterflies` (`:51-54, 228-247`); desenrolar `differing_prefix_avx2` (`memory.rs:133`) em 4× (128 B/iteração como `common_prefix_avx2`).

### 8.2 Áudio (DSP Reverb, XMA, Opus/SRC, XAudio2)

- **`dsp/convolve.rs` (`:91-116, 177-219`, `dsp.rs:269`):** Trocar FFT complexo de 2048 pontos sobre áudio real de 1024 amostras por **RFFT/IRFFT real de 1024 pontos** (metade do FFT + metade dos MACs no domínio da frequência = **~2× mais rápido** no reverb de até 186 partições!), especializar estágios base radix-4/8 em SIMD (hoje `len = 2, 4, 8` são 100% escalares) e mover a execução para fora da thread de mixagem síncrona quando possível.
- **`darner-formats/src/xma.rs` (`:129-221, 444-601, 1286-1368`):** Passar IMDCT de **`f64` escalar** para **`f32` SIMD** (reusando `darner-simd::float::butterflies`); rastrear `(packet_idx, bit_cursor)` em `next_frame` para eliminar re-scan **O(F²)**; aceitar `&mut Vec<u8>` reutilizável em `read_frame` (elimina ~94 alocações/s por voz); vetorizar dequantização/windowing/`to_i16`.
- **`apu.rs`, `audio.rs`, `xaudio2.rs`:** Reaproveitar buffers de 46 KiB em `apu.rs:437-483, 613` (hoje 3–4 `Vec` allocs + `Vec::drain` por comando Opus/SRC) e avaliar backend SIMD para Opus (`opus-pure` é escalar); em `audio.rs:216-234, 668, 917, 1120`, cachear resolução `(apu_base, host_ptr)` por voz em vez de travar `HEAP` global + 2 `BTreeMap` a cada 256 B (375×/s/voz), pular vozes inativas e trocar `SEEN` mutex por `AtomicU64`; em `xaudio2.rs:17, 302-388`, tirar decode XMA2 síncrono da thread do jogo e eliminar cópia extra para mono/estéreo.

### 8.3 HLE de Sistema (DirectStorage, Arquivos, `xmem`, Input, `xasync`)

1. **DirectStorage (`crates/darner-hle/src/modules/dstorage.rs:1423-1552, 2318, 2715-2738, 2898-2920`)**
   - **`Scratch::zeroed` (`:2715-2738`):** Faz `memset(0)` de até **32 MiB em toda requisição** de leitura/descompressão antes de sobrescrever imediatamente com `seek_read`/`bcpack`/`zlib`. Usar `MaybeUninit` ou manter o buffer no tamanho da capacidade fatiando `&mut bytes[..len]`.
   - Reaproveitar `page_list`/`read_list` no `Scratch` em `into_destination` (`:2898-2920`).
   - Implementar `cancel_with_tag` real (`:2318`, hoje no-op — desperdiça I/O e CPU descomprimindo assets cancelados).
   - Reduzir contenção no lock de guard de `darner-gpu/src/watch.rs` (hoje força `shared_workers` a limitar CPUs single-CCD como o 9800X3D a apenas **4 workers**, pois mais workers geram 1,0–1,6 s de espera no lock em rajadas de 7 s).
   - Tirar os 3 `Instant::elapsed()` de dentro do mutex `scheduler.lanes` (`:1499-1552`).

2. **`xmem.rs` (`crates/darner-hle/src/modules/xmem.rs:1096-1118, 1790-1800, 2181-2236`)**
   - **`XMemFreeDefault` (`:1096-1118`):** Trava o mutex global `VIRTUAL_BLOCKS` em **todo `free`** do título, mesmo para blocos pequenos nunca alocados via `VirtualAlloc`. Fast-path `(ptr & 0xFFFF) != 0 || VIRTUAL_BLOCK_COUNT.load(Relaxed) == 0` elimina o lock em ~99%+ dos frees!
   - **`shown_at` / `Shown::at` (`:1790-1800, 2204-2236`):** Chamado a cada conclusão `PAGE_DESTINATION` do DirectStorage; executa **~67 alocações de heap + 64 clones atômicos de `Arc<Section>`** + varredura linear de `self.long` por página para uma única textura de 4 MiB. Passar um único `&mut Vec<(usize, usize)>` reutilizável e indexar `self.long` por ID de seção.
   - `page_window` (`:2181`): evitar chamar `runs()` (aloca `Vec`) só para checar se há 1 trecho contíguo.

3. **Tempestade de 30.500 syscalls/s em `gameinput.rs` (`crates/darner-hle/src/modules/gameinput.rs:138, 3888-4210`)**
   - A thread de polling roda a **125 Hz (a cada 8 ms)** chamando `Host::keys()`, que dispara **244 chamadas `GetAsyncKeyState` por tick (~30.500 syscalls win32k/s!)** + `MapVirtualKeyW` + alocações de `Vec`; botões do mouse são consultados **2× por tick** (`Host::mouse` + `Host::overlay`), `focused()` 3–4× por tick e `Host::pad()` aloca `Vec` mesmo sem controle conectado.
   - **Otimização:** Manter bitmap atômico `[AtomicU64; 4]` atualizado nos eventos `WM_INPUT`/`WM_KEYDOWN`/`WM_KEYUP` da thread de janela (0 syscalls por tick, iterando teclas pressionadas via `trailing_zeros()`), tabela fixa `[u32; 256]` de VK→scancode construída no startup/`WM_INPUTLANGCHANGE`, e reutilizar buffers sem alocação.

4. **Arquivos (`crates/darner-hle/src/modules/files.rs:162-238, 371-405, 451-534, 1258, 1324-1366`) & `xasync.rs`**
   - Em `CreateFileW/A/2`: não converter UTF-16→`String` nem travar `KINDS` mutex a cada open (avaliar path via closure só nas ~3 combinações raras nunca vistas).
   - Em `translate()`: trocar `DRIVES: Mutex` por `RwLock`/array fixo `[OnceLock<...>; 26]`; só chamar `clean_path()` se `tail` contiver `'.'` (evita `Vec` em ~99% dos caminhos); usar buffer de pilha `[u16; 260]` com fallback para heap.
   - Em `ReadFile` (~80.000 leituras pequenas no startup): colocar os 3 `QueryPerformanceCounter` (`Instant::now/elapsed`) atrás de `#[cfg(feature = "diagnostics")]` (poupa ~240k chamadas QPC no startup) e reusar buffer TLS em `bounced_read` (hoje aloca/zera até 8 MiB por leitura).
   - Em `xasync.rs` (`:428, 621, 1096, 1463`): fazer sharding de `CALLS`, fast-path `AtomicBool` em `Monitors::notify`, não chamar `idle.notify_all()` incondicionalmente em `Queue::ran`, e mover `pending_with` de `thread::spawn` para o `POOL` existente.

### 8.4 `darner-loader` (Emulação Zen 2, TLS, `callhook` e Startup)

1. **Patch estático no load-time de instruções Zen 2 em CPUs Intel (`crates/darner-loader/src/console_insn.rs:96-129, 222, 323, 411, 587-635`)**
   - **Problema:** `DARNER_PATCH_SSE4A` é desligado por padrão para evitar races de código automodificável (SMC) com outras threads rodando — deixando `insertq`/`extrq` dispararem **~3.700 exceções `#UD` → VEH por segundo** em CPUs Intel (~4–11 ms/s + poluição de cache/pipeline). Além disso, instruções cruzando fronteira de 16 bytes nunca podem ser patcheadas em runtime via `cmpxchg16b`, e `clzero` avulso/`rdpid`/`rdpru` não são patcheados. No slow-path do VEH, ainda trava 2 mutexes (`PATCHING`, `SEEN`) e chama `VirtualQuery` até 16× em loop.
   - **Ação:** Antes de `spawn_main` (enquanto single-threaded, como `tls::redirect`), consultar CPUID, varrer `.text` uma vez e patchear estaticamente `insertq`/`extrq`/`clzero`/`clwb`/`monitorx`/`mwaitx`/`rdpid` para stubs/NOPs sem risco de race nem restrição de alinhamento de 16 B. No `clzero_stub` (`:96-116`), trocar 8 stores escalares por 2× `vmovdqa ymm0` de 32 B. No VEH fallback, trocar `SEEN` por `AtomicU32` e usar 1 única `VirtualQuery`.

2. **TLS Redirect, `callhook` e Startup PE (`tls.rs`, `callhook.rs`, `threads.rs`, `windows.rs`, `prepare.rs`, `publish.rs`)**
   - **`tls.rs:79-140`:** Acelerar varredura no startup com `memchr::memchr(0x65, ...)`. Como visão estrutural de longo prazo, iniciar por um stub `.exe` mínimo sem TLS estático (carregando o runtime em `darner_runtime.dll`) devolve o slot TLS 0 ao executável do título e **elimina todos os 53.246 thunks `call`/`ret`** em leituras `gs:[0x58]`.
   - **`callhook.rs:58-107`:** Oferecer thunk leve sem `pushfq`/`popfq` (~30–40 ciclos) nem save/restore de `xmm0..5` quando o hook não precisa, e empacotar thunks num bump-allocator executável compartilhado (em vez de gastar um grânulo VA de 64 KiB + entrada iTLB por thunk de ~100 B).
   - **Startup:** Em `windows.rs:440-458`, agrupar `VirtualProtect` do IAT por página de 4 KiB (~2–6 syscalls em vez de ~2.000); em `prepare.rs:175-215`, filtrar blocos de relocação por página antes de alocar `Vec` de 100k+ entradas; em `publish.rs:17`, não reler e comparar 150 MiB inteiros do `.dll` cacheado a cada inicialização.

---

## 9. O Que NÃO Perseguir (Armadilhas Já Medidas no Repositório)

Para evitar que o time gaste semanas retestando caminhos já refutados em hardware real (`docs/findings.md`, `docs/unified-memory-audit.md`, `docs/loose-pipelines.md`):

- **Acesso in-place (memória do sistema / PCIe) para buffers quentes de leitura/escrita em GPU discreta:** Perde feio para cópias em VRAM (`43,7 ms` vs `29–39 ms` no PR #3102; `DARNER_PORT_CONSTANTS=1` em placa de 12 GB trava a GPU; escrita em L0 é 152× mais lenta). *Exceção que vale medir:* escrita CPU→GPU via **ReBAR (`GPU_UPLOAD`)** e fallback só para buffers recusados pela VRAM.
- **Copy-back preguiçoso ingênuo que drena páginas armadas na submissão seguinte (PR #3118):** Ficou **1,7–2,0× mais lento** que copy-back eager; além disso, 5.000 `VirtualProtect`/frame custam **+35 ms/frame**. Lazy copy-back só faz sentido se for altamente seletivo (sobre section views, selado em blocos multi-frame e descartado se sobrescrito antes de lido).
- **FMA / micro-otimizações genéricas de ALU esperando ganho de FPS em cenas CPU-bound:** No rig de teste, cada micro-otimização isolada (`DARNER_SHADER_OPT=127`, etc.) moveu **0–0,1 ms**. Priorizar primeiro CPU da thread de submissão, locks, barreiras e compile-time — e medir otimizações de DXIL em cenas comprovadamente GPU-bound.
- **Ligar `DARNER_CARD_AWAKE=1`:** Piorou o jogo real (`17,4 fps` vs `19,0 fps` na RTX 4070 Ti SUPER) e segurou menus.
- **Ligar `DARNER_LOOSE_COMPUTE=1` (`0x218`):** Descartou 29% dos draws vs 3% no fallback `E_NOTIMPL` → `0x1f0`.
- **Mapear páginas em 16 threads (`DARNER_MAP_THREADS=auto`):** Piorou a cena do dormitório de 125 ms → 260 ms/frame por contenção no lock interno de views/proteção do Windows.
- **Adicionar `mimalloc`:** Já está ativo como `#[global_allocator]` em `crates/darner-gpu/src/lib.rs:50-52`.
- **Remover validação `dxil.dll` do runtime:** Já foi verificado que `Validator` só roda em testes e ferramentas offline, não na tradução em runtime.
- **Otimizar para PCs com 16 GB de RAM:** Limite físico documentado (`docs/unified-memory-audit.md:754-755`) — o próprio jogo já aloca ~13,5 GB antes do emulador alocar o primeiro byte. O alvo realista de otimização de RAM é caber com folga em **32 GB**.

---

## 10. Disciplina de Medição e Engenharia para o Time

1. **Sempre medir com `--release` (fat LTO), nunca com `--profile fast`**, e com `-NoMenu` no launcher para impedir que `darner-settings.txt` contamine comparações A/B.
2. **Criar um benchmark sintético end-to-end de `Host::submit`** (`docs/unified-memory-audit.md:604-609`): hoje `darner replay` mede apenas o tempo de GPU, deixando o maior gargalo do emulador (`preparing`, 20–47 ms/frame) sem benchmark reproduzível offline.
3. **Usar a suíte de microbenchmarks `#[ignore]` já existente** (`cargo test --release -p <crate> <nome> -- --ignored --nocapture`), em especial:
   - `darner-gpu`: `frame_of_refreshes`, `host.rs` (22508, 23788, 24341), `shadow.rs:4852`, `gpudetile.rs:622`, `indirect.rs:4680`, `object.rs:559`.
   - `darner-shader`: `cargo bench -p darner-shader` (`guard_runs`), `bitcode.rs:1688`, `bitcode/opt.rs:7711` (`bench_dxil_opt_hw_gpu`).
   - `darner-formats` / `darner-simd` / `darner-hle`: `bcpack.rs:3774, 3808`, `xma.rs:1594, 1754`, `darner-simd/tests/memory.rs:106`, `dsp/convolve.rs:313`, `dstorage.rs:3666, 3720`, `xmem.rs:6627`.
4. **Cuidados estruturais do repositório:**
   - **Não mexer em `Cargo.lock` sem necessidade** (alterações nas dependências de `darner-shader` alteram `DARNER_TRANSLATOR` e invalidam os caches de shaders de todos os usuários).
   - **Refatorar `host.rs` (1,1 MB, atualmente em exceção no `xtask/src/policy.rs:52`)** ao mexer na fila de submissão: além de cumprir a policy de tamanho (< 1 MiB), dividir em submódulos melhora tempos incrementais de compilação dos devs.
   - **Validar os 3 gates antes de PRs:**
     - `cargo clippy --workspace --all-targets --locked -- -D warnings`
     - `cargo clippy --workspace --all-targets --all-features --locked -- -D warnings`
     - `cargo test --workspace --locked` (+ `cargo test -p darner-gpu --features diagnostics` se tocar `replay`) e `cargo xtask policy`.
