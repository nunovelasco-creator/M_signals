# M_signals

<!-- M-DOCS:BEGIN -->
## Estado atual / Current status

> Secção gerada automaticamente a partir do código, releases e catálogo. Não implica validação física no MGU. As secções descritivas abaixo mantêm o histórico do projeto.

- **Última alteração na main:** [197f3f8f](https://github.com/nunovelasco-creator/M_signals/commit/197f3f8f3674b440e7ea28c93e37b48639ece613) — 2026-12-17
- **Código e histórico:** [Commits](https://github.com/nunovelasco-creator/M_signals/commits/main) · [Releases](https://github.com/nunovelasco-creator/M_signals/releases) · [Testes / Actions](https://github.com/nunovelasco-creator/M_signals/actions)
- **Base upstream registada:** [24afb646](https://github.com/cauliflowermossgrape/idrive7-apps/commit/24afb6465027f4b4cb342251ae7ae306c8643086)

### Versões no código / Source versions

| Componente | Versão | Fonte |
|---|---|---|
| M&#95;signals | 1.2.21 | [Manifesto](https://github.com/nunovelasco-creator/M_signals/blob/main/apps/live_data/app.json) |

### Publicações recentes / Recent releases

Ainda não há releases versionadas publicadas neste repositório.
- [Consultar versões efetivamente disponíveis na M_STORE](https://github.com/nunovelasco-creator/M_STORE#estado-atual--current-status)

### Histórico recente / Recent changes

- [197f3f8f](https://github.com/nunovelasco-creator/M_signals/commit/197f3f8f3674b440e7ea28c93e37b48639ece613) · 2026-12-17 — docs: mirror original application documentation
- [488170c3](https://github.com/nunovelasco-creator/M_signals/commit/488170c33fcb5b1a86ee400f6124853a8a5ea0e4) · 2026-12-17 — Import pinned Live Data 1.2.20 as M&#95;signals 1.2.21 with protected branding and upstream CI
- [57acdd60](https://github.com/nunovelasco-creator/M_signals/commit/57acdd6009bea087eba90b7f3f037ee1d1ecfe94) · 2026-12-17 — Update README.md
- [86eb7582](https://github.com/nunovelasco-creator/M_signals/commit/86eb7582938f8b26d92b5f8218430f33ef726de5) · 2026-12-17 — Initial commit

<!-- M-DOCS:END -->

<!-- M-UPSTREAM-DOCS:BEGIN -->
## M_signals — adaptação do projeto original

**Origem:** [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) · [base aceite 24afb6465027](https://github.com/cauliflowermossgrape/idrive7-apps/commit/24afb6465027f4b4cb342251ae7ae306c8643086)

**Alterações específicas da nossa aplicação:** Nome e ícone próprios. Margem transparente para o foco nativo; layout, lógica e funções originais preservados.

**Instalação da versão M:** [M_STORE](https://github.com/nunovelasco-creator/M_STORE#estado-atual--current-status). Não instalar simultaneamente a versão original com o mesmo ID.

### Descrição e imagens do autor original

> As imagens e instruções originais documentam o upstream; não são garantia de que o layout M ou a validação física sejam idênticos.

- **Live Data** — Live values from the car and its control units, and nothing but reading. **Gauges:** screens of your own made of dials, sport-display bars and big numbers (with the last 5 minutes as a trace); tap a gauge to choose its value from the car signals, the trip computer or the engine unit; one screen can be the home-screen widget. **Trips:** a trip computer that counts every drive in the background: distance, fuel, consumption and cost per trip, the last 5 trips, today, 7 / 30 days. **Signals:** what the car sends the head unit on its own (SOME/IP, nothing asked). **Engine:** the engine unit's values worth a look in groups (oil pressure and level, rail pressures, boost, ignition and knock per cylinder, VANOS, injector corrections, spark plug and particulate filter wear ...), decoding built in for the B58 / B48 / B38 (DME8FF_R), and every cylinder's misfires on one gauge. Units of your choice: °C / °F, bar / psi / kPa, Nm / lb-ft, kW / hp / PS, km / miles, litres / gallons (mpg), lambda or AFR. **Units:** every control unit's identification and, with a catalog made from the public SGBD reference (`kit/tools/sgbd_catalog.py`, not in git), every identifier its type lists. Its diagnostic link refuses everything but UDS `22` and OBD-II `01` / `09` before it reaches the car. Details: [apps/live_data/README.md](apps/live_data/README.md).

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data.png)

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data_dial.png)

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data_signals.png)

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data_engine.png)

![Original live_data screenshot](https://raw.githubusercontent.com/cauliflowermossgrape/idrive7-apps/24afb6465027f4b4cb342251ae7ae306c8643086/docs/screens/live_data_trips.png)

[Documentação e instruções originais completas](docs/upstream/README.md) · [Licença original](docs/upstream/LICENSE.original)
[Manual do projeto original e galeria completa](docs/upstream/PROJECT-README.md)

<!-- M-UPSTREAM-DOCS:END -->

![M_signals](apps/live_data/icon.png)

Adaptação M_STORE da aplicação Live Data para BMW MGU iDrive 7. Leitura de sinais e diagnóstico exclusivamente de leitura, instrumentos personalizáveis, computador de bordo e widget original.

**Alterações locais:** nome M_signals, ícone próprio com margem transparente para o foco nativo, nome do widget e incremento de versão. Código e dados originais preservados. ID técnico `live_data` mantido; não instalar em simultâneo com a aplicação original.

**Origem:** [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps) · [commit 24afb6465027](https://github.com/cauliflowermossgrape/idrive7-apps/commit/24afb6465027f4b4cb342251ae7ae306c8643086) · [documentação original](https://github.com/cauliflowermossgrape/idrive7-apps/blob/24afb6465027f4b4cb342251ae7ae306c8643086/apps/live_data/README.md).

**Instalação:** [M_STORE](https://github.com/nunovelasco-creator/M_STORE). A disponibilização depende dos testes e validação do pacote; validação física no MGU ainda pendente.

Licença MIT original preservada. Créditos ao autor e contribuidores do projeto upstream.
