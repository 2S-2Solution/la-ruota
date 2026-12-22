# La Ruota 2.15 — PyTorch 2.15.0 ROCm nativo per Radeon VII (gfx906) su Windows

**2S · 2Solution** · novembre 2026, aggiornata l'11 dicembre 2026

La Ruota 2.15 è PyTorch **2.15.0** compilato per la **AMD Radeon VII (gfx906)** su Windows con il
kit **ROCm 10.1** di AMD (TheRock), con **MIOpen 3.6** corretta per gfx906. Il pacchetto di
installazione è nella pagina **Releases** (`la-ruota-gfx906-2.15-AAAA.MM.GG.exe`): questa cartella
contiene i sorgenti di quello che il pacchetto porta.

## Come è fatta

A differenza della 2.5, qui PyTorch non ha bisogno di quasi nessuna modifica: dalla 2.15 il supporto
ROCm su Windows è a monte (`USE_ROCM` su WIN32, LoadHIP con i rami Windows, hipify funzionante), e il
kit di sviluppo ROCm 10.1 si installa con pip (`rocm-sdk-devel`). Restano:

| pezzo | da dove | cosa fa La Ruota |
|---|---|---|
| PyTorch | tag `v2.15.0` (commit `31a77fc`) | 5 patch ([patches/](patches/)), build con MKL e code object V5 |
| librerie ROCm 10.1 | wheel nightly di AMD `10.1.0a20260822` (`rocm.nightlies.amd.com/whl-multi-arch`) | nessuna modifica; si scaricano all'installazione |
| runtime HIP | driver Adrenalin (runtime 5.7) | lo shim `amdhip64_7.dll` del kit [rocm-marconi](https://github.com/2s-2solution/rocm-marconi) offre le API di HIP 7 sopra il driver |
| MIOpen | 3.6.0, rocm-libraries `416eae89` (lo stesso commit della nightly) | 5 patch, nel repository [miopen-gfx906](https://github.com/2s-2solution/miopen-gfx906); tutte attive |
| torchvision | ramo principale (0.30.0a0, commit `4260301`) | compilata contro questa torch |
| ponte rocblas-det | kit [rocm-marconi](https://github.com/2s-2solution/rocm-marconi/tree/main/rocblas-det), MIT | davanti alla `rocblas.dll` della wheel AMD: GEMM fp32 ripetibili al bit (vedi sotto) |

## Le cinque patch di PyTorch

- **[0001](patches/0001-ROCm-softmax-exp-a-64-bit-per-fp64-dim-1024.patch) — softmax fp64.** In
  `aten/src/ATen/native/cuda/SoftMax.cu`, nel ramo `USE_ROCM`, per righe di più di 1024 elementi
  `SumExpfFloat` e `SoftMaxForwardWithMulEpilogue` usano `__expf`, l'esponenziale a 32 bit, anche
  quando l'accumulatore è `double`. Il softmax fp64 sbaglia di ~2e-6 relativo per elemento e la somma
  resta 1, quindi nessun controllo se ne accorge. Con accumulatore `double` ora si usa `std::exp`.
  Il difetto c'è anche nella wheel di AMD.
- **[0002](patches/0002-lstsq-gels-su-GPU-rango-non-pieno-segnalato-in-infos.patch) — lstsq.**
  `linalg_lstsq_gels` (QR più triangolare, il ramo della matrice singola) non scrive mai `infos`: con
  una matrice a rango non pieno la GPU restituisce inf/nan senza errore, mentre la CPU e il ramo in
  lotto sollevano `LinAlgError`. Ora `infos` riceve l'indice del primo zero sulla diagonale di R, come
  fa LAPACK `?trtrs`, e l'errore sale come sulla CPU, senza sincronizzazioni in più.

- **[0003](patches/0003-miopen-RNN-cache-dello-stato-dropout-mai-distrutta-u.patch) — uscita 127 dopo
  una RNN con dropout** (dicembre 2026). In `aten/src/ATen/native/miopen/RNN_miopen.cpp` la cache dello
  stato del dropout è uno statico di funzione: a fine processo il suo distruttore chiama
  `event->synchronize()` e `raw_delete()` quando il runtime HIP è già chiuso, l'eccezione esce dal
  distruttore e il processo termina con codice 127, dopo aver finito il lavoro, per ogni GRU/LSTM/RNN
  con `dropout > 0` sulla GPU. Ora la cache è allocata con `new` e lasciata al sistema operativo. Chi ha
  il pacchetto 2026.11.15 può aggirarlo chiamando `torch._C._cudnn_clear_dropout_state()` prima di
  uscire (per esempio con `atexit`).
- **[0004](patches/0004-jiterator-ROCm-niente-nel-nome-del-file-di-cache-Win.patch) — cache jiterator su
  Windows** (dicembre 2026). Il nome del file di cache contiene `gcnArchName`
  (`gfx906:sramecc+:xnack-`) e su Windows i `:` non sono ammessi: ogni scrittura falliva
  (`Failed to write temporarily kernel cache file`) e i kernel jiterator si ricompilavano in ogni
  processo. I `:` diventano `_`.
- **[0005](patches/0005-_addmm_activation-GELU-sulla-GPU-GELU-esatta-come-la.patch) — GELU esatta nel fast path del
  Transformer** (22 dicembre 2026). In inferenza (`eval()` e `no_grad`)
  `nn.TransformerEncoderLayer(activation="gelu")` passa da `torch._transformer_encoder_layer_fwd`, la
  cui FFN chiama `_addmm_activation(use_gelu=True)`. Sulla GPU PyTorch applica la GELU approssimata
  con la tangente iperbolica (`Blas.cpp`, per imitare l'epilogo GELU di cuBLASLt), sulla CPU quella
  esatta: l'inferenza sulla GPU calcolava un'altra funzione rispetto alla CPU e all'addestramento
  (uscita di uno strato con d_model 32: scarto 1e-5 dalla rete fp64 contro 5e-8 della CPU). Con la
  GELU la patch salta il percorso Lt e applica la GELU esatta: GPU 4,6e-8. È un comportamento di
  PyTorch ufficiale su ogni GPU, anche NVIDIA: qui La Ruota se ne discosta di proposito. Con le
  wheel precedenti si aggira con `torch.backends.mha.set_fastpath_enabled(False)`.

Le patch toccano i sorgenti `cuda/`; dopo hipify vanno applicate anche alle copie `hip/` generate
(oppure si lancia hipify dopo averle applicate).

## Compilare

Servono Visual Studio 2022 Build Tools, Python 3.12, Git, e circa 3 ore con 8 compilazioni in
parallelo su 32 GB di RAM.

1. Sorgenti: `git clone --branch v2.15.0 --recurse-submodules https://github.com/pytorch/pytorch`,
   poi `python tools/amd_build/build_amd.py` (hipify) e le cinque patch.
2. Venv di build con Python 3.12: le wheel ROCm `10.1.0a20260822` dall'indice AMD (`rocm`,
   `rocm-sdk-core`, `rocm-sdk-libraries`, `rocm-sdk-device-gfx906`, `rocm-sdk-devel`), poi
   `python -m rocm_sdk path --root` per srotolare il kit; da PyPI `mkl-static==2026.2.0`,
   `mkl-include==2026.2.0`, `intel-openmp==2026.2.0`, `cmake<4.3`, `ninja==1.13.0`,
   `scikit-build-core`, `numpy==2.2.6` e i requisiti di `requirements-build.txt`.
3. `set LARUOTA_PT=<sorgenti>` e `build\esegui_msvc.cmd <python del venv> build\costruisci_215.py`.
   Lo script svuota `HIP_PATH` e `ROCM_PATH` (un ROCm installato porterebbe header sbagliati), usa il
   clang del kit, `HIPFLAGS=-mcode-object-version=5`, `BLAS=MKL` e, con CMake 4, spegne la scansione
   dei moduli C++ e il modulo di fmt (`CMAKE_CXX_SCAN_FOR_MODULES=OFF`, `FMT_MODULE=OFF`).
4. `build\ripulisci_wheel.py <wheel> <wheel ripulita>` toglie Intel OpenMP dalla wheel (non si
   ridistribuisce: arriva da PyPI con `intel-openmp`) e il percorso della cartella temporanea di
   build dai file CMake.
5. torchvision: installare la torch nel venv di build, `set LARUOTA_VISION_SRC=<sorgenti>`,
   `build\esegui_msvc.cmd <python> build\costruisci_vision.py`. Con ninja nel PATH: senza,
   `cpp_extension` passa a hipcc i percorsi di Visual Studio non quotati.

## Installatore

[installatore/](installatore/) contiene gli script del pacchetto. `installa.ps1` crea un venv,
scarica le librerie ROCm da AMD, installa le wheel di La Ruota, mette lo shim di Marconi e la MIOpen
3.6 al posto dei file corrispondenti delle wheel AMD e scrive i percorsi di MIOpen in un `.pth` del
solo ambiente di La Ruota. Dal pacchetto di dicembre mette anche il ponte rocblas-det:
rinomina la `rocblas.dll` della wheel AMD in `rocblas_ruota101.dll` e mette il ponte al suo posto,
solo se lo sha256 dell'originale è quello per cui il ponte è costruito (`7080F485…`), altrimenti si
ferma; `-SenzaPonte` lo salta. `verifica.py` confronta GPU e CPU (matmul, conv RGB, LSTM a 2 strati,
softmax fp64, lstsq, MKL, compilazione MIOpen) e da dicembre controlla anche che una GEMM 192×64×6144
ripeta al bit, che un processo con una GRU con dropout esca con 0 e che la cache jiterator si scriva;
dal 22 dicembre anche che uno strato Transformer con GELU in inferenza dia sulla GPU lo stesso
risultato della CPU.

## GEMM fp32 ripetibili al bit (ponte rocblas-det, dicembre 2026)

Con `torch.use_deterministic_algorithms` spento PyTorch permette a hipBLAS le addizioni atomiche, e
Tensile sceglie per le GEMM strette e lunghe lo split-K «GlobalSplitU» con addizioni atomiche, che
sommano in ordine diverso a ogni esecuzione. Senza ponte, con la rocBLAS della ROCm 10.1, 18
combinazioni di GEMM su 51 (17 forme × 3 trasposizioni, 30 ripetizioni) non si ripetono al bit, e un
addestramento ripetuto dà pesi diversi (una GRU a 2 strati: 11 parametri su 12). Il ponte
[rocblas-det](https://github.com/2s-2solution/rocm-marconi/tree/main/rocblas-det) vieta sempre le
atomiche e manda le GEMM fp32 strette e lunghe a un kernel split-K a ordine fisso: 0 combinazioni su
51, 0 parametri su 12. 16×16×65536 passa da 0,9-4,4 ms a 0,25-0,27 ms, 32×96×36000 da 1,2-1,8 ms a
0,30 ms; 4096³ resta a 12,3 ms; dove rocBLAS usava le atomiche costa 10-60 µs in più.
`ROCBLAS_DET=0` lo rende un passante puro, `ROCBLAS_DET_KERNEL=0` lascia solo il divieto delle
atomiche. Vale per la stessa scheda, le stesse librerie e lo stesso ponte (non rende la GPU uguale
alla CPU); index_add, scatter e simili richiedono ancora `torch.use_deterministic_algorithms(True)`.

## Risultati misurati

Radeon VII, Windows 10 22H2, driver Adrenalin 25.Q3, 14 novembre 2026:

| | La Ruota 2.15 | wheel AMD 2.15 (stesse librerie ROCm, stesso shim) |
|---|---|---|
| regressione di La Ruota, 17 gruppi di prove contro la CPU | **17/17**, senza variabili d'ambiente | 15/17 senza correzioni; 17/17 solo con 7 variabili MIOpen e correzioni esterne |
| GEMM fp16 sulla GPU | 11,0 TFLOPS | 10,7 TFLOPS |
| matmul fp32 sulla CPU (4096) | 800-900 GFLOPS (MKL) | 14 GFLOPS (OpenBLAS a un thread) |
| code object | V5, caricati dal driver così come sono | V6 in kpack, convertiti dallo shim |

`prova_torchvision.py`: nms, roi_align, deform_conv2d e ResNet-18 sulla GPU uguali alla CPU.

## Limiti noti

- **`torch.backends.cudnn.benchmark = True` vuol dire autotuning di MIOpen.** Dalla 2.6 PyTorch chiede a
  MIOpen la ricerca esaustiva quando `benchmark` è acceso (la 2.5 non la chiedeva mai). Per una forma
  di convoluzione che il database di MIOpen non conosce la prima esecuzione può durare minuti
  (`ConvAsm1x1U`: 2.673 configurazioni, circa 14 minuti); il risultato resta nella cache di MIOpen.
  Con `benchmark = False` MIOpen sceglie senza autotuning.
- **lstsq su una matrice quasi singolare.** La patch 0002 segnala il rango non pieno quando la
  diagonale di R ha uno zero esatto, come LAPACK `?trtrs`. Se la matrice è singolare solo
  numericamente (fp32, `A = [[1, 2], [2, 4], [3, 6]]`), la QR della GPU lascia un pivot piccolissimo ma
  non nullo: la GPU restituisce valori finiti enormi (`[5410732, -2705366]`) mentre la CPU solleva
  `LinAlgError`. Il driver `gels` presuppone il rango pieno anche a monte; per matrici che possono
  essere singolari usare `driver="gelsd"` sulla CPU o controllare il condizionamento.

## Corretti a dicembre 2026

- **Kernel assembly di MIOpen.** Il LEGGIMI di novembre diceva che il COMgr della ROCm 10.1 non li
  assemblava e che le patch MIOpen 0001-0003 restavano inattive. Era sbagliato: quelle prove caricavano
  MIOpen fuori da PyTorch (MIOpenDriver) e Windows le dava la `amd_comgr.dll` di `System32`, una COMgr
  2.5 del driver Adrenalin, che passa a lld le opzioni dell'assemblatore. In La Ruota 2.15
  `torch._rocm_init` precarica la COMgr 3.4 del kit: con cache vuota e ogni solver imposto,
  `ConvAsmBwdWrW3x3`, `ConvAsmImplicitGemmV4R1DynamicWrw`, `ConvAsmBwdWrW1x1` e `ConvAsm1x1U` si
  compilano e danno scarti tra 1e-7 e 2e-6 dalla CPU (`verifica_miopen.py` di miopen-gfx906). Tutte e
  cinque le patch sono attive, anche con la MIOpen del pacchetto di novembre.
- **Uscita 127 dopo una RNN con dropout** e **cache jiterator** su Windows: patch 0003 e 0004.
- **GELU tanh nel fast path del Transformer sulla GPU** (22 dicembre): patch 0005.
