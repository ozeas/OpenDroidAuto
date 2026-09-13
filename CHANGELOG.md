# Changelog

Fork do OpenDroidAuto para a central **Honda HR-V EXL 2018 (Honda Connect, Android 4.0.4 / API 15, armeabi-v7a)**.
Versionamento por branches de release (`release/vN`).

## v1 — 2026-09-13

Primeira versão estável validada em campo. Base: upstream `MaKi983/OpenDroidAuto` (`657a33b`).

### Chamadas telefônicas (objetivo principal)
- A ligação é entregue à **central Honda (HFP nativo)**: o AA anuncia `HFP`/`A2DP` e a central assume a chamada.
- A sessão **não é mais encerrada** por erro de canal durante a chamada: o `onError` dos services do
  aasdk (áudio, input, sensor, bluetooth, vídeo, status) passou de **fatal para não-fatal** (apenas log).
- `SpeechAudioOutput` em `STREAM_MUSIC` — TTS/navegação não conflitam mais com a chamada real.
- Orçamento de reconexão é resetado após 30 s de sessão estável.
- Durante a chamada o AA **apenas minimiza** e retorna pela ação do usuário (toque no ícone/`AppBadge`).

### Estabilidade da conexão USB
- Reconexão automática limitada (backoff exponencial, máx. 3 tentativas) em erros transitórios;
  teardown da entidade **sem** derrubar o serviço.
- Tratamento de `USB_DEVICE_DETACHED` para encerramento limpo.
- Pinger tolerante (5 s → 10 s) e timeout de RX do USB (0 → 15 s) para detectar link morto.
- Parada de áudio não-bloqueante (fila com poll + join limitado) para não travar o keepalive.

### Áudio
- Tipos de stream corretos por canal (`AudioTrack`/`AudioManager`): mídia, fala (TTS) e sistema.
- Fila de reprodução limitada (descarta o buffer mais antigo) → latência constante.

### GPS
- Encaminha o GPS da central para o telefone via canal de sensores (posição real no Maps/Waze).

### Volante
- Comandos de mídia (próxima/anterior) e volume pela Honda AIDL (`SteeringMenuService` / `ModeMgr`).
- Fallback de códigos `MODE_KEY_CMD_STRG_*` → `KEYCODE_STRG_*`.

### Performance
- `AudioCodec`: fila limitada; `running` marcado antes de iniciar a thread; `interrupt()` + join limitado no stop.
- `NativeVideoOutput`: timeouts de dequeue (10 ms saída / 100 ms entrada) eliminam busy-loop de 100% de CPU.
- `HondaConnectManager`: evita re-registrar o callback do ModeMgr a cada `onResume` (vazamento) e não
  faz `Thread.sleep` na UI thread no handshake de áudio.

### Logs / diagnóstico
- `ODALog` captura as tags `ODA/*` e cria automaticamente o diretório de log no pendrive.

### Build / documentação
- `BUILD_LINUX.md` (build local sem `sudo`) e `BUILD_MAC.md`.

### Validação de campo (2026-09-13)
- Sessão contínua de ~5 min, sem ANR/crash.
- 3 chamadas (recebida/originada) roteadas para a central; AA minimizado e restaurado pelo ícone.
- Sem `USB OPEN DEVICE` / `AndroidAutoQuitOnError` durante o uso.
- `AudioCodec` encerrando limpo (`thread joined` / `queue empty`); vídeo contínuo.
