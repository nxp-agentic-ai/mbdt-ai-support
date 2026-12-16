# IPCF -- MBDT Block Reference

Retrieval-optimized reference for AI agents configuring the IPCF
(Inter-Platform Communication Framework) peripheral on any NXP MBDT-targeted
Simulink model. Covers the `Ipcf` block (`MaskType = s32k3_ipcf`), the full
`api_func` surface, the shared-memory instance enum, the managed vs.
unmanaged buffer API split, interrupt integration, and external-config-tool
dependencies. Verified on S32K3 (RTD, MATLAB R2026a).

IPCF is NXP's **inter-core communication middleware** for multicore MCUs. It
provides a zero-copy shared-memory channel between cores (e.g., M7 and M33
on S32K358) without a bus transaction for the data payload. The API is split
into two tiers: **managed** (the driver allocates/frees shared-memory
buffers for you) and **unmanaged** (the application acquires a raw pointer
and manages the payload directly). All transmit operations are non-blocking;
the receiver is notified via an interrupt.

---

## 1. Peripheral Overview

Adding IPCF to a model means placing five artefacts:

| # | Artefact | Where it lives | Owner |
|---|---|---|---|
| 1 | S32CT / EB tresos project: IPCF instance declared, shared-memory region configured, cores assigned | External | External config tool |
| 2 | Board-init entry: `ipc_shm_init_instance` call for each configured instance | `mbdt_board_init.c` | `editing-mbdt-board-init` skill |
| 3 | `Ipcf` block with `api_func = ipc_shm_init_instance` (if init is handled in model rather than board-init) | Simulink model | This skill |
| 4 | Runtime `Ipcf` blocks: `ipc_shm_tx`, `ipc_shm_acquire_buf` / `ipc_shm_release_buf`, or unmanaged variants | Simulink model | This skill |
| 5 | `Hardware_Interrupt_Handler` block: `irqGroup=Ipcf` for Rx notification | Simulink model | `isr.md` reference |

**Silent failure modes if any is missing:**

- Missing (1): `instance` enum = `"No instances configured"` sentinel; IPCF
  channel undefined.
- Missing (2/3): `ipc_shm_init_instance` never called; all transmit calls
  fail silently or access uninitialized shared memory.
- Missing (5): Rx data arrives in shared memory but the receiving core never
  wakes up to process it (polling fallback required).

**Key characteristics:**

- **Zero-copy shared memory.** No data is copied between cores; the sender
  writes a buffer in shared RAM that the receiver reads directly.
- **Managed vs. unmanaged split.** Managed: `ipc_shm_acquire_buf` /
  `ipc_shm_tx` / `ipc_shm_release_buf`. Unmanaged: `ipc_shm_unmanaged_acquire`
  / `ipc_shm_unmanaged_tx`. Use managed API for variable-length messages;
  unmanaged for fixed-layout shared structures.
- **Instance-based.** Each shared-memory channel is an `instance` index
  configured in the S32CT IPCF driver.
- **ISR-driven Rx.** The receiver side adds a `Hardware_Interrupt_Handler`
  block with `irqGroup = Ipcf` to respond to Tx notifications from the
  remote core.

---

## 2. The `Ipcf` Block -- Complete Behavioral Model

**One `Ipcf` block = one `ipc_shm_*` function call.** `MaskType = s32k3_ipcf`.

### 2.1 The `api_func` enum -- the function selector

**Always read the live `api_func.Enum`** via
`get_param(<ipcfBlk>,'DialogParameters')`. Values read live from S32K3 RTD
(R2026a):

| `api_func` | Tier | Role | Resource params needed |
|---|---|---|---|
| `ipc_shm_init_instance` | Init | Initialize one IPCF shared-memory instance | `instance` |
| `ipc_shm_acquire_buf` | Managed | Acquire a managed shared-memory buffer for writing | `instance` |
| `ipc_shm_release_buf` | Managed | Release a previously acquired managed buffer | `instance` |
| `ipc_shm_tx` | Managed | Transmit a managed buffer to the remote core | `instance` |
| `ipc_shm_unmanaged_acquire` | Unmanaged | Acquire a raw unmanaged shared-memory pointer | `instance` |
| `ipc_shm_unmanaged_tx` | Unmanaged | Transmit using the unmanaged (raw pointer) channel | `instance` |

Selecting `api_func` reshapes the S-Function's ports. **Set `api_func` first.**

### 2.2 Parameter surface

| Name | Type | Semantics |
|---|---|---|
| `api_func` | enum | Function selector (see Sec. 2.1) |
| `instance` | enum | IPCF instance index; sentinel = `"No instances configured"` |
| `text` | string | System-managed cache -- **never set** |

### 2.3 The `instance` enum

Entries correspond to IPCF instance indices declared in Peripherals -> IPCF
in S32CT. Each instance maps to a shared-memory region and a pair of
(local core, remote core). Read live; never assume index values.

### 2.4 Sentinel rules

| Resource | Sentinel | Action |
|---|---|---|
| `instance` | `"No instances configured"` | Declare IPCF instances in Peripherals -> IPCF in S32CT |

