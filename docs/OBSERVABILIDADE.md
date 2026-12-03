# Observabilidade do PITACO e da aplicação

**Estado em 03/12/2026: atendido no escopo IoT.** A main da Unity contém os logs `[PPG-DIAG]`, incluindo `G1_PASS` e `G1_REJECT`, no [PpgProcessingCoordinator.cs](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/Assets/_Game/Scripts/Core/Oximetry/PpgProcessingCoordinator.cs). A observabilidade não depende do merge da PR #14. A sequência de persistência abaixo documenta a versão de ensaio; os exemplos são ilustrativos e não representam uma captura única real.

## Linha do tempo do PITACO ao MongoDB

O PITACO anuncia o início da coleta e envia pela porta USB as linhas JSON que a Unity processa. Acompanhe a amostra `seq=251` e o par óptico `red=72400`, `ir=82300` até o MongoDB. A sequência abaixo ilustra uma etapa nos formatos do código. O par RED/IR e o identificador de execução vêm de um exemplo versionado do projeto. As linhas marcadas como **recorte** mostram os campos relevantes. [Dados de exemplo](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/tests/fixtures/pitaco3-stage.example.json)

| Quem emite · onde observar | Exemplo de log ou JSON, na ordem do fluxo |
| --- | --- |
| **PITACO · serial USB** · início da coleta | `X,PPG_STATE,COLLECTING` |
| **PITACO · serial USB** · janela de qualidade G1 | `{"type":"g1", "t_ms":10000, "window":2, "sqi":{"g1":true, "reason":0, "samples":125}}` |
| **PITACO · serial USB** · amostra óptica seguinte | `{"type":"sample", "seq":251, "t_ms":10040, "ppg":{"red":72400, "ir":82300, "bpm":null, "bpm_valid":false}, "mpx5010dp":{"pressure_pa":14.50, "valid":true}, "sqi":{"g1":true, "reason":0, "contact":true}}` |
| **Unity · Console** · leitura da janela G1 (recorte) | `[PPG-DIAG] t=12.30 \| event=G1_PASS \| window=2 \| devMs=10000 \| samples=125 \| reason=0` |
| **Unity · JSON local da etapa** · amostra em `ppgRawData[]` | `{"timestamp":"2026-11-30T15:00:10.060Z", "deviceTimeMs":10040, "seq":251, "red":72400, "ir":82300, "contact":true, "sqiReason":0, "queueLagMs":20}` |
| **Unity · Console** · contagens ao fechar a etapa | `[PITACO3-E2E] STAGE_SNAPSHOT run=11111111222243338888999999999999 \| flow=1 \| bpm=0 \| spo2=0 \| raw=1` |
| **Unity → API · corpo do POST** em `/api/plataforms` (recorte) | `{"clientRunId":"11111111222243338888999999999999", "flowDataDevices":[{"deviceName":"Pitaco 3.0", "ppgRawData":[{"seq":251, "deviceTimeMs":10040, "red":72400, "ir":82300}]}]}` |
| **Unity · Console** · envio à API (recorte, host ilustrativo) | `[PITACO3-E2E] POST https://api.example.invalid/api/plataforms \| run=11111111222243338888999999999999` |
| **Azure Functions · log da função** após gravar as séries e a etapa | `[PITACO3] Plataforma salva: 6b0d8f7b00000000000000b2 \| devices: [ 'Pitaco 3.0' ] \| run: 11111111222243338888999999999999` |
| **Unity · Console** · resposta da API | `[PITACO3-E2E] HTTP 201 \| API success=true \| run=11111111222243338888999999999999` |

