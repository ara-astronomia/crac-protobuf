# Deduplicazione del contratto scheduler (opzione A)

Branch di lavoro: `review-fix/protobuf-37`.
Obiettivo: eliminare le duplicazioni tra `scheduler.proto` e i contratti di
dominio esistenti, riusando i messaggi di richiesta già definiti per
componente invece di ridefinire enum aggregati.

## Problema

`Command.Action` (scheduler.proto) ridefinisce azioni già presenti in
`TelescopeAction`, `RoofAction`, `ButtonAction`+`ButtonType`,
`CurtainsAction`, `CoverMirrorAction`, con nomi divergenti (PARK vs
PARK_POSITION, ROOF_OPEN vs OPEN, MIRROR_OPEN vs OPEN_COVER_MIRROR).
`Wait.Condition` ripete parte degli enum di stato. Due vocabolari destinati
a divergere, e una mappa di traduzione da mantenere a mano in crac-server.

## Proposta: `oneof` dei messaggi di richiesta esistenti

`Step.command` non porta più un enum aggregato, ma il messaggio di richiesta
del dispositivo bersaglio, riusato com'è:

```proto
message DeviceCommand {
  oneof target {
    TelescopeRequest telescope = 1;      // CONNECT, DISCONNECT, PARK_POSITION, FLAT_POSITION (+autolight)
    RoofRequest roof = 2;                // OPEN, CLOSE
    ButtonRequest button = 3;            // ButtonType x TURN_ON/TURN_OFF (TELE_SWITCH, CCD_SWITCH, FLAT_LIGHT, DOME_LIGHT)
    CurtainsRequest curtains = 4;        // ENABLE, DISABLE, CALIBRATE_CURTAINS
    CoverMirrorRequest cover_mirror = 5; // OPEN_COVER_MIRROR, CLOSE_COVER_MIRROR
    IndigoAgentCommand indigo_agent = 6; // nuovo, vedi sotto
  }
}
```

L'unica azione senza un messaggio esistente è la connessione degli agent
INDIGO (mount/camera/filterwheel/focuser/guide_camera/guider): serve un
messaggio nuovo minimo, non un enum di 12 valori:

```proto
message IndigoAgentCommand {
  enum Device {
    INDIGO_AGENT_DEVICE_UNSPECIFIED = 0;
    MOUNT = 1;
    CAMERA = 2;
    FILTERWHEEL = 3;
    FOCUSER = 4;
    GUIDE_CAMERA = 5;
    GUIDER = 6;
  }
  Device device = 1;
  bool connect = 2; // true = connect, false = disconnect
}
```

## Perimetro di questa fase

- **In scope**: deduplicazione delle **azioni** (`Command.Action`).
- **Fuori scope per ora**: `Wait.Condition`. Le condition sono predicati di
  attesa (SAFE_POSITION, INDIGO_AVAILABLE, AIN_FINISHED, MANUAL), non stati
  device: non sono riusabili direttamente da `TelescopeStatus`/`RoofStatus`.
  Vanno trattate in una fase separata, non mescolate a questa.

## Stato di avanzamento

- [x] **crac-protobuf**: `Step.command` ora è `DeviceCommand` con `oneof target`
  (telescope/roof/button/curtains/cover_mirror/indigo_agent); `Command.Action`
  eliminato; aggiunto `IndigoAgentCommand`. Gencode rigenerato e verificato
  (compila, oneof funzionanti, messaggi riusati dai loro moduli).
- [x] **crac-server**: propagazione fatta (`review-fix/server-167`, commit
  `25c5f21`): validate per target, dispatch `WhichOneof("target")`, devices e
  agents riscritti, test con builder per-dispositivo. 704 test OK.
- [x] **crac-cloud**: propagazione fatta (`review-fix/cloud-67`, commit
  `82300a3`): kind `<target>:<action>` generati da una tabella per-dispositivo,
  macro alla versione 1, enum-sync riscritto. 150 pytest + 149 JS OK.

## Impatti da propagare (non ancora fatti)

- **crac-protobuf**: riscrivere `Step`/`Command` in `interfaces/scheduler.proto`,
  rigenerare il gencode, aggiornare i commenti di contratto.
- **crac-server**: `engine.validate` e `Engine._command` (dispatch per
  `WhichOneof("target")` invece che per `Command.Action`), `devices.issue` /
  `devices.confirmed` (oggi indicizzati da `Command.Action`), `agents.ACTIONS`
  (oggi derivata dai nomi `INDIGO_*`), test conseguenti.
