# Observabilidade do PITACO e da aplicação

O PITACO envia à Unity, por USB, as amostras ópticas e o resultado do G1, verificação de integridade do sinal. A Unity registra como recebeu essas mensagens e, ao salvar a etapa do jogo, acompanha o envio à API. Esses registros permitem distinguir uma falha de sinal, um atraso no jogo e uma falha de envio. Eles documentam o requisito de monitoramento da aplicação e da telemetria do dispositivo previsto na [diretriz de IoT do Playbook](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-iot.md).

## O que os ensaios mostraram

| Registro | O que foi observado | Como interpretar |
| --- | --- | --- |
| Bancada de 22/11/2026 | O firmware aprovou 30 de 34 janelas G1. Três falhas ocorreram antes do contato e uma durante o contato. A Unity registrou um travamento de 4,70 s, pico de 212 linhas na fila e `serialDropped=0`. | O G1 informa a integridade do sinal. Os contadores da Unity mostram que a fila acumulou mensagens durante o atraso e as recuperou sem descarte nessa fila. [Marco 03 do firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/6879949dd84841de1a762003d50a269a162ae09e/docs/marcos/MARCO_03_FECHAMENTO_PPG_SQI_2026-11-22.md) · [Marco 03 da Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/8a9e9d99ab77f5b8fdecf7970214731a81e57e32/docs/marcos/MARCO_03_FECHAMENTO_UNITY_PITACO24_2026-11-22.md) |
| Integração de 23/11/2026 UTC | A API respondeu `HTTP 201`. A conferência no Atlas encontrou 3.487 amostras de fluxo, 366 entradas de BPM, 366 de SpO₂ DEMO e 4.374 pares vermelho/infravermelho (RED/IR). | As contagens confirmam o armazenamento das quatro séries nessa segunda execução. A SpO₂ é uma estimativa demonstrativa. [Marco 04 do backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/docs/MARCO_04_ENCERRAMENTO.md) |

## 1. Consultar o histórico da Unity

1. No Editor, abra **Window → General → Console**. No menu da janela, selecione **Open Editor Log**. No registro da partida, procure `[PPG-DIAG]` e `event=SUMMARY`. O campo `serialPending` mostra as linhas aguardando processamento e `serialDropped` conta os descartes da fila. Os eventos G1 mostram a decisão recebida do PITACO. [Diagnóstico da fila](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/8a9e9d99ab77f5b8fdecf7970214731a81e57e32/docs/experiments/PPG_SERIAL_QUEUE_DIAGNOSTICS.md) · [Manual da Unity](https://docs.unity3d.com/2022.3/Documentation/Manual/LogFiles.html)
2. Na versão da Unity da PR #14, procure `[PITACO3-E2E]`. O evento `STAGE_SNAPSHOT` traz as contagens da etapa. As linhas `HTTP` e `REMOTE_OK` mostram a resposta da API. O valor de `run=` corresponde ao `clientRunId` da etapa e também aparece no nome do JSON local em `PlataformsData/`. Uma nova gravação retorna 201. Um reenvio reconhecido da mesma etapa pode retornar 200. [Roteiro da PR #14 na versão consultada](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/c9932cc3a7c9715dad7a03f0b194aea59e5879bf/docs/PITACO3_UNITY_END_TO_END.md)

## 2. Observar o dispositivo no monitor PPG e gravar CSV

Na ferramenta de bancada do PITACO, selecione **Somente monitor**, conecte o dispositivo e abra **Monitor Cardíaco / SpO2**. Durante a inspeção por USB, reserve a porta física para um único programa. No jogo, a própria Unity lê essa porta. [Arquitetura da integração](ARQUITETURA.md)

A tela mostra contato, estado do G1, taxa de amostragem e perdas de sequência. **Gravar CSV PPG** salva amostras e eventos para consulta posterior. No CSV, `seq` acompanha a sequência das amostras, `t_ms` é o tempo relativo do dispositivo e os campos `g1`, `reason` e `contact` ajudam a interpretar o trecho. Um salto de sequência e um descarte na fila de gravação do CSV têm contadores distintos. [Guia do monitor e campos do CSV](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/6879949dd84841de1a762003d50a269a162ae09e/docs/bridge/PPG_GUI_MONITOR.md)

## 3. Consultar a gravação na Azure Functions

Quando o ambiente tiver **Application Insights** habilitado e o avaliador tiver acesso, abra a função `SendPlataformOverview` no portal Azure, selecione **Monitor** e localize a invocação pelo horário. Em uma nova gravação, a função registra `[PITACO3] Plataforma salva:` e o campo `run:`. Compare esse valor com o `clientRunId` da Unity. O histórico da Azure é uma alternativa de consulta. A comprovação pública da gravação está no relatório do Marco 04 acima. [Registro no código da função](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/SendPlataformOverview/index.js#L123-L129) · [Como consultar invocações na Azure](https://learn.microsoft.com/pt-br/azure/azure-functions/analyze-telemetry-data)

## Como apresentar um print ou trecho de log

Use uma captura de tela **ou** um trecho curto de histórico de uma conta de demonstração. Na legenda, indique data, origem, versão conhecida, evento e o que ele permite concluir. Por exemplo, “22/11/2026, Unity, fila serial. O jogo travou por 4,70 s e a fila registrou zero descartes”. [Inventário de evidências](EVIDENCIAS.md)

Para acompanhar uma mesma etapa, localize no log da Unity o intervalo das amostras do dispositivo por `seq` e `t_ms`. A partir da Unity, o `clientRunId` liga a etapa à API. Nos recortes públicos, substitua esse identificador pelo mesmo rótulo e oculte nomes e tokens. Mantenha as datas originais ao apresentar os dois ensaios históricos.
