# Observabilidade do PITACO e da aplicação

O PITACO envia à Unity, por USB, as amostras ópticas e o resultado do G1, verificação de integridade do sinal. A Unity registra como recebeu essas mensagens e, ao salvar a etapa do jogo, acompanha o envio à API. Esses registros permitem distinguir uma falha de sinal, um atraso no jogo e uma falha de envio. Eles documentam o requisito de monitoramento da aplicação e da telemetria do dispositivo previsto na [diretriz de IoT do Playbook](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-iot.md).

## Linha do tempo do PITACO ao MongoDB

Em **22/11/2026**, o Console da Unity registrou quando o PITACO detectou contato, rejeitou uma janela de sinal e retomou a leitura. Em **23/11/2026**, o Marco 04 documentou outra execução, desde o envio pela Unity até a conferência das quatro séries no MongoDB Atlas. O primeiro registro identifica o protocolo como PITACO 2.4. No contrato de gravação, o dispositivo recebe o nome `Pitaco 3.0`. [Arquitetura e variantes do PITACO](ARQUITETURA.md)

### 22/11 · Do sensor à Unity, no relógio do ensaio

| Tempo no Console | O que apareceu no registro de bancada | O que aconteceu |
| --- | --- | --- |
| 19 a 34 s | Canais vermelho e infravermelho (RED/IR) próximos de 1.150, G1 com `reason=2`. | O sensor estava sem contato com o dedo. A Unity aguardou sinal para publicar uma estimativa. |
| 34,34 s → 39,34 s | Contato detectado. Em seguida, primeiro G1 aprovado e `buffer=126`. | O sinal chegou pelo USB. O jogo ainda estava acumulando a janela de 8 s usada no cálculo. |
| 74,33 s | `G1_REJECT reason=4`, `contact=True`. A Unity mediu amplitudes `redRange=484` e `irRange=1159`. | Houve contato, mas a janela foi rejeitada por baixa variação no vermelho. A Unity descartou as 206 amostras daquela janela de cálculo. |
| 79,34 s | G1 voltou a aprovar. | A Unity começou a recompor a janela. O motivo e a recuperação ficaram visíveis no mesmo histórico. |
| Cerca de 190 s | Comando `f`, estado `STOPPED` e, cerca de 3 s depois, `TELEMETRY_LOST`. | A ordem dos eventos explica o fim do sinal após o comando de parada. |
| 194,92 s · resumo final | `samples=4281`, 30 de 34 janelas G1 aprovadas e `serialDropped=0`. O pico da fila foi de 212 linhas durante um travamento de 4,70 s. | O descarte da janela aos 74,33 s ocorreu no processamento do sinal. O contador de descartes da fila serial permaneceu em zero. |