- **crac-cloud**: `scheduler-plan.js` (le chiavi `commands` oggi sono i nomi
  dell'enum aggregato: diventano una struttura per dispositivo),
  `quick_actions.js` (i preset openPlan/closePlan), `scheduler_cloud.py`,
  `test_scheduler_enum_sync.py`.
- **Compatibilità**: cambia il wire format di `Step.command`. Le bozze salvate
  nel localStorage del frontend e le macro JSON esportate vanno migrate o
  invalidata la versione del formato.

## Nota di coordinamento

Il contratto è consumato dalle PR di Raniero (crac-server#167,
crac-cloud#67): prima di riversare questa modifica sulle sue PR va concordato
con lui, perché cambia il formato delle sequenze e delle macro salvate.

## Contract notes (moved here from the proto comments)

The proto keeps only the comments that state constraints the code does not
show. The full contract lives here.

### Status codes per RPC

- **Validate**: OK always; plan problems are reported in `Validation.errors`.
- **Start**: `INVALID_ARGUMENT` (invalid plan or request_id),
  `FAILED_PRECONDITION` (concurrent run, interlock not satisfied, quick_action
  not allowed).
- **Control**: `FAILED_PRECONDITION` (run not active or transition not allowed).
- **SaveDevices**: `INVALID_ARGUMENT` (invalid selection), `FAILED_PRECONDITION`
  (run active, revision changed, INDIGO offline, write failure).
- **GetDevices/Current**: OK always; `DeviceCatalog.online` reports INDIGO
  reachability.

### Idempotency (StartRequest.request_id)

A retry with the same key and the same plan returns the original Run instead
of executing again; the same key with a different plan is rejected. Retention
is persistent on `scheduler_history.json` (atomic write, TTL 24h, max 128
entries, FIFO eviction): after a restart the retry still returns the original
run; after eviction or TTL expiry the same key executes the plan again.

### Run.step_fraction

Range [0,1]. Reset to absent at the start of every step and set to 1 on
completion. Absent during commands (indeterminate progress). For timed waits
(delay_seconds/until_unix_ms) it is the fraction of elapsed time, not
confirmed hardware progress. For Ain sequences it is the progress reported by
INDIGO.

### Wait semantics

Conditions are evaluated in a loop inside the engine wait: `True` satisfies
the wait, `False` means «not yet», `None` (unknown telemetry) never matches
and never fails the wait; on timeout the run pauses and Resume retries the
same wait. `require_transition=true` is edge-triggered: the condition must be
observed false and then true during the wait; the default false is
level-triggered, so the first `True` satisfies the wait.

## Wait.Condition vs device status enums (D4 analysis)

`Wait.Condition` looks like a copy of the device status enums but it is not:
conditions are observatory-level predicates, not device states. Verified on
`crac_server/scheduler/devices.py` `condition()`:

| Condition | What it actually checks |
|---|---|
| PARKED | status PARKED **and** `_safe()` **and** `park_ready()`; not `TelescopeStatus.PARKED` alone |
| FLAT_POSITION | status FLATTER and speed in (TRACKING, NOT_TRACKING) |
| SAFE_POSITION | fresh telemetry, alt <= max_alt, speed NOT_TRACKING, no movement_failed |
| CONNECTED | mount polling and readable telemetry |
| INDIGO_AVAILABLE / INDIGO_DISCONNECTED | INDIGO bus connection state, not a device |
| CURTAINS_DOWN | both curtain sides, None when one is in error |
| ROOF_OPENED / ROOF_CLOSED | roof status with error/moving states mapped to None |
| MIRROR_OPENED / MIRROR_CLOSED | requires TELE_SWITCH on, None on mirror error |
| TRACKING / UNTRACKED | mount speed |
| MANUAL / AIN_FINISHED | human confirmation / INDIGO sequence: no status counterpart |

`TelescopeStatus.PARKED` itself is already a server-side computation, not raw
mount telemetry: `_retrieve_status()` in `component/telescope/telescope.py`
assigns it when the altaz coordinates fall inside park_alt/park_az +/-2°.

### Why the two PARKED must not be merged

Fusing `_safe()` and `park_ready()` into `TelescopeStatus.PARKED` was considered
and rejected:

1. The status would become unstable: it is today a pure function of the
   coordinates, while `_safe()` depends on telemetry age, speed and
   movement_failed. A status that flickers misleads every consumer.
2. On mounts without tracking-off capability `queue_park()` parks with
   tracking on (documented in `component/telescope/telescope.py`), while
   `_safe()` requires SPEED_NOT_TRACKING: PARKED would become unreachable.
3. `park_ready()` is driver-dependent (INDIGO `MOUNT_PARK` property for the
   indigo driver, hardcoded True for the simulator): the component status must
   stay driver-independent.
4. Consumers rely on the current meaning: `roof_handler.py` closes the roof
   manually on `status <= SECURE`, `emergency_closure.py` uses the range
   PARKED..NORTHWEST, `_readable()` validates telemetry with
   `PARKED <= status < LOST`, the converter colors the buttons on it.

### Why condition instability is acceptable

A condition is consumed only inside the engine wait loop, which polls it and
handles three values (True/False/None) with timeout and pause. Telemetry going
stale during a wait makes the condition return None, so the wait keeps waiting
instead of proceeding on old data: the conservative behavior is wanted. The
same flicker inside a status would drive contradictory decisions in
`roof_handler`, `emergency_closure` and the UI. Level-triggered conditions
(default) satisfy the wait at the first True, so the wait does not chase an
oscillating signal.

### Decision

Keep `Wait.Condition` as its own vocabulary of observatory predicates.
Document the correspondence and the differences here (not in the proto). If a
rename ever makes the intent clearer, it is a wire-format change to coordinate
with the consumers. Reusing the device status enums directly is rejected
(correspondence is not 1:1); free predicate composition (allOf/anyOf trees in
the plan) is rejected too: too large a validation surface for a remote
observatory.
