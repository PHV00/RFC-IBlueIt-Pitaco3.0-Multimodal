# Conformidade com o Playbook — categoria IoT

[Portal](../README.md) · [Evidências](EVIDENCIAS.md) · [Limitações](../README.md#6-limites-da-entrega-e-próximos-passos)

**Base normativa:** [The Portfolio Playbook — linha IoT](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-iot.md) e [Direcionamentos gerais](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-GERAL.md). **Avaliação provisória técnica**, não parecer oficial da banca. Evidências funcionais históricas: 23/11/2026. Atualização documental: 03/12/2026 (RFC v1.6 mesclada pelo PR #31; visibilidade pública confirmada).

Legenda: **Evidenciado** = há código/teste/registro associado; **Parcial** = existente, mas requisito completo ou comprovação não fechados; **Pendente** = sem evidência suficiente nesta auditoria.

## 1. Obrigatórios

| Exigência | Evidência e encaminhamento | Estado |
| --- | --- | --- |
| Requisitos + arquitetura IoT fundamentados | [Arquitetura em camadas](ARQUITETURA.md) e [RFC v1.6 vigente](rfc/RFC_v1.6_revisao_implementacao.md), capítulos 2 e 5; proposta e atendimento separados | **Evidenciado documentalmente** |
| Implementação aderente ao problema | PITACO/Unity/API/frontend, com [contribuições](CONTRIBUICOES.md); verificar variantes físicas e requisito a requisito | **Parcial** |
| Código-fonte + artefatos especificados em repositório público | Cinco repositórios atuais verificados como públicos em 02/12: [central](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal), [firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE), [Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow), [backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side), [frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts); persistência experimental Unity na PR #14, fechada sem merge | **Evidenciado quanto à visibilidade** |
| Internet na solução IoT | [Unity → Azure Functions → Atlas → React](INTEGRACOES.md), via HTTPS | **Evidenciado no fluxo registrado** |
| Interação web/mobile | [Health InfoCharts / Resultados](EXECUCAO.md) e Comparativos | **Evidenciado** |
| Aplicação web pública estável | URL Azure e [Action de deploy](EVIDENCIAS.md); publicação e funcionamento confirmados pelo responsável em 03/12/2026, sem aferição independente de uptime | **Evidenciado — publicação confirmada** |
| Wiki ou equivalente | Portal README + [índice navegável](README.md) com documentação versionada; validar aceitação do formato com avaliador | **Implementado como equivalente; aceite a confirmar** |
| CI/CD da aplicação | Execuções mais recentes em main verificadas em 02/12: [backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/actions/runs/45447762066) e [frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/actions/runs/45438443904), ambas de 24/11/2026 com build/deploy concluídos com sucesso. O frontend inclui testes não interativos. | **Evidenciado** |
| Análise estática e segurança | [Firmware — quality gate de 24/11](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/actions/runs/45481618762), com Cppcheck/Clang-Tidy, testes host e builds concluídos com sucesso; [escopo firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/STATIC_ANALYSIS.md). Checks `SonarCloud Code Analysis` concluídos com sucesso nos commits main `9dad5d1116d7730e9229754c2d64df2b2d7935b7` ([backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/commit/9dad5d1116d7730e9229754c2d64df2b2d7935b7/checks)) e `9f489ce5353b3bf510944417d788957ae8d701a3` ([frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/commit/9f489ce5353b3bf510944417d788957ae8d701a3/checks)). Ver [escopo backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/SONAR_SCOPE_PORTFOLIO.md) e [escopo frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/SONAR_SCOPE_PORTFOLIO.md). Não foi comprovada análise equivalente da Unity, auditoria de todas as dependências ou ausência de vulnerabilidades. | **Evidenciado nos escopos analisados; cobertura integral não demonstrada** |
| Monitoramento ou observabilidade + telemetria do dispositivo | Logs PITACO/G1 e Unity `[PPG-DIAG]` (`G1_PASS`, `G1_REJECT`) existentes na main; logs Azure e guia [OBSERVABILIDADE.md](OBSERVABILIDADE.md) com exemplos por camada e correlação. A PR #14 não é requisito para a instrumentação. | **Atendido — observabilidade existente e documentada** |

**Atenção:** o Playbook não exige, para esta linha, um percentual fixo de cobertura de teste. Não dispensar testes das rotinas críticas.

## 2. Desejáveis

| Exigência | Estado e referência |
| --- | --- |
| Hardware, esquemáticos, pinos e conectividade | **Parcial:** [documentação PITACO](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/tree/main/docs) e [estudo Arduino Uno](../sqi-test-before-implementatiosn/spo2-wrist-sensor-arduino/README.md); consolidar o esquema físico da montagem apresentada |
| Escolhas de protocolo justificadas | **Evidenciado documentalmente:** USB/JSONL direto, BLE auxiliar, HTTPS; justificativas no capítulo 5 da [RFC v1.6](rfc/RFC_v1.6_revisao_implementacao.md) |
| Testes de aplicação e processamento | **Evidenciado em partes:** testes backend, frontend e G1; [matriz de evidências](EVIDENCIAS.md) |
| Testes de rotinas críticas do firmware | **Parcial:** G1 e host compilação/testes, mas falta ciclo físico reproduzível e ensaio de falha completo da configuração final |

## 3. Diferenciais documentáveis

| Diferencial | Evidência / cautela |
| --- | --- |
| Aplicação web | Health InfoCharts com resultados e comparativos |
| Dados IoT usados em dashboard e IA | Dashboard com PPG/medidas e integração experimental Mixer/DeepDDA; **não** alegar novo treino de modelo |
| Prática de cibersegurança | Idempotência e controles existentes não bastam, por si, para provar uma prática de segurança integral; selecionar e comprovar |
| Integração com sistema externo | Vários serviços Azure/Atlas e ecossistema I Blue It originalmente existente |

## 4. Antipadrões e enquadramento

- Não é implementação apenas embarcada: há internet, API, banco e web.
- Não se apresenta como solução simulada: existem relatos de bancada e persistência reais, com limites claros.
- É uma extensão de sistema de pesquisa preexistente; deixar evidente a parte autoral e a licença/atribuição das bases.
- A declaração de compatibilidade IoT não equivale à aprovação final do portfólio; permanecem requisitos acadêmicos gerais, orientações, autoria, validação e apresentação.

## 5. Consolidação documental da entrega encerrada

O desenvolvimento da melhoria foi declarado encerrado pelo responsável. Os itens abaixo são comprovações e complementações documentais, não novo cronograma de desenvolvimento.

1. RFC v1.6: dez capítulos e 19 capturas incorporados à main pelo PR #31 em 03/12/2026; conferência visual recomendada.
2. Análise estática: checks bem-sucedidos do firmware, backend e frontend confirmados em 02/12 e vinculados na matriz. Respeitar o escopo dos analisadores; análise equivalente da Unity e cobertura integral de segurança não comprovadas.
3. Observabilidade: concluída no escopo da entrega; logs e guia por camada documentados. Exemplos ilustrativos não constituem uma captura única real.
4. Demonstração: capturas autorizadas e fotografias da montagem incorporadas à RFC; identificar a variante física e o binário do ensaio quando pertinente; publicação web confirmada pelo responsável, sem aferição independente de uptime.

A visibilidade pública dos cinco repositórios atuais foi confirmada. Evidências extensionistas existem segundo o responsável e ficam em acesso restrito devido a informações sensíveis; o aceite formal da documentação como Wiki equivalente e a aprovação acadêmica não foram verificados. Não se declara conformidade integral ou validação clínica.

[Voltar ao README principal](../README.md)
