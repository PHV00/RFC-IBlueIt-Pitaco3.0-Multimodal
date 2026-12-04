# Auditoria de implementação — RFC v1.5 / PITACO 3.0 / I Blue It (registro preliminar de 01/12/2026)

> **Status:** registro histórico da auditoria preliminar, preservado como subsídio à revisão da [RFC v1.6 integral](RFC_v1.6_revisao_implementacao.md). Não é a especificação vigente; suas classificações e recomendações não representam decisões de escopo aprovadas.
> **Data de corte:** 01/12/2026. Auditoria documental e de código das branches `main`, complementada por inspeção da situação da PR Unity #14.
> **Origem histórica imutável:** [RFC v1.5 original](RFC_v1.5_original.md). Mudanças nesta versão são documentais; nenhuma funcionalidade clínica é declarada validada.

## Controle de versão e premissas

| Item | Identificação |
|---|---|
| Documento de origem | `docs/rfc/RFC_v1.5_original.md` — 28/06/2026, versão 1.5 |
| Este documento | Versão candidata 1.6, alinhamento entre proposta, código e evidências |
| Linha do portfólio | IoT, com interseções com IA, dados e jogos sérios |
| Objetivo da extensão | Integrar PPG RED/IR ao PITACO, estimativas experimentais, visualização Unity e séries analíticas em API/web, sem alterar o núcleo respiratório |
| Base acadêmica | I Blue It / 123-SGR / Flow Psicofisiológico / DeepDDA; ver fontes da v1.5 |
| Limite essencial | SpO₂ **DEMO**, sem calibração ou validação clínica. Gate 01 não equivale à validação fisiológica. |

**Regra de interpretação:** "implementado no código", "testado em host", "documentado como executado em bancada", "integrado na main", "confirmado em produção" e "clinicamente validado" são afirmações distintas. Quando a evidência não comprova uma delas, registrar como parcial, proposto ou não verificado.

## 1. Problema, justificativa e escopo real

O sistema original de pesquisa da UDESC-LARVA, I Blue It, usa sinais respiratórios do PITACO e jogos sérios para apoio à reabilitação respiratória. A extensão avaliada incorpora o MAX30105 ao firmware ESP32-C3, publica dados ópticos, calcula BPM e SpO₂ demonstrativa na Unity, e amplia persistência e gráficos. A finalidade imediata é **observação e estudo técnico**, não emitir diagnóstico, prescrição, alarmes clínicos automáticos ou controlar terapia com base em um estimador não calibrado.

A RFC v1.5 formulou um sistema mais abrangente: limites individuais definidos por terapeuta, alertas, pausas, retomadas, decisões fisiológicas do DeepDDA, novas coleções e trilhas de auditoria. Esses itens continuam sendo **requisitos propostos**, salvo evidência específica de implementação. Esta atualização evita transformar a intenção em entrega declarada.

### Variantes e nomenclaturas

- **PITACO 2.4:** identificador presente no sketch canônico `frimeware2.4/`, no handshake `echo2.4p` e nos componentes Unity `Pitaco24`. Apesar do novo nome do repositório, a renomeação do firmware e do protocolo ainda não foi realizada.
- **PITACO 3.0:** nome da extensão, contratos `deviceName: "Pitaco 3.0"`, telas e repositórios renomeados. **Não inferir** que todos os binários/protocolos foram migrados para 3.0.
- **MAX30105 / ESP32-C3:** variante inscrita no firmware ativo da `main`. Documentos de prova de conceito e de E2E também mencionam MAX30102/Arduino; são configurações distintas e precisam de identificação física.
- **I Blue It 5.0:** base do jogo e do modelo ONNX. **I Blue It 6.0** na v1.5 é nome de proposta, não release clínica comprovada.

## 2. Arquitetura IoT observada

~~~mermaid
flowchart LR
  MPX["MPX5010DP (respiração)"] --> FW["PITACO ESP32-C3 / firmware 2.4"]
  PPG["MAX30105 (RED/IR)"] --> FW
  FW -->|"USB serial direto: pressão + JSONL óptico"| UNITY["I Blue It / Unity"]
  FW -.->|"USB/BLE de bancada (opcional)"| PY["Bridge e monitor Python"]
  UNITY -->|"HTTPS POST: integração em PR Unity #14 (draft)"| API["Azure Functions / Node"]
  API --> DB[("MongoDB Atlas")]
  DB --> API
  WEB["Health InfoCharts / React"] -->|"HTTPS GET"| API
~~~

