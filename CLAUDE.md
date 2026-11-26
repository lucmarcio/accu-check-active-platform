# CLAUDE.md

Dashboard web local (Flask) para ler e analisar o glicosímetro **Roche Accu-Chek Active**
(USB PHDC, ISO/IEEE 11073-20601, VID `0x173A` / PID `0x21CC`). Tudo roda offline na máquina
do usuário. A UI e o README estão em inglês; o `core/` e os docs internos, em português.

## Regras invioláveis (segurança médica)

1. **Somente leitura.** Nunca enviar `SET_TIME` (`0C 17`), `ABORT` (`E6 00`), nem qualquer
   comando de escrita, calibração, reset ou firmware. Byte ambíguo que sugira escrita → parar e perguntar.
2. APDUs permitidos: `E2`/`E3` (associação), `E4`/`E5` (release), `E7 00` com `01 03` (GET),
   `01 07` + `0C 0D`/`0C 1C` (GET_INFO/TRIG_XFER) e `02 01` (ACKs). Detalhes do protocolo em `core/AGENTS.md` §4–5.
3. **Dados de saúde nunca vão para o git ou para a conversa.** `data/last_sync.json` (leituras reais +
   serial do aparelho) está no `.gitignore`. Resuma via `/api/data`; não imprima registros. O mesmo vale
   para `core/docs/captures/`.

## Comandos

```bash
# Servidor (porta 5050, 127.0.0.1, debug=False)
.venv/bin/python server.py

# Testes do core (146; sem hardware). Rodar de dentro de core/ — os imports são `src.*`
cd core && ../.venv/bin/python -m pytest tests/ -q
# alternativa da raiz: PYTHONPATH=core .venv/bin/python -m pytest core/tests

# Lint do core (ruff não está no .venv; instalar com `pip install ruff` antes)
cd core && ruff check src tests

# CLI do core (precisa do aparelho na tela "PC"): probe | info | dump | show | report
cd core && ../.venv/bin/python -m src.cli --verbose dump --out /tmp/data.json
```

Não há testes para `accu_service.py` nem `server.py`; validar com `curl` (ver "Verificação").

## Arquitetura

```
server.py            Flask: rotas HTTP finas, só delega para accu_service
accu_service.py      Ponte web ↔ core: status USB, sync, persistência, analytics clínicos
core/src/            Engine do protocolo (independente do Flask; tem CLI própria)
  device.py            ÚNICO módulo que importa pyusb (isolado p/ mock nos testes)
  association.py       handshake PHDC (passos 1–9) → Session
  transfer.py          read_records (10–12) e release (13–14)
  phdc.py / parser.py  encode/decode puros (sem I/O) → GlucoseRecord
templates/index.html Dashboard (JS+CSS inline, Chart.js, i18n em objeto `i18n`)
templates/report.html Relatório imprimível; busca /api/data por fetch
data/last_sync.json  Última leitura real (ignorado pelo git); sem ele cai em core/examples/data_sintetico.json
```

Fluxo de leitura: UI `POST /api/sync` → `accu_service.read_device_records()` →
`Device.open → associate(deadline) → read_records → release (finally)` → grava `last_sync.json`.
Fluxo de exibição: UI `GET /api/data` → `get_current_data()` (+ `offset_years`) →
`compute_clinical_analytics()` (TIR 5 faixas, GMI, SD, CV, slots do dia) → JSON.

Rotas: `/api/status`, `/api/sync`, `/api/data`, `/api/load-sample`, `/api/export-csv`,
`/api/install-driver` (Zadig, só Windows), `/` e `/report`.

## Convenções e contratos

- `accu_service.py` insere `core/` em `sys.path` e importa `src.*`. O nome `src` é genérico: não criar
  outro pacote `src` na raiz.
- **Formato dos registros na web é `mg_dL` / `mmol_L`**; o `core` e o JSON sintético usam `mg/dL` / `mmol/L`
  (`GlucoseRecord.to_dict`). `get_current_data` normaliza só o caso sintético; ao mexer nos dois lados, manter o mapeamento.
- `session.info.device_time` já é `str` (ISO), não `datetime`.
- `core/` segue: type hints, docstrings em português, `phdc.py`/`parser.py`/`analysis.py` sem I/O,
  `charts.py` só devolve SVG, `device.py` único com pyusb. Python **>= 3.12** (usa sintaxe PEP 695).
- O aparelho **inicia** a associação e reenvia `E2 00` ~1 s; por isso `associate` recebe `deadline`.
  Matar a sessão no meio do handshake derruba o aparelho do bus (precisa replugar).

## Plataformas

- **Windows:** `winreg` + Zadig/WinUSB (`zadig-2.9.exe`, `zadig.ini`, `start_server.bat`).
- **macOS/Linux:** sem etapa de driver, libusb direto; `IS_WINDOWS` (`accu_service.py:23`) desvia o
  caminho do Registro. Linux precisa da regra udev `core/udev/99-accuchek.rules`.
- Detalhes e histórico em `docs/macos-compatibilidade-e-sync.md`.

## Armadilhas

- **Reiniciar o servidor após editar `templates/*.html`** (Flask `debug=False` cacheia).
- `pkill -f "python server.py"` **não** mata o servidor (processo se chama `Python server.py`).
  Use `lsof -nP -iTCP:5050 -sTCP:LISTEN` + `kill <PID>`.
- O relógio do aparelho pode estar desajustado; `?offset_years=` em `/api/data` corrige só na exibição
  (não grava nada no aparelho; `SET_TIME` é proibido).
- Os grids (dashboard e report) ordenam por data decrescente por padrão; o gráfico de linha do report
  fica cronológico crescente de propósito, e o gráfico do dashboard ainda ordena por `index`.

## Verificação

```bash
curl -s -w "\nHTTP %{http_code}\n" http://127.0.0.1:5050/api/status        # 200, status OK com aparelho
curl -s -X POST "http://127.0.0.1:5050/api/sync?timeout=10000&wait=20"       # aparelho na tela "PC"
curl -s http://127.0.0.1:5050/api/data | .venv/bin/python -c \
  "import sys,json; d=json.load(sys.stdin); print(d['count'], d['is_synthetic'], d['analytics']['tir_percentages'])"
```

## Pontos de atenção da análise (dívida conhecida, não corrigida)

- **Documentação desatualizada:** `README.md` diz Python 3.10+ e plataformas Windows/Linux, mas o `core` exige
  3.12+ e macOS agora funciona. `core/AGENTS.md` descreve a máquina de outro ambiente (Linux, usuário `henrique`, sudo).
- **Nome enganoso:** `check_windows_pnp_status()` roda em qualquer SO (renomear exige mexer em `server.py:25`).
- **Sem cobertura de teste** na camada web (`accu_service.py`, `server.py`) e sem teste do frontend.
- **Resquícios de árabe:** `index.html` ainda tem ~9 referências a `'ar'`/`isAr` apesar do commit que padronizou em inglês.
- **Duas fontes de verdade para as faixas clínicas:** limites 54/250 estão repetidos em `server.py` (rota
  `/api/data` e export CSV, ~`:38-39` e `:91-97`), em `accu_service.py` (defaults) e nos dois templates;
  `core/src/analysis.py` (`time_in_range`, `analyze`) tem implementação própria de TIR/GMI/CV que o
  `server.py` **não usa** (a web calcula em `accu_service.compute_clinical_analytics`).
- `zadig-2.9.exe` (binário de terceiros) está versionado na raiz; só serve no Windows.
- Sem gestão de dependências para dev: `ruff` e `pytest` não estão garantidos no `.venv`; `requirements.txt` da raiz
  mistura runtime e teste.