O vínculo entre as duas pontas aparece nos próprios campos. Na janela G1, `t_ms=10000` reaparece como `devMs=10000` no Console. Na amostra 251, a Unity copia `ppg.red` e `ppg.ir` para `red` e `ir`, preserva `t_ms` como `deviceTimeMs` e acrescenta `timestamp` em UTC quando processa a mensagem. O `clientRunId` é criado pela Unity no início da etapa. Ele aparece como `run` nos logs da aplicação e acompanha o POST. [JSON emitido pelo firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/6879949dd84841de1a762003d50a269a162ae09e/frimeware2.4/communication/pitaco_ppg_json.ino#L5-L45) · [Leitura dos dois tipos de mensagem na Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/c9932cc3a7c9715dad7a03f0b194aea59e5879bf/Assets/_Game/Scripts/Core/Oximetry/PpgProcessingCoordinator.cs#L881-L925) · [Captura e identificação da etapa](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/c9932cc3a7c9715dad7a03f0b194aea59e5879bf/Assets/_Game/Scripts/Core/Oximetry/Integration/Pitaco3DataRecorder.cs#L37-L123)

### A mesma amostra no MongoDB Atlas

Ao consultar a etapa por `clientRunId`, o primeiro documento mostra a referência para o segundo. Estes são **recortes** dos dois documentos em Extended JSON do MongoDB.

| Coleção consultada | Exemplo de documento |
| --- | --- |
| **`plataformoverviews`** · etapa do jogo | `{"_id":{"$oid":"6b0d8f7b00000000000000b2"}, "clientRunId":"11111111222243338888999999999999", "flowDataDevicesId":{"$oid":"6b0d8f7b00000000000000a1"}}` |
| **`flowdatadevices`** · séries do dispositivo | `{"_id":{"$oid":"6b0d8f7b00000000000000a1"}, "flowDataDevices":[{"deviceName":"Pitaco 3.0", "ppgRawData":[{"seq":251, "deviceTimeMs":10040, "red":72400, "ir":82300}]}]}` |

O ID terminado em **b2** é o que a função imprime em `Plataforma salva`. Dentro dessa etapa, `flowDataDevicesId` termina em **a1**. Esse é o `_id` do documento onde reaparece a amostra **251**. [Ordem de gravação e mensagem da função](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/SendPlataformOverview/index.js#L116-L129) · [Referência da etapa para as séries](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/9dad5d1116d7730e9229754c2d64df2b2d7935b7/shared/PlataformOverview.js#L3-L11)

## Onde consultar durante uma demonstração

- **PITACO.** No monitor PPG de bancada, observe o contato, o G1 e a sequência. **Gravar CSV PPG** guarda o histórico. Em uma partida, a Unity usa diretamente a porta USB. Reserve a porta para um programa por vez. [Início da coleta no firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/6879949dd84841de1a762003d50a269a162ae09e/frimeware2.4/sensors/pitaco_ppg_sensor.ino#L87-L102) · [Monitor do PITACO](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/6879949dd84841de1a762003d50a269a162ae09e/docs/bridge/PPG_GUI_MONITOR.md)
- **Unity.** Abra **Window → General → Console → Open Editor Log**. Procure `event=G1_PASS` ou `event=G1_REJECT` para a janela. A linha `POST` identifica a tentativa de envio. Se o transporte falhar, procure `POST NETWORK_ERROR` ou `POST TIMEOUT` nas linhas seguintes. Um reenvio aceito da mesma etapa pode retornar HTTP 200. Para ver a amostra individual, abra o JSON da etapa em `PlataformsData/` e localize `seq` dentro de `ppgRawData`. [Logs do cliente HTTP](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/c9932cc3a7c9715dad7a03f0b194aea59e5879bf/Assets/_Game/Scripts/Core/Api/ApiClient.cs#L138-L181) · [Arquivo local da integração](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/c9932cc3a7c9715dad7a03f0b194aea59e5879bf/docs/PITACO3_UNITY_END_TO_END.md#L51-L75)
- **Azure e Atlas.** Com o Application Insights habilitado, consulte as invocações de `SendPlataformOverview` em **Monitor**. Localize `Plataforma salva` com o mesmo `run`. No Atlas, siga `flowDataDevicesId` como na tabela acima. Para compartilhar um recorte, use uma conta de demonstração e substitua cada identificador pelo mesmo apelido em todas as camadas. [Consulta de invocações na Azure](https://learn.microsoft.com/pt-br/azure/azure-functions/analyze-telemetry-data)

[Inventário de evidências de desenvolvimento](EVIDENCIAS.md) · [Diretriz de observabilidade da linha IoT](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-iot.md)
