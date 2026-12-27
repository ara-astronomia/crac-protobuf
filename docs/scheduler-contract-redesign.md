# Deduplicazione del contratto scheduler (opzione A)

Branch di lavoro: `review-fix/enum-dedup` (da `review-fix/protobuf-37`).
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
  **Attenzione**: i consumer non sono ancora propagati, quindi questo branch
  non è allineato a crac-server/crac-cloud finché non si completa la lista sotto.
- [ ] **crac-server**: propagazione (vedi sotto).
- [ ] **crac-cloud**: propagazione (vedi sotto).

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