Os tempos acima são relativos àquela captura. Os campos e contadores foram publicados na análise do Console feita durante o desenvolvimento. [Cronologia e resumo do log da Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/8a9e9d99ab77f5b8fdecf7970214731a81e57e32/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md#L124-L156) · [Registro de bancada do firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/6879949dd84841de1a762003d50a269a162ae09e/docs/marcos/MARCO_03_FECHAMENTO_PPG_SQI_2026-11-22.md#L52-L66)

### 23/11 · Da etapa do jogo aos documentos no Atlas

O Marco 04 confirma a resposta **HTTP 201** e a leitura das séries no Atlas. O relatório informa a data em UTC e as contagens. O horário do POST e o `clientRunId` dessa execução não constam no registro público. O diagrama mostra a **ordem definida no código** e os marcadores pelos quais se pode procurar a própria partida no Console e na API. [Roteiro da Unity na PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/c9932cc3a7c9715dad7a03f0b194aea59e5879bf/docs/PITACO3_UNITY_END_TO_END.md#L51-L67) · [Gravação e resposta na Azure Function](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/SendPlataformOverview/index.js#L116-L129)

```mermaid
sequenceDiagram
    participant P as PITACO
    participant U as Unity
    participant A as Azure Functions
    participant M as MongoDB Atlas
    P->>U: Amostras RED/IR e sequência por USB
    U->>U: STAGE_SNAPSHOT com contagens e run
    U->>A: POST /api/plataforms com clientRunId
    A->>M: Grava as séries em flowdatadevices
    M-->>A: Retorna o identificador do documento
    A->>M: Grava a etapa em plataformoverviews com flowDataDevicesId
    M-->>A: Confirma a gravação da etapa
    A->>A: Registra a mensagem Plataforma salva
    A-->>U: HTTP 201
```

Para seguir o dado no banco, localize a etapa pelo `clientRunId` em `plataformoverviews`. O campo `flowDataDevicesId` aponta para o `_id` do documento em `flowdatadevices`. Ali ficam as séries de cada dispositivo em `flowDataDevices[]`. Na conferência publicada em 23/11 foram encontrados os seguintes totais. [Evidência de integração do Marco 04](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/docs/MARCO_04_ENCERRAMENTO.md#L52-L61)

| `flowData` | `bpmData` | `spo2Data` | `ppgRawData` |
| --- | --- | --- | --- |
| 3.487 amostras de fluxo | 366 entradas, incluindo nulos | 366 entradas de SpO₂ DEMO | 4.374 pares RED/IR, com zero omissões relatadas |

### Uma amostra que pode ser conferida no teste local

A amostra **`seq=85`** faz parte do JSON de teste versionado pelo backend. Ela permite conferir uma linha individual de `ppgRawData` desde a entrada da API até a leitura no banco em memória. As contagens do Atlas na tabela anterior pertencem à execução em nuvem de 23/11. [Dados usados no teste](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/tests/fixtures/pitaco3-stage.example.json)

| Onde acompanhar | Dado ou evento |
| --- | --- |
| Formato transmitido pelo PITACO | A mensagem USB carrega `seq`, `t_ms`, `ppg.red` e `ppg.ir`. A Unity copia esses campos e acrescenta o instante UTC da captura. [Formato no firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/6879949dd84841de1a762003d50a269a162ae09e/frimeware2.4/communication/pitaco_ppg_json.ino#L30-L45) · [Captura na Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/c9932cc3a7c9715dad7a03f0b194aea59e5879bf/Assets/_Game/Scripts/Core/Oximetry/Integration/Pitaco3DataRecorder.cs#L101-L124) |
| Entrada do teste, às 21:00:03.360 UTC do arquivo | `deviceTimeMs=3360`, `seq=85`, `red=72400`, `ir=82300`, `contact=true`. O tempo do dispositivo está em milissegundos e a sequência identifica a amostra dentro da captura. |
| Saída do manipulador HTTP com o banco em memória | O POST retornou `201`. A etapa `overview-1` apontou para `flow-1`. Em `flowDataDevices[0].ppgRawData[0]` desse documento, a leitura devolveu a mesma sequência 85 e o mesmo par 72400/82300. |

Na reprodução local, a função emitiu esta mensagem ao salvar a etapa. Para exibi-la, capturamos a saída de `context.log` que o teste normalmente silencia. `ETAPA-EXEMPLO` substitui o identificador fixo do arquivo de teste.

```text
[PITACO3] Plataforma salva: overview-1 | devices: [ 'Pitaco 3.0' ] | run: ETAPA-EXEMPLO
```

Na raiz do backend, o primeiro comando abaixo mostra a amostra de entrada. O segundo executa o teste que confere a criação da etapa, o vínculo com as séries e o comportamento do reenvio. [Teste de persistência do endpoint](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/tests/pitaco3.endpoint.test.js#L87-L102)

```sh
node -p "require('./tests/fixtures/pitaco3-stage.example.json').flowDataDevices[0].ppgRawData[0]"
node tests/pitaco3.endpoint.test.js
```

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