O **caminho principal da Unity é USB/serial direto** e **não passa obrigatoriamente por Python**. A bridge USB/BLE existe para diagnóstico e outras modalidades; a existência de BLE no firmware não prova uso BLE pela Unity. A Unity no PC executa o papel de gateway de aplicação que comunica com a nuvem. As quatro camadas IoT são: sensores/firmware, transporte local + gateway, processamento e persistência remotos, aplicação web.

### Responsabilidades e fonte de verdade

| Camada | Fonte implementada | Achado / ressalva |
|---|---|---|
| Firmware | [PITACO-V3.0-FRIMEWARE](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE) — `frimeware2.4/` | MAX30105, MPX5010DP, amostras JSONL, contato, G1, BPM embarcado e BLE/OTA; nome interno 2.4 e limiares experimentais |
| Unity | [PITACO3.0-iblueit-psychophysiological-flow](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow) | Recepção USB, `PpgProcessingCoordinator`, BPM IR, SpO₂ DEMO, HUD e `OximetryDataBridge` na main; auditoria das regras distintas do modelo |
| Integração de gravação Unity | [PR Unity #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14) | **Aberta, draft, não mesclada** em 01/12/2026; não declarar o caminho de envio dessa PR como recurso da main |
| Backend | [PITACO3.0-iblueit-server-side](https://github.com/PHV00/PITACO3.0-iblueit-server-side) | `SendPlataformOverview`, contrato `Pitaco3Contract`, consultas e modelos compatíveis |
| Persistência | `shared/FlowDataDevice.js`, `shared/PlataformOverview.js`, `shared/PlaySession.js` | Séries PPG persistidas em `FlowDataDevice`; associação da etapa por `flowDataDevicesId` e `clientRunId`, **sem** coleção `sessionDeviceData` |
| Frontend | [PITACO3.0-iblueit-health-Infocharts](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts) | `SignalChart.jsx`, `services/api/pitaco3.js`, páginas de Resultados/Comparativos; legenda DEMO e consultas via API |

**Evidência histórica:** os documentos [Marco 04 backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md) e [frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md) registram testes/deploy e uma sessão de engenharia com HTTP 201. Não substituem execução atual em hardware identificado, nem resolvem a PR Unity ainda não integrada.

## 3. Interface e fluxo de dados implementados

O firmware emite linhas JSON por USB/serial e envia notificações BLE fragmentadas na characteristic PPG. O contrato observado usa dois tipos de evento:

~~~json
{"type":"sample","seq":123,"t_ms":45678,"ppg":{"red":12000,"ir":18000,"bpm":null,"bpm_valid":false},"mpx5010dp":{"pressure_pa":100.00,"valid":true},"sqi":{"g1":null,"reason":1,"contact":true}}
{"type":"g1","t_ms":50000,"window":4,"sqi":{"g1":true,"reason":0,"samples":125}}
~~~

**Apenas exemplos ilustrativos de formato, não logs reais.** G1 é avaliado em janelas; `g1=null` antes do resultado não equivale a PASS. No firmware, `reason=10` identifica amostra sem contato óptico. O campo de pressão embutido pode ser a última leitura disponível, não simultânea ao PPG.

O algoritmo G1 da main verifica quantidade mínima, médias, variação RED/IR, clipping e gaps. Limiares vistos em `gate_01_integrity.ino`: `G1_MIN_MEAN=5000`, `G1_MIN_RED_RANGE=350`, `G1_MIN_IR_RANGE=500`, `G1_MIN_SAMPLES=50` (provisórios, não parâmetros clínicos).

A Unity recebe a telemetria, exige contato e G1 fresco para publicar estimativas experimentais; o estimador `Spo2Estimator` explicita uso de curva **DEMO**. O contrato de observações de `DeepDDAAgent.CollectObservations` permanece com **16 observações legadas**; SpO₂ DEMO não é entrada adicional do ONNX. Integrações de bridge/Mixer e regras experimentais não provam re-treinamento do modelo nem autorização de alerta clínico.

No backend, a modelagem efetiva é, resumidamente:
- `PlataformOverview`: etapa, paciente, `clientRunId`, `flowDataDevicesId`, resultados e parâmetros legados;
- `FlowDataDevice.flowDataDevices[]`: `deviceName`, `flowData`, `bpmData`, `spo2Data`, `ppgRawData`, `schemaVersion`;
- `PlaySession`: essencialmente `pacientId` e `sessionNumber`.

As rotas preservam o modelo existente, validam arrays e formatos e oferecem consultas de histórico e resumo fisiológico **técnico**, não clínico. `GameToken` estabelece escopo por token; **não comprova autorização granular por paciente**.

## 4. Matriz RF da versão 1.5 versus implementação atual

Legendas: **Código** = rotina existente na `main`; **Parcial** = parte do requisito ou evidência insuficiente; **Proposta** = não localizada implementação integral; **Branch** = existe somente em PR não mesclada. Não considerar esta classificação um teste executado.

| RF | Estado em 01/12/2026 | Fundamento e diferença em relação à proposta |
|---|---|---|
| RF01 | Parcial | Sensor integrado ao firmware; regressão física completa do conjunto ainda necessária |
| RF02 | Parcial | Dados PPG enviados pelo firmware; nem todos os destinos futuros recebem a informação |
| RF03 | Código | `SerialControllerPitaco24` e `PpgProcessingCoordinator` recebem JSON serial |
| RF04 | Código experimental | Detecção de contato óptico no firmware e tratamento na Unity |
| RF05 | Parcial | Gate 01 implementado; G2–G4 e validação de qualidade fisiológica não concluídos |
| RF06 | Parcial | Estimadores bloqueiam entradas inadequadas; resultado SpO₂ continua DEMO |
| RF07 | Parcial | Monitoramento/visualização demonstrativa durante jogo, sem uso médico |
| RF08 | Proposta | Configuração terapêutica de limiar SpO₂ não demonstrada neste escopo |
| RF09 | Proposta | Comparação validada com limite personalizado não demonstrada |
| RF10 | Proposta | Alerta ao jogo por dessaturação real não validado |
| RF11 | Parcial | Diagnóstico de desconexão/status existe, mas alerta terapêutico completo não comprovado |
| RF12 | Proposta | Pausa automática por mau posicionamento não demonstrada |
| RF13 | Backend + branch | Série SpO₂ DEMO no contrato da API; captura/envio Unity da PR #14 ainda não mesclada |
| RF14 | Parcial | Resumo técnico contém mínimo de valores aceitos; não é campo persistido de sessão clínica |
| RF15 | Proposta | Eventos específicos de queda fisiológica não persistidos no modelo proposto |
| RF16 | Parcial | Diagnóstico de falhas G1/contato e logs; trilha permanente de eventos não fechada |
| RF17 | Proposta | Recomendação clínica de pausa não implementada com dados calibrados |
| RF18 | Proposta | Pausa automática por SpO₂ crítica não implementada/validada |
| RF19 | Proposta | Retomada autorizada por terapeuta após SpO₂ não demonstrada |
| RF20 | Código | HUD expõe estado/qualidade e medidas técnicas |
| RF21 | Parcial | HUD e gráficos web existem; integração de envio da execução atual depende da PR #14 |
| RF22 | Código técnico | Endpoint de resumo fisiológico (BPM e SpO₂ DEMO) sem finalidade clínica |
| RF23 | Parcial | Associação por `clientRunId`/`flowDataDevicesId` na API; Unity PR #14 pendente |
| RF24 | Código | API e frontend consultam histórico de etapas/medições |
| RF25 | Não atendido no sentido clínico | SpO₂ DEMO não entra como observação nova do ONNX; opt-ins de teste não são regra clínica |
| RF26 | Branch / não fechado | Captura local e pendências de envio descritas na PR #14, não incorporadas à main |
| RF27 | Proposta | Novo vetor de estado PPG/SpO₂ no modelo DeepDDA não implementado |
| RF28 | Parcial legado | DeepDDA adapta dificuldade com estado anterior; decisão baseada na nova SpO₂ não demonstrada |
| RF29 | Proposta | Recomendação de pausa da IA com biossinal clínico não implementada |
| RF30 | Proposta | Persistência por decisão de IA (observação/ação/recompensa/tempo) não localizada |
| RF31 | Parcial legado | Ações tradicionais do DeepDDA existem; adaptação nova baseada em PPG não fechada |
| RF32 | Proposta | Snapshots persistentes antes/depois de ações da IA não localizados |
| RF33 | Parcial legado | Recompensas no código do agente; trilha persistente por decisão proposta não implementada |
| RF34 | Proposta | Registro persistente do estado resultante por ação da IA não localizado |

**Conclusão da matriz:** a entrega demonstrada é um **monitoramento técnico e analítico experimental**, não o sistema completo de controle clínico e revisão de aprendizagem por reforço descrito como objetivo na v1.5. **Não alterar a semântica da RFC antiga**; atualizar promessas na candidata conforme os critérios reais de aceite.

## 5. RNF e regras de negócio — reinterpretação necessária

| Grupo original | Constatação | Ação documental/técnica |
|---|---|---|
| Compatibilidade, modularidade, interoperabilidade (RNF01–03, 16, 18, 21) | Módulos separados e contrato JSON; coexistência do legado expressa nos testes | Registrar variantes e evidência de regressão no dispositivo final |
| Latência, robustez, recuperação (RNF04–07, 20) | Há `seq`, `t_ms`, diagnósticos de fila; um ensaio não é garantia geral de latência | Definir orçamento de atraso e perda; verificar USB/BLE na configuração demonstrada |
| Segurança fisiológica e alertas (RNF05, 08–11) | Não sustentáveis com SpO₂ DEMO como gatilho clínico | Tratar como **futuro condicionado a calibração, avaliação técnica/ética e supervisão** |
| Rastreabilidade, integridade e persistência (RNF12–14, 19) | Dados por execução e séries preservadas; correlacionar binário, `clientRunId`, timestamps e versão | Completar rastreabilidade E2E e esquema de eventos antes de prometer auditoria clínica |
| Privacidade (RNF15) | API usa `GameToken` e guarda dados sensíveis; sem prova de autorização fina por paciente | Avaliar LGPD, exposição e controles de permissão com evidência |
| Testabilidade (RNF17) | Host/unitários/backend/frontend e CI existem em diferentes repositórios | Diferenciar testes simulados de execução com sensor real |

As regras de negócio da v1.5 que determinam parada automática, limites clínicos e autorização de retomada **não estão satisfeitas por uma interface DEMO**. O software não deve ser apresentado como monitor médico certificado.

## 6. Modelo de dados: projeto proposto versus modelo implantado

**Proposto na v1.5:** renomear `FLOW_DATA_DEVICE` para `SESSION_DEVICE_DATA`, unificar `DEVICE_SIGNAL`/`DEVICE_SAMPLE`, expandir `PLAY_SESSION` com alertas/pausas/limiares, criar `deepDdaModels`, `deepDdaDecisions`, `gameParameterSnapshots` e registrar decisões/recompensas.

**Código observado:** os modelos `FlowDataDevice`, `PlataformOverview` e `PlaySession` continuam vigentes; `FlowDataDevice` ganhou arrays PPG e `PlataformOverview` ganhou `clientRunId` com índice de idempotência. **Nenhuma das coleções novas propostas deve ser desenhada como já existente.** Antes de alterar MongoDB, justificar migração, compatibilidade legada, retenção e exclusão de dados.

## 7. Plano de validação da versão candidata

1. **Congelar identidades:** placa, sensor MAX30105/MAX30102 real, firmware gravado (hash/build), branch/commit Unity, backend e frontend, versão da API e data da sessão.
2. **Fechar ou rejeitar conscientemente a PR Unity #14:** executar smoke Editor, hardware, serial, POST e GET com `clientRunId` e paciente de teste; testar legado e reenvio 201/200/409. Não mesclar sem verificação.
3. **Verificar contrato E2E:** quantitativos e timestamps das quatro séries comparados entre JSON capturado, resposta API, Atlas e gráficos; monitorar valores ausentes e `queueLagMs`.
4. **Validar qualidade de software:** anexar resultados atuais de host, build ESP32-C3, Cppcheck, Clang-Tidy G1, Sonar dos recortes backend/frontend, CI/CD e análise de riscos. Um arquivo de configuração Sonar, isoladamente, não comprova Quality Gate aprovado.
5. **Construir evidência de observabilidade:** logs reais e anonimizados em sequência PITACO `sample/g1` → Unity `[PITACO-FW]`/`[PPG-DIAG]`/`[PITACO3-E2E]` → Azure `[PITACO3]` → consulta frontend; indicar `seq`, `t_ms`, horário, `clientRunId` e erros. Campos inexistentes em uma camada devem ser anotados, **não inventados**.
6. **Revalidar o mapa de requisitos:** para cada RF/RNF, apontar arquivos, commit, teste, artefato e estado; separar decisão clínica futura da entrega demonstrativa.
7. **Revisar documentação pública:** o portal central ainda cita nomes antigos de repositórios e rótulos PITACO 2.4. Reconciliar links após esta revisão, sem renomear protocolos/código como efeito colateral.

## 8. Conformidade com o Playbook IoT — situação preliminar

Base: [Playbook IoT](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-iot.md) e [Playbook geral](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-GERAL.md).

| Obrigatório | Estado observado | Pendência de comprovação |
|---|---|---|
| Arquitetura e requisitos fundamentados | **Parcial** | Arquitetura C4/camadas presente; reconciliar RFC v1.5, versão candidata e código |
| Sistema IoT funcional com internet | **Evidência por componentes e sessão registrada** | Reprodução com variantes e commits identificados; Unity PR #14 não está na main |
| Código e artefatos públicos | **Parcial** | Cinco repos consultáveis; revisar origem, links, versão real e dependências |
| Aplicação web | **Implementada / deploy documentado** | Comprovação atual de disponibilidade e autenticação sob teste |
| Wiki ou equivalente | **Documentação versionada equivalente** | Verificar aceite da banca e confirmar se a Wiki nativa contém páginas; `has_wiki=true` não prova conteúdo |
| CI/CD | **Workflows e deploys documentados** | Revalidar execução mais recente por commit |
| Análise estática e segurança | **Em evolução** | Firmware: pipeline Cppcheck + Clang-Tidy G1 em `main`; confirmar artefatos/resultado. Back/front: arquivos de escopo Sonar, comprovar execução e achados. Unity: escopo de análise ainda a evidenciar |
| Monitoramento ou observabilidade | **Parcial** | Telemetria e logs existem; fluxo correlacionado e consultabilidade/retenção ainda não comprovados |

**Não há meta numérica obrigatória de cobertura de testes para a linha IoT**; isso não dispensa testar rotinas críticas de firmware, comunicação e persistência.

## 9. Wiki, documentação e governança

Wiki é um conjunto de páginas interligadas para leitura e manutenção da documentação junto ao repositório. Este projeto **já tem um equivalente navegável**: `README.md`, `docs/README.md`, arquitetura, integração, execução, evidências, limitações, conformidade e arquivo RFC histórico. No repositório central o recurso GitHub Wiki está **habilitado** (`has_wiki=true`), mas este fato sozinho não comprova que a Wiki nativa possua páginas publicadas.

**Recomendação:** preservar os arquivos Markdown em `docs/` como **fonte única versionada e revisável por PR**; criar/usar uma página inicial da Wiki nativa **somente como índice**, se for exigido ou útil, apontando para as mesmas páginas. Evitar duas cópias divergentes da documentação.

## 10. Critérios para aprovar a RFC v1.6

- [ ] Revisão humana das afirmações de implementação e dos links aos repositórios atuais.
- [ ] Confirmação de versão física e da situação da PR Unity #14.
- [ ] Aprovação do enquadramento **DEMO / experimental / não clínico** e do escopo futuro.
- [ ] Aderência do modelo de dados às coleções implementadas, sem renomeações fictícias.
- [ ] Evidências e links verificáveis de análise estática, segurança e observabilidade.
- [ ] Atualização de matriz RF/RNF com evidência por commit e teste onde aplicável.
- [ ] Decisão sobre Wiki nativa versus documentação equivalente.
- [ ] Revisão do índice `docs/rfc/README.md` e navegação central.
- [ ] Aprovação da PR documental **antes** de adotar este texto como referência vigente.

## Referências e trilha de auditoria

- [RFC original v1.5 — preservada](RFC_v1.5_original.md).
- [Arquitetura consolidada do portfólio](../ARQUITETURA.md), [integrações](../INTEGRACOES.md), [evidências](../EVIDENCIAS.md), [conformidade](../CONFORMIDADE_IOT.md), [limitações](../../README.md#6-limites-da-entrega-e-próximos-passos).
- [Firmware / sketch](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/frimeware2.4/frimeware2.4.ino), [G1](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/frimeware2.4/sqi/gate_01_integrity.ino), [análise estática](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/STATIC_ANALYSIS.md).
- [Unity / processamento](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/Assets/_Game/Scripts/Core/Oximetry/PpgProcessingCoordinator.cs), [agente DeepDDA](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/Assets/_Game/Scripts/Core/Agents/DeepDDAAgent.cs), [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14).
- [API / contrato](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/Pitaco3Contract.js), [persistência](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/FlowDataDevice.js).
- [Health InfoCharts / gráficos](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/src/components/pitaco3/SignalChart.jsx).
- Fundamentação histórica: Santos et al. (2018); Grimes (2018); Néry et al. (2020, 123-SGR); Dias et al. (2020); Dias (2024, Flow Psicofisiológico), referências detalhadas na v1.5.

---

*Esta candidata é deliberadamente independente da RFC v1.5: a versão histórica não foi alterada. Nenhuma proposta nesta revisão constitui garantia de funcionamento clínico ou substitui teste físico/aceite da banca.*