### 2.5 Port signatures per `api_func`

Port types verified live on S32K3 (R2026a) where noted.
**Always read port types live from the block after setting `api_func`** --
ports change with `api_func` and are authoritative only from `get_param`.

| `api_func` | Inputs | Outputs | Notes |
|---|---|---|---|
| `ipc_shm_init_instance` | none | y1: status (int32) | Init; typically in board-init or Initialize Function |
| `ipc_shm_acquire_buf` | none | y1: buf_ptr (uint32 address) | Returns pointer to acquired shared buffer |
| `ipc_shm_tx` | u1: buf_ptr (uint32) | y1: status (int32) | Transmits acquired buffer to remote core |
| `ipc_shm_release_buf` | u1: buf_ptr (uint32) | y1: status (int32) | Releases buffer back to driver pool |
| `ipc_shm_unmanaged_acquire` | none | y1: buf_ptr (uint32 address) | Returns pointer to fixed unmanaged channel |
| `ipc_shm_unmanaged_tx` | none | y1: status (int32) | Notifies remote core; no buffer argument |

> **Note:** Port types above are indicative; verify live via
> `get_param(blk,'PortHandles')` or by reading compiled port data-types
> after setting `api_func`. The managed vs. unmanaged split is the key
> behavioral difference -- not the port types.

### 2.6 Selection ordering

1. `api_func` first (reshapes ports).
2. `instance` next.

One `set_param` per parameter.

---

## 3. Required Block Catalog

| Block name | `MaskType` | Library | Role |
|---|---|---|---|
| `Ipcf` | `s32k3_ipcf` | `mbd_s32k3_utility_library/IPCF Blocks` | Wraps one `ipc_shm_*` function |
| `Hardware_Interrupt_Handler` | `s32k3_isr_handler` | `mbd_s32k3_isr_library` | Rx interrupt notification (`irqGroup=Ipcf`) |

Discover exact paths via `get_mbdt_toolbox('s32k3','blocks')`.

---

## 4. Configuration Workflow

### 4.1 Peripherals -> IPCF in S32CT

Declare each IPCF instance:
- Instance index (0, 1, ...).
- Shared-memory base address and size.
- Local core ID and remote core ID.
- Number of channels (managed buffer pools or unmanaged slots).

Confirm via `nxp_s32ct_inspect(kind='instances')`.

### 4.2 Board Initialization (Simulink model)

Add via [`editing-mbdt-board-init`](../../editing-mbdt-board-init/SKILL.md):

```
Component : Ipcf   (or Custom if no catalog entry exists)
Priority  : (verify live)
Enabled   : true
Header    : #include "ipc_shm.h"
Code      : ipc_shm_init_instance(0, &ipc_shm_cfg[0]);
```

One board-init entry per configured instance. Priority and exact config
symbol must be verified live via `mbdt_board_init('get', modelName)` -- do
not carry them from memory.

#### Expected generated C files

A correctly-configured IPCF peripheral must cause the config tool to
emit these generated units. If any are missing, the build fails at
compile/link time -- authoritative evidence of a config-tool-side
problem, NOT a model problem. Confirm the exact file names against the
generated `{model}_Config/` folder -- do not cite from memory.

| Generated file | Emitted from | Flavor |
|---|---|---|
| `ipc_shm_cfg.h` / `ipc_shm_cfg.c` | Peripherals -> IPCF (always) | IPCF shared-memory config |

**If `fatal error: ipc_shm.h: No such file` appears at build time:** the
IPCF component is not in the include path. Do NOT touch the model.
Confirm IPCF component is enabled in S32CT and re-generate.

#### RTD documentation

Read the **UM** and the **IM** before modifying the external configuration
tool project, or before implementing a user request the shipped examples do
not cover. `{s32k3_root}` = `mbd_find_s32k3_root()`:

```
{s32k3_root}\S32K3_RTD\SW*_RTD_R*_*.*.*\eclipse\plugins\Ipcf_TS_T40D*_M70I*_R0\doc\
    RTD_IPCF_IM.pdf   RTD_IPCF_UM.pdf
```

Read IM for shared-memory region layout and init-order requirements.

### 4.3 Model Runtime Blocks

**Managed transmit pattern (sender side):**

```
Ipcf: api_func=ipc_shm_acquire_buf, instance=<N>
  --> output: pointer to shared buffer
Ipcf: api_func=ipc_shm_tx, instance=<N>
  --> transmits the acquired buffer to the remote core
```

**Rx notification (receiver side):**

```
Hardware_Interrupt_Handler: irqGroup=Ipcf, irqHandlers=<IPC_SHM_ISR>
  --> Function-Call Subsystem: process received data
```

**Unmanaged transmit:**

```
Ipcf: api_func=ipc_shm_unmanaged_acquire, instance=<N>
  --> output: raw pointer to fixed unmanaged channel
Ipcf: api_func=ipc_shm_unmanaged_tx, instance=<N>
  --> notifies remote core that data is ready
```

---

## 5. Initialize Function Pattern

IPCF initialization (`ipc_shm_init_instance`) is typically placed in the
board-init sequence. If per-model runtime initialization is required:

