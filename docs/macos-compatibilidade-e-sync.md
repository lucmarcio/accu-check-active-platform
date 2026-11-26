# Compatibilidade com macOS/Linux e correção do sync USB

Data: 2026-11-26. Contexto: o dashboard Flask foi escrito para Windows e quebrava
no macOS (Darwin) sem carregar o aparelho Accu-Chek Active (VID `0x173A`, PID `0x21CC`).

## Sintomas e causas raiz

### 1. `GET /api/status` → 500 (`ModuleNotFoundError: winreg`)

- **Causa:** `check_windows_pnp_status()` fazia `import winreg` incondicional no topo
  da função. `winreg` só existe no Windows, então a função quebrava antes de tentar o USB.
- **Correção** (`accu_service.py`):
  - `accu_service.py:23` — constante `IS_WINDOWS = sys.platform == "win32"`.
  - `accu_service.py:34-54` — a detecção via libusb roda primeiro, em qualquer SO, e
    guarda o erro em `libusb_error` em vez de engoli-lo.
  - `accu_service.py:58-73` — fora do Windows não há Registro nem etapa de driver:
    aparelho achado → `OK`; não achado → `NOT_CONNECTED`; libusb falhou → `ERROR` com a
    mensagem real.
  - `import winreg` agora só ocorre depois desse desvio, no caminho exclusivo do Windows.
- **Zadig:** `launch_zadig_installer()` (`accu_service.py:143`, guarda em `:147`) devolve
  erro claro fora do Windows, em vez de tentar abrir PowerShell e um `.exe`.

### 2. `POST /api/sync` → "cannot import name 'release' from 'src.association'"

- **Causa:** `read_device_records()` foi escrita contra uma API que **não existe** em
  `core/`. Nomes inexistentes: `get_device_info`, `read_segment_entries`, `parse_entries`,
  `dev_info.seg_instance`, `dev_info.model_number`. E `release` está em `src.transfer`,
  não em `src.association`.
- **API real** (`core/src`): `associate(dev, deadline)` → `Session`;
  `read_records(session)` → `list[GlucoseRecord]`; `release(session)`. O fluxo de
  referência é `cmd_dump` em `core/src/cli.py:138-160`.
- **Correção:** `accu_service.py:171-250` reescrito para
  `Device.open → associate(deadline) → read_records → release (em finally)`.
  - `deadline = time.monotonic() + wait_seconds` (`:208-209`): o aparelho **inicia** a
    associação, então a espera pelo pairing request é limitada.
  - `session.info.device_time` já é `str` (o código antigo chamava `.isoformat()`).
  - Registros usam `r.value_mgdl` e `r.out_of_range` (opcional); o formato de saída
    continua `mg_dL` / `mmol_L`, que é o que `/api/data` e a interface consomem.
  - `import time` movido para o topo (`accu_service.py:12`); `ProtocolError` não é mais
    importado (sem uso).

### 3. Grid em ordem de data decrescente

- `templates/index.html`: `sortColumn` padrão = `'timestamp'` (`:1532`), `<option
  value="date_desc" selected>` (`:1173`), cabeçalho `th_timestamp` com `active-sort` e ▼
  (`:1200`). As demais ordenações continuam funcionando.
- `templates/report.html`: a tabela usa `tableRows` ordenado por `epoch` decrescente
  (`:559-562`). O **gráfico de linha continua cronológico crescente** de propósito.
- O gráfico do dashboard (`index.html`, ~`:1906`) ainda ordena por `index`; não foi alterado.

## Decisões

- A camada `core/src/device.py` já era multiplataforma (pyusb + libusb-package);
  nenhuma mudança necessária nela.
- No macOS/Linux **não existe instalação de driver**: libusb acessa o aparelho direto.
  Falha de leitura ali tende a ser permissão USB ou aparelho fora da tela "PC".
- O nome `check_windows_pnp_status` foi mantido (renomear exigiria mexer em `server.py:25`).

## Armadilhas

- **Flask com `debug=False` cacheia templates:** editar `templates/*.html` exige
  reiniciar o servidor.
- **`pkill -f "python server.py"` não mata o servidor:** o processo aparece como
  `Python server.py` (P maiúsculo, via Python.app) e o `pkill` diferencia maiúsculas.
  O novo servidor falha com "Address already in use" e a página continua antiga. Use
  `lsof -nP -iTCP:5050 -sTCP:LISTEN` e `kill <PID>`.
- **Privacidade:** `data/last_sync.json` guarda leituras reais e o serial do aparelho. Está
  no `.gitignore` (`.gitignore:32`); só `data/.gitkeep` é versionado. Não copie a pasta
  `data/` ao publicar o projeto.
- `zadig-2.9.exe` e `zadig.ini` estão versionados e só servem no Windows.

## Como verificar

```bash
# 1. Status sem Registro do Windows (esperado: HTTP 200, status OK com aparelho ligado)
.venv/bin/python server.py &
curl -s -w "\nHTTP %{http_code}\n" http://127.0.0.1:5050/api/status

# 2. Sync (aparelho na tela "PC"; retorna count e records; grava data/last_sync.json)
curl -s -X POST "http://127.0.0.1:5050/api/sync?timeout=10000&wait=20"

# 3. Resumo sem despejar dados de saúde
curl -s http://127.0.0.1:5050/api/data | .venv/bin/python -c \
  "import sys,json; d=json.load(sys.stdin); print(d['count'], d['is_synthetic'], d['analytics']['tir_percentages'])"
```

Resultado observado em 2026-11-26: 500 leituras reais (modelo 2102), período
2025-07-06 → 2026-11-26.
