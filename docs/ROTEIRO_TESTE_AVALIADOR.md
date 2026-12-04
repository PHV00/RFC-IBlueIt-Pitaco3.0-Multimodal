# Roteiro de teste para o avaliador

**PITACO 3.0 — I Blue It Health InfoCharts**

[Voltar ao portal](../README.md) · [Abrir aplicação publicada](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/) · [Ir para Resultados](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/resultados)

## Objetivo

Permitir que o professor consulte, pela aplicação web, os dados de sessões previamente captadas pelo dispositivo IoT PITACO 3.0 e verifique as funcionalidades de visualização implementadas na extensão. **Não é necessário instalar a Unity, compilar o firmware ou ter o PITACO em mãos.** Este roteiro verifica a camada de consulta e apresentação dos dados persistidos; não substitui um ensaio físico da aquisição, do SQI ou da transmissão em tempo real.

**Tempo sugerido:** 5 minutos. Utilize somente a conta de demonstração autorizada, vinculada ao perfil fictício `DEMO-PP-01`.

## 1. Acessar a aplicação

1. Abra o [Health InfoCharts](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/) no navegador.
2. Na página inicial do I Blue It 5.0, clique em **Sign in** no canto superior direito. Se necessário, acesse diretamente a [tela de login](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/login).
3. Preencha **Usuário** e **Senha** com as credenciais de demonstração disponibilizadas reservadamente pelo responsável e clique em **ENTRAR**.
4. No Painel geral, confirme que o perfil exibido é **DEMO-PP-01**, identificado como paciente fictício para testes.

> **Acesso:** as credenciais não são publicadas no GitHub. O responsável deve entregá-las ao professor por canal privado antes da avaliação. Não crie um novo paciente para este roteiro, não utilize contas de pacientes reais e não altere registros. Se o perfil de demonstração não estiver disponível, solicite acesso ao responsável.

## 2. Abrir os resultados captados pelo PITACO

1. No menu lateral, expanda **I Blue It**.
2. Clique em **Resultados** (ou abra [Resultados](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/resultados) após autenticar).
3. No campo **Dispositivo**, selecione **Pitaco 3.0**. Deixe as datas inicial e final em branco e clique em **FILTRAR**, se necessário para atualizar a consulta.
4. Na seção **Sinais da execução — PITACO 3.0**, escolha uma execução no campo **Execução**.

Exemplo de execução disponível na captura de referência fornecida pelo responsável: **22/11/2026, 21:54:49 — Fase 1 / Nível 6**. Nessa captura, o resultado é Success, a pontuação é 241.3124, Borg é 4 e a duração é 170.3 s. Se essa execução não estiver disponível, selecione outra sessão PITACO 3.0 do mesmo perfil fictício; os números variam conforme a sessão.

![Controles de consulta de resultados PITACO 3.0](rfc/capturas/web/resultados-controles.webp)

*Captura de referência já publicada na RFC v1.6; os valores e a execução podem diferir da sessão escolhida.*

## 3. Visualizar os biossinais

Na área **Sinais a exibir**, clique em **MOSTRAR TODOS** e aguarde o carregamento. Role a página para visualizar os gráficos.

| Sinal | O que observar |
| --- | --- |
| Fluxo respiratório | Série de fluxo ao longo da execução. |
| Frequência cardíaca | Estimativa de BPM ao longo do tempo. |
| SpO₂ (DEMO) | Estimativa experimental de saturação, sem calibração clínica. |
| PPG (RED / IR) | Séries ópticas dos canais vermelho e infravermelho. |

![Gráficos de frequência cardíaca e SpO₂ DEMO](rfc/capturas/web/resultados-bpm-spo2.webp)

![Visualização dos canais PPG RED e IR](rfc/capturas/web/resultados-ppg.webp)

*Capturas de referência já publicadas na RFC v1.6.*

## 4. Verificar os controles de visualização

| Teste | Ação | Resultado esperado |
| --- | --- | --- |
| T01 — Consulta | Selecionar Pitaco 3.0 e uma execução | Metadados e gráficos da execução selecionada são exibidos quando houver dados. |
| T02 — Seleção de sinais | Desmarcar Fluxo respiratório e manter Frequência cardíaca, SpO₂ (DEMO) e PPG (RED / IR) | O gráfico de fluxo deixa de ser exibido; os demais permanecem disponíveis. |
| T03 — Qualidade | Alternar entre **Todas as amostras** e **Somente leituras aprovadas** | A visualização aplica o filtro de qualidade às séries pertinentes; diferenças dependem dos dados armazenados. |
| T04 — Faixas | Alternar **Exibir faixas de referência** | As faixas de referência dos gráficos de BPM e SpO₂ são exibidas ou ocultadas. |
| T05 — Restaurar | Clicar em **LIMPAR** e depois em **MOSTRAR TODOS** | Os gráficos são ocultados e posteriormente exibidos novamente, sem alterar os dados persistidos. |

As lacunas em séries não devem ser interpretadas como valor zero ou interpoladas manualmente. Os gráficos são históricos e as faixas de referência são educativas, não critérios de diagnóstico.

## 5. Resultado da verificação

O roteiro é considerado realizado quando o avaliador consegue autenticar-se no perfil de demonstração, consultar uma execução PITACO 3.0 com dados e visualizar os sinais e seus controles. O resultado depende de acesso autorizado, disponibilidade da aplicação e existência de registros. Caso não haja execução no período, limpe as datas; caso a consulta falhe, registre a mensagem e contate o responsável.

Para uma análise técnica complementar, consulte [Execução e demonstração](EXECUCAO.md), [Evidências](EVIDENCIAS.md), [Observabilidade](OBSERVABILIDADE.md) e [Limitações](../README.md#6-limites-da-entrega-e-próximos-passos). O ensaio físico do dispositivo requer a montagem e a estação local e pode ser demonstrado presencialmente no Demo Day.

**Privacidade e segurança:** este roteiro é exclusivamente de leitura de dados de demonstração. SpO₂ DEMO não deve ser utilizada para diagnóstico, prescrição ou decisão clínica.