```matlab
% In Initialize Function subsystem:
% Ipcf block: api_func=ipc_shm_init_instance, instance=<N>
set_param(blk, 'api_func',  'ipc_shm_init_instance');
set_param(blk, 'instance',  '<instance_index>');  % read live from block's instance enum
```

---

## 6. Runtime Data Flow

**Sender (managed):**

```
[Step function -- data ready to send]
  Ipcf: ipc_shm_acquire_buf(instance)
    output: buf_ptr (pointer to shared buffer)
  [Write payload into buf_ptr]
  Ipcf: ipc_shm_tx(instance)
    --> sends buffer; remote core notified via hardware interrupt
```

**Receiver:**

```
[Hardware interrupt fires on remote core]
  Hardware_Interrupt_Handler: irqGroup=Ipcf
    --> Function-Call Subsystem
    --> read payload from shared buffer
    --> optionally call ipc_shm_release_buf to free the buffer
```

---

## 7. Interrupt Dependencies

The receiver side requires a `Hardware_Interrupt_Handler` block:

```matlab
set_param(isrBlk, 'irqGroup',    'Ipcf');
set_param(isrBlk, 'irqHandlers', '<IPC_SHM_ISR>');  % read live
```

See `isr.md` for full `Hardware_Interrupt_Handler` reference. The sender
side does not need an ISR block; it only calls `ipc_shm_tx`.

---

## 8. Configuration Correlation Matrix

| Setting | Owned by | Where visible in Simulink |
|---|---|---|
| IPCF instance index | Peripherals -> IPCF in S32CT | `instance` enum on `Ipcf` block |
| Shared-memory region | Peripherals -> IPCF -> memory map | Compiled-in; not exposed on block |
| Core assignment | Peripherals -> IPCF -> core IDs | Compiled-in; not exposed on block |
| Rx ISR enable | Peripherals -> IPCF interrupt config | `irqHandlers` enum on ISR block |
| Board-init call | `editing-mbdt-board-init` | Board-init sequence |

---

## 9. Common Usage Patterns

### Pattern 1: M7 -> M33 data transfer (managed)

```matlab
% Sender (M7 model)
set_param(acquireBlk, 'api_func', 'ipc_shm_acquire_buf');
set_param(acquireBlk, 'instance', '0');  % read live
set_param(txBlk,      'api_func', 'ipc_shm_tx');
set_param(txBlk,      'instance', '0');

% Receiver (M33 model) -- ISR block
set_param(isrBlk, 'irqGroup',    'Ipcf');
set_param(isrBlk, 'irqHandlers', 'IPC_SHM_ISR');  % read live
```

### Pattern 2: Fixed-layout unmanaged channel

```matlab
set_param(uaBlk, 'api_func', 'ipc_shm_unmanaged_acquire');
set_param(uaBlk, 'instance', '0');
set_param(utBlk, 'api_func', 'ipc_shm_unmanaged_tx');
set_param(utBlk, 'instance', '0');
```

---

## 10. Troubleshooting

| Symptom | Most likely root cause | Fix |
|---|---|---|
| `instance` = `"No instances configured"` | IPCF not declared in S32CT | Add IPCF instance in Peripherals -> IPCF in S32CT |
| Rx subsystem never triggered | ISR block missing or `irqHandlers` sentinel | Add `Hardware_Interrupt_Handler` with `irqGroup=Ipcf`; enable interrupt in S32CT |
| `ipc_shm_tx` fails at runtime | `ipc_shm_init_instance` not called | Add board-init entry for `ipc_shm_init_instance` |
| Data corruption between cores | Managed buffer not acquired before writing | Call `ipc_shm_acquire_buf` before writing to the buffer |
| Build error: `ipc_shm.h: No such file` | RTD IPCF component not in include path | Confirm IPCF component is enabled in S32CT; regenerate config |

---

## 11. Board-Specific Considerations

- **S32K3 (multicore variants, e.g. S32K358):** IPCF connects the Cortex-M7
  application core to the Cortex-M33 safety core via shared SRAM. Instance 0
  is typically M7-to-M33; instance 1 is M33-to-M7. `MaskType = s32k3_ipcf`.
  Verified live on S32K3 (R2026a).
- **Single-core S32K3 variants:** IPCF not available; `instance` enum will be
  empty. Confirm device selection in Peripherals.

---

## 12. Guardrails (IPCF-specific)

Generic block rules (no stubs, no invented names, interrupts only via the
ISR-handler block, `api_func` first, never set `text`) are in
[`../SKILL.md`](../SKILL.md); only IPCF-specific rules follow.

- **Run `ipc_shm_init_instance` before any `ipc_shm_tx`.** A missing init
  causes silent data corruption in shared memory.
- **Acquire a managed buffer with `ipc_shm_acquire_buf` before writing it.**
  The buffer is owned by the driver until acquired.
- **Release Rx buffers with `ipc_shm_release_buf` in the Rx ISR subsystem.**
  This returns them to the driver pool.
- **Give the receiver a `Hardware_Interrupt_Handler` block.** Polling is
  possible but increases latency; use it only when polling is required.
