**Engenharia de Software – Católica SC**

---

# Identificação

- **Título do Projeto:**  
  Sistema de Monitoramento e Detecção de Anomalias da Oximetria durante a Fisioterapia Respiratória usando o Jogo Sério Ativo I Blue It.

- **Linha de Projeto (Direction):**  
  IA / IoT / Dados e Jogos Sérios.

- **Autor:**  
  Pedro Henrique Vitoreti

- **Data da Proposta:**  
  28/06/2026

- **Versão:**  
  1.6 — candidata em revisão

- **Data da revisão:**  
  02/12/2026

---

## Estado de implementação auditado — registro histórico da v1.5

O registro abaixo corresponde à linha de base da proposta, não à versão atual do sistema.

O código presente neste repositório, no commit `a74986d93098367b9e0b2085ed6d113f29ffa1d0`, corresponde ao firmware de uma prova de conceito ESP32-C3/MAX3010x. Por inspeção estática, ele contém aquisição PPG, FIFO em lote, qualidade, HR, estimativa não calibrada de SpO2, confiança, estados e telemetria serial parcial.

Unity, DeepDDA, backend, MongoDB, dashboard, regras clínicas, override e persistência descritos neste RFC pertencem ao ecossistema externo ou ao escopo planejado; sua integração não está demonstrada pelo código deste checkout. Não foram localizados testes automatizados/HIL do firmware. Essas pendências representavam o estado da implementação na revisão v1.5.

**Estado da revisão v1.6 (02/12/2026):** esta candidata preserva o título, a finalidade e a estrutura da [RFC v1.5 original](RFC_v1.5_original.md). Os capítulos 1 a 4 foram revisados à luz dos Marcos 03 e 04; os capítulos 5 a 10 permanecem com o texto histórico, aguardando revisão individual, e ainda podem conter especificações divergentes do código. A implementação atual contempla aquisição PPG no PITACO, Gate 01 do SQI, processamento na Unity, integração experimental ao Mixer/DeepDDA, API, persistência de séries e visualização web. A integração de gravação da Unity está na [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), aberta e em rascunho na data de corte. A SpO₂ é demonstrativa e não calibrada; os registros de engenharia não caracterizam validação clínica. Para o estado operacional e as evidências, consultar [Arquitetura](../ARQUITETURA.md) e [Evidências](../EVIDENCIAS.md).

---

# 1. Visão do Produto e Impacto (O Problema)
  
Este projeto tem como finalidade aprimorar o jogo sério I Blue It, um sistema biomédico composto por dispositivos, jogos sérios e telemetria, desenvolvido pelo Laboratory for Research on Visual Applications (LARVA) da Universidade do Estado de Santa Catarina (UDESC), com o objetivo de auxiliar na fisioterapia de pacientes com problemas respiratórios. Esse auxílio ocorre por meio de exercícios respiratórios e da análise dos resultados obtidos durante sua execução. Assim, o projeto propõe a aplicação de melhorias tanto no hardware quanto no software do sistema biomédico.

---

## 1.1 Contexto e Problema

A reabilitação respiratória (RR) é um processo fisioterapêutico voltado a pacientes com doenças ou disfunções respiratórias, tendo como finalidade minimizar sintomas, melhorar a capacidade funcional e auxiliar na qualidade de vida dos pacientes. Entretanto, frequentemente, este processo envolve exercício sistemático, repetitivo e de longo prazo, o que pode torná-lo monótono e exaustivo, assim reduzindo a adesão do paciente ao tratamento. Nesse contexto, os jogos sérios surgem como uma forma de tornar a reabilitação mais atrativa, utilizando elementos lúdicos, feedback e desafios progressivos para aumentar o engajamento do paciente durante as sessões terapêuticas.[1]

Nesse âmbito, o sistema biomédico desenvolvido pela iniciativa de pesquisa do Laboratory for Research on Visual Applications (LARVA) da Universidade do Estado de Santa Catarina (UDESC), chamado I Blue It, foi desenvolvido como um jogo sério (Exergame) ativo voltado à reabilitação respiratória, com o objetivo de auxiliar pacientes durante exercícios respiratórios.[1]

O jogo utiliza a respiração do paciente como forma de controle, por meio de um dispositivo de hardware chamado PITACO, um hardware criado baseado no funcionamento de um pneumotacógrafo, que permite capturar sinais relacionados ao fluxo de ar do paciente e disponibilizá-los ao jogo em tempo real.[1]

Abaixo consta um dispositivo PITACO em sua versão 1.0:
<img width="755" height="366" alt="Captura de tela de 2026-06-01 14-12-55" src="https://github.com/user-attachments/assets/824ec7cd-f083-4813-8073-c3a78c45b97e" />

[Figura 1. PITACO versão 1.0]

O sistema biomédico atual possui uma série de jogos e exercícios terapêuticos, dentre eles o que leva o próprio nome do sistema, o I Blue It, no qual o paciente interage com o personagem principal, o golfinho Blue, realizando ações respiratórias de inspirar e expirar, que, por sua vez, movimentam o personagem no ambiente do jogo.[2]

<img width="603" height="338" alt="Captura de tela de 2026-06-01 14-03-33" src="https://github.com/user-attachments/assets/8503ea1c-c196-44d7-8324-19510f13c5cf" />

[Figura 2. jogo I Blue It.][2]

O sistema também possui um módulo de análise de dados, que permite ao médico responsável analisar os dados de calibração e desempenho de seus pacientes, em todos os jogos aplicados, além de possibilitar a exportação dos mesmos em formato CSV. 

<img width="5464" height="2544" alt="image" src="https://github.com/user-attachments/assets/b5e8b6ac-99cc-453b-9763-f462f7fa86c4" />


[Figura 3. iblueit health InfoCharts, página para processo de envio dos dados sobre os pacientes.][Fonte própria autoria]

Na versão 5.0 descrita por Dias (2024), o I Blue It passa a ser tratado como uma plataforma multimodal voltada ao Flow Psicofisiológico, conceito que busca ajustar a dificuldade dos exercícios considerando tanto o desempenho do paciente no jogo quanto sinais associados ao seu estado físico e psíquico. Para isso, o sistema utiliza o módulo DeepDDA, um agente de inteligência artificial baseado em aprendizado por reforço profundo, capaz de adaptar dinamicamente os desafios do exergame a partir dos dados coletados durante a sessão.
Nesse modelo, dispositivos como o PITACO continuam fornecendo dados respiratórios relacionados à execução dos exercícios, enquanto sensores fisiológicos, como o oxímetro, podem fornecer informações complementares sobre a condição do paciente, especialmente para fins de monitoramento e segurança do paciente, tendo como fim para tais dados o ajuste da sessão à situação fisiológica do paciente, podendo levar à diminuição da dificuldade ou, em casos de saturação sanguínea baixíssima, pausa ou encerramento da sessão. [2]

Entretanto, a tese de Dias (2024) apresenta o uso da SpO₂ no I Blue It 5.0 no contexto de uma prova de conceito do Flow Psicofisiológico e do módulo DeepDDA. Embora essa prova de conceito demonstre a viabilidade técnica do uso da oximetria para apoiar decisões de segurança e adaptação dinâmica, ela não caracteriza, por si só, uma integração operacional definitiva do oxímetro ao ecossistema. Assim, ainda permanecem pontos a serem especificados e consolidados, como hardware, firmware, comunicação, confiabilidade da leitura, tratamento de erros, persistência dos dados e segurança da transmissão.

Com base nessa estrutura, a melhoria proposta neste RFC se divide em três partes: integrar o módulo de oximetria ao PITACO; estudar a utilização desses dados no Flow Psicofisiológico/DeepDDA; e ajustar os dashboards para o novo parâmetro. A tese de Dias (2024) fornece uma prova de conceito com dados sintéticos, mas não valida o sensor, o pipeline ou a política clínica atuais. A proposta não busca alterar a mecânica principal do jogo; busca desenvolver uma camada de monitoramento com potencial para apoiar segurança e decisão profissional, benefício que ainda precisa ser testado.[2]

Na implementação desenvolvida, o PITACO foi ampliado para adquirir os sinais fotopletismográficos (PPG) nos canais vermelho (RED) e infravermelho (IR), juntamente com a captura respiratória existente. A qualificação inicial do sinal é realizada no firmware pelo Gate 01 do Signal Quality Index (SQI), enquanto a Unity processa os dados, estima BPM e SpO₂ demonstrativa, apresenta o estado do monitoramento e disponibiliza informações ao Mixer em caráter experimental. A API e o Health InfoCharts foram ampliados para persistir e consultar as séries respiratórias e ópticas por execução do jogo, com a integração de envio na PR Unity #14 e uma execução de engenharia registrada no Marco 04. A arquitetura multimodal 123-SGR e o Flow Psicofisiológico constituem o contexto do sistema preexistente, não uma mudança da temática desta proposta. A detecção de problemas de integridade do sinal não equivale à detecção validada de anomalias fisiológicas; a calibração da SpO₂ e a avaliação de intervenções clínicas permanecem necessárias. Ver [arquitetura](../ARQUITETURA.md) e [limitações](../LIMITACOES.md).

---

## 1.2 Origem da Demanda e Evidências

A concepção do tema desta pesquisa surge no Laboratory for Research on Visual Applications (LARVA) da UDESC, em colaboração com profissionais da área de fisioterapia respiratória e áreas correlatas, com o objetivo de atender a problemáticas reais do domínio clínico. Sendo assim, desde o princípio, o sistema tem como foco atender às necessidades de ferramentas que auxiliem no processo de atendimento médico e tratamento de pacientes com problemas respiratórios.[1]

Santos et al. (2018) relatam, no resumo do artigo, o envolvimento de 85 entendidos na área de reabilitação respiratória em 15 avaliações durante a concepção do jogo e uma avaliação do I Blue It de 4,08 em uma escala de 1 a 5. Esses resultados dizem respeito à percepção de utilidade da ferramenta original e não demonstram eficácia clínica ou validação da melhoria proposta neste RFC.[1]

Desde sua fase inicial até agora, houve diversas melhorias em cada uma das versões. Segue um histórico de versões de maneira resumida:

- versão 01 - I Blue It / PITACO (2018):
  - Criação do dispositivo PITACO (responsável por medir fluxo de ar) e do jogo "Blue"
- versão 02 - I Blue It / ManoBD (2019):
  - Adição de minijogos do Copo d’água e Bolo de Aniversário e concepção do dispositivo ManoBD (responsável por medir a pressão do ar)
- versão 03 - I Blue It / Health InfoCharts (2020):
  - Adição de módulo de análise clínica do paciente (Histórico e resultados dos jogos mostrados e armazenados)
- versão 04 - I Blue It / Multimodal (2020):
  - Incorporação de arquitetura Multimodal 123-SGR, o que permitiu a incorporação de dispositivos distintos como PITACO e ManoBD
- versão 04.5 - I Blue It / Multimodal redesign (2023):
  - Redesign para a incorporação de IA ao projeto
- versão 05 - I Blue It / Flow Psicofisiológico (2024):
  - Incorporação de Flow Psicofisiológico (busca equilibrar a parte motivadora psíquica com a parte fisiológica do paciente) e IA ao projeto com o fim de controlar o Flow Psicofisiológico

Apesar dos avanços já alcançados no ecossistema I Blue It, ainda existem melhorias a serem desenvolvidas no sistema biomédico, especialmente quanto à integração de novos recursos de monitoramento fisiológico e ao aprimoramento de seus componentes de hardware e software. Nesse contexto, por meio de uma bolsa de Iniciação Científica vinculada à UDESC, este projeto tem como proposta dar continuidade ao desenvolvimento da ferramenta, realizando a integração de um oxímetro ao dispositivo PITACO e promovendo ajustes complementares no sistema, tais como o ajuste no módulo de ajuste dinâmico da dificuldade por Inteligência Artificial (DeepDDA), ajuste nos dashboards clínicos, em conta da adição do novo parâmetro à oximetria.

Assim, o projeto de melhoria parte da continuidade de um trabalho técnico-acadêmico já consolidado, buscando tratar lacunas identificadas e contribuir para o aprimoramento de uma solução voltada ao apoio da comunidade fisioterapêutica na reabilitação de pacientes com problemas respiratórios.

As pesquisas citadas fundamentam a demanda e a relevância do sistema de origem. A comprovação formal do vínculo específico desta Iniciação Científica e o aceite da melhoria pelo parceiro, quando aplicáveis, devem ser documentados com os respectivos registros; os resultados históricos não os substituem.

## 1.3 Análise de Soluções Existentes (Benchmark)

**BubbleBreather**  
Uma pequena coleção de jogos/atividades para exercícios respiratórios focados apenas na recuperação de pneumonia. Pode ser acessado pelo GitHub público e possui uma demo web ativa, por mais que não haja updates desde 2020. Possui um escopo mais estreito, sendo jogos feitos no próprio browser, depende de microfone, com foco em exercícios específicos e não apresenta uma camada clínica robusta, comparável a dashboard terapêutico ou equipamentos IoT terapêuticos multimodalidade com sensores dedicados. [11]

<img width="1915" height="947" alt="image" src="https://github.com/user-attachments/assets/45f80ec5-01ce-4d98-9ae2-b7e611d33471" />

[Figura 4. Dashboard principal BubbleBreather.][11]

público-alvo: pessoas em recuperação de pneumonia

**PlayPhysio**

Uma iniciativa originada pela demanda de um pai cuja filha possui fibrose cística e necessitava realizar fisioterapia, porém o tratamento não era engajador, o que dificultava a participação e o interesse da criança. Com isso em mente, decidiu-se criar uma plataforma gamificada para que sua filha pudesse realizar seus exercícios de maneira mais lúdica. Para fazer isso, a plataforma acopla um equipamento IoT chamado PhysioPal ao equipamento terapêutico, que, ao se conectar via Bluetooth no aparelho celular, registrará a pontuação no app. Não parece apresentar publicamente um ecossistema clínico tão robusto quanto o I Blue It, contendo dashboard terapêutico ou equipamentos IoT com sensores dedicados acoplados diretamente ao sistema, porém contém feedback em tempo real e fornecimento detalhado de dados.[12][13]

<img width="1922" height="952" alt="image" src="https://github.com/user-attachments/assets/0c27559d-9700-4069-ac29-197f41ecb948" />

[Figura 5. Tela inicial principal PlayPhysio.][12][13]

público-alvo: pessoas com problemas respiratórios (com foco em crianças)

**ACPlus Respiratory Assessment + OmniFlow**

A empresa Accelerated Care Plus produz duas soluções no ramo de terapia respiratória, sendo elas o ACPlus Respiratory Assessment, uma solução voltada a ajudar na etapa de diagnóstico e decisão clínica de disfunções pulmonares, onde, por meio de um dispositivo que captura os dados da respiração do paciente e os transmite a um iPad por meio do Bluetooth, que, por sua vez, retorna em formato de prontuário com a documentação clínica necessária aos profissionais da saúde. A outra, chamada OmniFlow, tem como foco o tratamento gamificado através de terapias pulmonares por meio de experiências interativas/gamificadas, onde o paciente realiza o tratamento através de um dispositivo espirômetro Bluetooth que capta seus dados, que são utilizados tanto nos exercícios quanto posteriormente permitem a análise por um profissional de saúde. Entre suas limitações, podemos destacar a exclusividade de implantação, pois atualmente os sistemas são voltados às regulamentações e normativas do seu país de origem, Estados Unidos, o que limita a sua atuação preferencialmente apenas ao mercado estadunidense.[14][15][16]

- OmniFlow
<img width="1187" height="768" alt="image" src="https://github.com/user-attachments/assets/eef6fc3f-ce31-4bc5-8d05-24394b690f87" />

[Figura 6. Tela Inicial sobre o OmniFlow.][15]

público-alvo: pessoas com problemas respiratórios de modo amplo

---

### Comparação

| Solução | Escopo terapêutico | Dispositivo ou entrada de dados | Multimodalidade | IA / Ajuste Dinâmico | Monitoramento fisiológico | Dashboard / camada clínica | Principais limitações |
|---|---|---|---|---|---|---|---|
| BubbleBreather | Exercícios respiratórios com foco em recuperação de pneumonia | Microfone / navegador | Não identificado | Não identificado | Não identificado | Não possui módulo clínico especializado | Escopo restrito, dependência de microfone e ausência de integração com sensores terapêuticos dedicados |
| PlayPhysio | Exercícios respiratórios com foco em adesão ao tratamento, principalmente em crianças | Dispositivo IoT PhysioPal conectado via Bluetooth | Parcial | Não identificado | Dados vinculados ao uso do equipamento terapêutico | Camada clínica mais simplificada | Menor robustez clínica quando comparado a uma plataforma multimodal com dashboard terapêutico |
| ACPlus Respiratory Assessment + OmniFlow | Diagnóstico, documentação clínica e terapia respiratória interativa | Espirômetro Bluetooth e iPad | Parcial | Não identificado | Dados respiratórios capturados por dispositivo dedicado | Possui documentação clínica e análise profissional | Solução comercial voltada ao contexto regulatório estadunidense |
| I Blue It 6.0 — proposta de melhoria (PITACO 3.0) | Reabilitação respiratória mediada por jogo sério ativo, com monitoramento fisiológico complementar | PITACO ampliado com sensor óptico PPG RED/IR, preservando o fluxo respiratório | Arquitetura multimodal preexistente (123-SGR), com extensão da aquisição fisiológica | Integração experimental ao Mixer/DeepDDA, preservando o modelo ONNX existente | Contato, integridade G1, BPM e SpO₂ demonstrativa (não calibrada) | Resultados e Comparativos ampliados para as novas séries | Calibração e validação fisiológica pendentes; integração de gravação Unity na PR #14; decisões clínicas e rastreabilidade integral da IA não demonstradas |

---

### Diferencial do Projeto

Analisando as soluções elencadas, percebe-se que o campo de soluções digitais voltadas à reabilitação respiratória pode ser organizado em três grupos principais. O primeiro grupo é composto por soluções leves e acessíveis, como o BubbleBreather, que priorizam simplicidade tecnológica, acesso rápido e execução em navegador. O segundo grupo é formado por soluções voltadas ao engajamento e à adesão ao tratamento, como o PlayPhysio, que utiliza um dispositivo IoT para tornar os exercícios respiratórios mais atrativos, especialmente para o público infantil. O terceiro grupo envolve soluções com maior maturidade clínica e comercial, como o ACPlus Respiratory Assessment e o OmniFlow, que integram dispositivos respiratórios e recursos de análise profissional, porém com forte dependência do contexto regulatório e de implantação estadunidense.

Apesar das contribuições dessas soluções, a proposta do I Blue It 6.0 busca reunir jogo sério ativo, arquitetura multimodal, dispositivo IoT próprio, monitoramento por SpO2, ajuste dinâmico e dashboard clínico. A denominação I Blue It 6.0 identifica a proposta de evolução, não uma release formal ou clinicamente validada. A comparação distingue o diferencial pretendido da implementação experimental atualmente disponível.

Nesse contexto, o I Blue It 6.0 busca investigar uma integração entre exergame respiratório, dispositivo dedicado, monitoramento de saturação e análise dos dados. O diferencial pretendido é ampliar rastreabilidade e apoio à decisão profissional; eventual ganho de segurança fisiológica permanece hipótese a validar. A melhoria desenvolvida permite acompanhar a aquisição e a integridade dos sinais, estimar BPM e SpO₂ em caráter experimental e consultar séries fisiológicas associadas às execuções. A integração ao Flow Psicofisiológico foi trabalhada por meio do Mixer, sem alteração do vetor de observações do modelo ONNX. A arquitetura multimodal existente serve de base à solução; a contribuição específica deste trabalho continua sendo a extensão da oximetria no PITACO e sua integração ao ecossistema I Blue It. As descrições das demais soluções foram mantidas como levantamento histórico do benchmark.

---

## 1.4 Público-Alvo

O sistema terá dois públicos principais:

Paciente em reabilitação respiratória: crianças e adultos que realizam exercícios terapêuticos respiratórios com acompanhamento profissional.

Profissional de saúde: fisioterapeutas respiratórios, fisioterapeutas clínicos, pneumologistas e demais especialistas que acompanham a sessão dos pacientes, definem parâmetros terapêuticos e analisam os resultados.

---

## 1.5 Objetivos do Projeto

### Objetivo Geral

O projeto se propõe a desenvolver funções de hardware e software para coletar, qualificar e disponibilizar dados de oximetria durante as sessões. O objetivo é investigar se esses dados podem apoiar monitoramento e decisão profissional sem substituir julgamento clínico. A proposta inclui integrar um sensor SpO2 ao PITACO, preparar o dashboard e, após validação da medição e aprovação da política, estudar sua utilização pelo DeepDDA. Recomendações ou ações de pausa/interrupção permanecem planejadas e dependem de supervisão, critérios clínicos, replay e testes ponta a ponta.

---

### Objetivos Específicos

Tendo em vista a problemática apresentada, este projeto tem como fim sanar as lacunas identificadas e, ao final, entregar um sistema biomédico mais completo. Baseando-se nisso, segue abaixo os objetivos a serem tratados:

- Integrar o hardware existente do PITACO ao sensor de oximetria para monitoramento fisiológico complementar, contemplando aquisição dos sinais PPG RED/IR, detecção de contato, qualificação inicial por SQI e processamento para estimativas de BPM e SpO₂. A calibração da SpO₂ permanece necessária para uso fisiológico validado.
- Atualizar a integração com o módulo de ajuste dinâmico de dificuldade por inteligência artificial (DeepDDA) para suportar o novo parâmetro de oximetria por meio do Mixer, com controle de origem, qualidade e elegibilidade dos dados. A integração foi desenvolvida em caráter experimental, preservando as entradas do modelo ONNX; sua utilização clínica depende de validação da medição e da política de segurança.
- Atualizar o dashboard clínico para exibir e permitir a análise conjunta de dados respiratórios, estimativas de BPM e SpO₂ demonstrativa, sinais PPG RED/IR e resultados de desempenho associados às execuções, preservando as funcionalidades existentes. As telas Resultados e Comparativos constituem a implementação atual; análise conjunta não implica correlação estatística comprovada.
- Registrar as decisões tomadas pelo DeepDDA, incluindo estado observado, ação selecionada, recompensa, parâmetros alterados e estado resultante. **Atendimento parcial:** foram desenvolvidos mecanismos de instrumentação e diagnóstico das regras e recompensas; a persistência integral por decisão permanece como objetivo não concluído.
- Validar o comportamento do DeepDDA com dados reais e simulados de SpO₂, verificando cenários de manutenção, redução de dificuldade, pausa e interrupção da sessão. **Atendimento parcial:** houve experimentação com sinais PPG físicos, estimativas demonstrativas e regras do Mixer; a validação com SpO₂ de referência e o conjunto integral de cenários permanecem necessários.

---

## 1.6 Métricas de Sucesso (KPIs)

As métricas de sucesso originalmente estipuladas continuam sendo a referência do projeto. A tabela abaixo explicita os critérios de avaliação e seu estado na revisão de 01/12/2026; as metas não avaliadas ou não alcançadas não são substituídas por resultados de ensaios posteriores. A formulação histórica integral encontra-se na [RFC v1.5, seção 1.6](RFC_v1.5_original.md#16-m%C3%A9tricas-de-sucesso-kpis).

| ID | Métrica de sucesso / critério de avaliação | Estado de atendimento |
|---|---|---|
| KPI01 | Registro correto das sessões com dados do módulo de oximetria associados, preservando as funcionalidades existentes. Na implementação, verificar por execução de fase o vínculo com paciente, `clientRunId`, `flowDataDevicesId` e correspondência das quatro séries (fluxo, BPM, SpO₂ DEMO e RED/IR). Comparar também a velocidade com o sistema anterior, em condições equivalentes. | Parcial: gravação de uma execução documentada no Marco 04; integração Unity na PR #14. Comparação sistemática de desempenho não demonstrada. |
| KPI02 | Desempenho do módulo de decisão medido por tarefa, classes, dataset, oráculo e custo de erro previamente definidos. A antiga meta genérica de 85% permanece suspensa até essa definição. | Não avaliado integralmente; não há avaliação do novo parâmetro em modelo ONNX atualizado. |
| KPI03 | Ajuste dinâmico de dificuldade com atraso de até 800 ms durante a sessão, ao utilizar a IA de monitoramento fisiológico. Medir a partir da disponibilização da entrada elegível até a aplicação observável do ajuste, registrando o ambiente e a origem do dado. | Meta original preservada; não comprovada para a nova oximetria. |
| KPI04 | Tempo de resposta do sistema inferior a 800 ms para feedback em gameplay. Medir do evento de entrada até o feedback correspondente, distinguindo o controle respiratório da atualização dos estimadores ópticos e registrando atrasos de fila. | Meta original preservada; sem benchmark sistemático. O ensaio de bancada registra um stall de 4,70 s na Unity, não equivalente à medição desta métrica. |
| KPI05 | Adição dos dados obtidos pelo módulo de oximetria ao dashboard, preservando os dados existentes e o tempo de resposta anterior. Verificar disponibilidade das novas séries em Resultados e Comparativos e comparar latência com a versão anterior sob o mesmo volume de dados e condições de acesso. | Parcial: visualizações implementadas; comparação controlada de latência ainda não registrada. |
| KPI06 | Erro e concordância da SpO₂ avaliados contra referência identificada, usando MAE, viés, limites de concordância e critérios aprovados antes da coleta. | Não avaliado; SpO₂ atual é DEMO, sem calibração. |
| KPI07 | Percentual de decisões do DeepDDA registradas corretamente com estado observado, ação, recompensa e parâmetros alterados. Calcular decisões com registro completo dividido pelo total de decisões observadas, com identificação temporal e vínculo à execução. | Parcial: instrumentação existe; persistência integral por decisão e percentual não demonstrados. |
| KPI08 | Tempo inferior a 800 ms entre a disponibilização de uma estimativa válida de SpO₂ e sua disponibilidade para o fluxo de decisão do DeepDDA/Mixer, medido por timestamps correlacionados. Registrar separadamente a latência de aquisição e formação da janela PPG (aproximadamente 8 s); essa janela não é o tempo de transporte da estimativa já produzida. A meta histórica era captura da SpO₂ válida até o DeepDDA. | Meta temporal preservada e fronteiras explicitadas; não avaliada com SpO₂ calibrada e elegível. |
| KPI09 | Tempo entre decisão do DeepDDA e aplicação da ação no jogo inferior a 800 ms; correlacionar evento de decisão e confirmação da ação. | Meta original preservada; não avaliada quantitativamente nesta melhoria. |
| KPI10 | Percentual de cenários simulados em que o sistema reduz dificuldade para SpO₂ inferior a 95%, segundo a política experimental original. Medir cenários com ação esperada observada sobre total de cenários aplicáveis. | Regras experimentais desenvolvidas; percentual e validade clínica não demonstrados. |
| KPI11 | Percentual de cenários simulados em que o sistema pausa/interrompe para SpO₂ inferior a 89%, segundo a política experimental original. Medir cenários com ação esperada observada sobre total de cenários aplicáveis. | Regras experimentais desenvolvidas; percentual e validade clínica não demonstrados. |
| KPI12 | Meta de 100% de associação correta dos dados do PITACO ao paciente, sessão/execução e decisão da IA. Avaliar separadamente (a) execuções com séries vinculadas corretamente ao paciente e à fase e (b) decisões da IA vinculadas corretamente à execução e aos dados utilizados. | Parcial: vínculo por execução implementado no backend; associação por decisão não concluída. Não há comprovação de 100% para o conjunto de execuções. |

Os valores de 95% e 89% nos KPI10 e KPI11 pertencem aos cenários simulados da política experimental, não representam limites clínicos validados nem autorização para utilizar SpO₂ DEMO em decisões assistenciais. A implementação bloqueia esse uso em builds comuns, mantendo a experimentação restrita ao Editor/Development.

#### Indicadores complementares de engenharia

A implementação introduziu mecanismos que permitem acompanhar a integridade da aquisição, a publicação de estimativas e a persistência das novas séries. Os seguintes indicadores complementam os KPIs originais; seus resultados registrados não constituem metas retrospectivas nem validam a fisiologia.

| Indicador complementar | Método | Evidência disponível |
|---|---|---|
| Integridade inicial PPG | Janelas com G1 PASS / janelas G1 avaliadas; discriminar motivos de reprovação. | 30/34 janelas no ensaio de 22/11/2026. PASS indica integridade inicial, não qualidade fisiológica garantida. |
| Publicação de BPM | Estimativas publicadas / tentativas de cálculo. | 315/338 tentativas no mesmo ensaio. Não equivale a acurácia de BPM. |
| Continuidade da comunicação | Contadores de JSON inválido, amostras inválidas e descartes, com observação de atrasos de fila. | Zero nas categorias relatadas naquele ensaio; não constitui garantia geral de ausência de perdas. |
| Integridade e disponibilidade das séries persistidas | Comparar as quatro séries capturadas, o JSON de envio e os registros consultados, considerando nulos, omissões e vínculo por execução. | Marco 04 documenta HTTP 201 e as quatro séries em uma execução de engenharia de 23/11/2026; não demonstra taxa global de sucesso. |

Fontes da revisão: [evidências de engenharia](../EVIDENCIAS.md), [consolidação Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md), [PR Unity #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), [Marco 04 backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md) e [Marco 04 frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md). Os resultados são provenientes de registros existentes; não foram executados novos ensaios nesta revisão.

---

# 2. Engenharia de Requisitos

Este segmento define o que a melhoria deverá realizar para investigar novas formas de monitoramento e apoio à segurança no I Blue It. Os dados atualmente disponíveis são insuficientes para autorizar o uso do módulo de IA em decisões fisiológicas; primeiro são necessários medição válida, rastreabilidade, política aprovada e supervisão profissional.

Sendo assim, a melhoria abrange duas frentes: adicionar a coleta qualificada de SpO2 ao PITACO e preparar os ajustes necessários para que o ecossistema possa consumir esse dado. O uso pela IA, os alertas e qualquer pausa/interrupção dependem antes de validade da medição, política aprovada, supervisão e testes. O objetivo é apoiar a adequação da sessão; não se assume que o protótipo já garanta segurança ou dificuldade clínica apropriada.

O projeto tem como premissa que o software I Blue It já possui uma base funcional composta por jogo sério, dispositivos IoT para captura respiratória, armazenamento de dados, calibração por inteligência artificial e acompanhamento por profissional. Sendo assim, os requisitos estipulados abaixo descrevem as funcionalidades necessárias para a integração do novo módulo proposto de oximetria ao sistema existente.

Nesta revisão, o módulo de oximetria (módulo SpO₂ na proposta original) compreende a aquisição e qualificação inicial no firmware e o processamento, controle de elegibilidade e apresentação na Unity, com persistência e consulta pelos serviços existentes. As especificações são normativas; o estado de atendimento é registrado separadamente. A condição **implementado** indica código localizado e não certificação clínica; **experimental** indica comportamento demonstrativo ou restrito a testes; **parcial** indica atendimento incompleto; **pendente** indica comportamento original não demonstrado; **legado** indica comportamento anterior preservado, sem revalidação integral. A integração de gravação Unity permanece na [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), aberta e em rascunho na data de corte de 01/12/2026.

---

## 2.1 Personas

As personas são fictícias e representam necessidades dos usuários, não resultados de eficácia clínica observados nesta melhoria.
### Persona 1 — Ana Clara, paciente em reabilitação respiratória

**Contexto:**  
Ana Clara, uma criança de 12 anos, realiza sessões de fisioterapia respiratória por possuir problemas respiratórios. Ela apresentava dificuldade em manter a constância dos exercícios, considerando o tratamento repetitivo e cansativo. Durante as sessões, passou a utilizar o jogo I Blue It com acompanhamento de um fisioterapeuta, com a expectativa de tornar os exercícios mais motivadores.

**Objetivos:**  
- Proporcionar os exercícios respiratórios de uma forma mais lúdica e motivadora.
- Receber feedback visual durante a sessão de tratamento.
- Conseguir completar os níveis e desafios do jogo sem sentir-se excessivamente desconfortável.
- Evoluir gradualmente a dificuldade, conforme sua melhora na capacidade respiratória.

**Principais dificuldades:**  
- Perde a motivação quando os exercícios são repetitivos.
- Em exercícios longos pode apresentar fadiga ou desconforto.
- Não possui sensibilidade necessária para perceber quando está realizando esforço excessivo.
- Dependente da orientação de um profissional para realizar adequadamente os exercícios propostos.

---

### Persona 2 — Dr. Marcos, fisioterapeuta respiratório

**Contexto:**  
Dr. Marcos atua em uma clínica voltada ao tratamento fisioterápico, na área respiratória, onde acompanha pacientes com diferentes quadros clínicos. Ele faz uso de ferramentas de apoio em vista de tornar os seus tratamentos mais motivadores e lúdicos, assim o auxiliando na aplicação do tratamento, acompanhamento e evolução dos pacientes ao longo das sessões.

**Objetivos:**  
- Configurar parâmetros para exercício seguindo o perfil clínico do paciente.
- Acompanhar os dados respiratórios e fisiológicos em tempo de execução da sessão.
- Visualizar histórico do paciente analisando seu desempenho e evolução.
- Identificar sinais de alerta, tais como queda de saturação, fadiga ou baixo resultado ao exercício.
- Utilizar os dados obtidos e processados pelo sistema como apoio na tomada de decisão.

**Principais dificuldades:**  
- Necessita acompanhar simultaneamente a execução respiratória do paciente, suas condições fisiológicas e seu desempenho no jogo.
- Necessita de dados objetivamente organizados e claros para sua avaliação de evolução e tomada de decisão.
- Precisa evitar que o paciente seja submetido a esforços inadequados.
- Precisa ajustar a dificuldade do exercício de maneira a não interromper a sessão.

---

## 2.2 Casos de Uso Principais

Considerando o estado atual em que o software se encontra, com suas inúmeras funcionalidades e aprimoramentos de cada versão, foram abstraídas as suas principais funções e características para a criação de dois fluxos, consistindo, em primazia, uma abstração geral sobre o modelo atual do sistema I Blue It, e posteriormente uma derivação para fins comparativos, contendo este as principais mudanças e impactos no fluxo que a melhoria se propõe a realizar.

Para o estado de referência do software anterior à melhoria, foram elencadas as seguintes funcionalidades. Os UC01–UC12 descrevem a base legada, com complementações apenas nos casos afetados pela extensão; sua preservação não significa revalidação integral de todas as funções preexistentes.

### UC01 — Cadastrar/Selecionar Paciente

**Objetivo:** Identificar paciente que realizará a sessão terapêutica.

**Descrição:**
O sistema permite que o profissional de saúde cadastre o paciente caso seja novo, ou permite a seleção de um paciente previamente cadastrado. Essa funcionalidade tem como fim associar os pacientes às sessões do jogo e seus dados, tais como calibrações, dados respiratórios, histórico e resultados.

---

### UC02 — Capturar dados respiratórios (via PITACO)

**Objetivo:** Receber os dados fisiológicos necessários para a realização do jogo.

**Descrição:**
O sistema permite que o paciente, por meio do dispositivo PITACO, tenha seus dados fisiológicos sensoriados e monitorados. Essa funcionalidade tem como fim capturar os dados necessários para a realização de todas as operações do sistema.

---

### UC03 — Calibrar Respiração

**Objetivo:** Calibrar o sistema baseando-se na fisiologia do paciente.

**Descrição:**
O sistema permite que o paciente, adjunto ao profissional de saúde, calibrem e preparem o ambiente para a realização dos exercícios. Essa funcionalidade tem como objetivo adequar e preparar o software para realizar o exercício ao paciente.

---

### UC04 — Configurar Sessão Terapêutica

**Objetivo:** Preparar a sessão com o exercício terapêutico adequado ao paciente.

**Descrição:**
O sistema permite que o profissional de saúde configure a sessão terapêutica a ser executada. Essa configuração se caracteriza por poder envolver desde a preparação do paciente, escolha do modo de jogo até a definição de parâmetros para a realização da atividade.

---

### UC05 — Executar Minigame

**Objetivo:** Realizar o exercício terapêutico com os minijogos existentes 

**Descrição:**
O sistema permite que o paciente realize a sessão de exercício terapêutico em um dos minigames existentes, no qual utiliza-se de sua respiração no instrumento PITACO para controlar as ações de cada nível. Desse modo, buscando exercitar o paciente de maneira lúdica. 

---

### UC06 — Executar Game Plataforma

**Objetivo:** Realizar o exercício terapêutico com o jogo de plataforma

**Descrição:**
O sistema permite que o paciente realize a sessão de exercício terapêutico do game de plataforma, no qual utiliza-se de sua respiração no instrumento PITACO para controlar um personagem verticalmente, assim o fazendo desviar de obstáculos que aparecem para completar o nível. Desse modo, buscando exercitar o paciente de maneira lúdica. 

---

### UC07 — Personalizar Fases ou Níveis

**Objetivo:** Personalizar as fases para adequar ao perfil, fisiologia e evolução do paciente

**Descrição:**
O sistema permite que o profissional da saúde personalize as fases para conter o tamanho e desafios adequados ao caso clínico do paciente. Esta funcionalidade permite a alteração dos níveis, fases e desafios do jogo de plataforma.

---

### UC08 — Acompanhar Sessão

**Objetivo:** Permitir supervisão por parte do profissional de saúde sobre a atividade terapêutica.

**Descrição:**
O sistema permite que o profissional de saúde acompanhe a realização da sessão terapêutica. Assim, possibilitando observar o andamento e desempenho da execução do paciente, permitindo a tomada de decisões durante ou breve após a sessão. O HUD ampliado apresenta o estado da aquisição óptica e as estimativas de BPM e SpO₂ DEMO, atuais e médias móveis visuais de até 60 s. Leituras indisponíveis ou retidas visualmente não constituem novas medições clínicas.

---

### UC09 — Ajustar Dificuldade Dinamicamente

**Objetivo:** Adequar a dificuldade do jogo à capacidade e ao desempenho do paciente.

**Descrição:**
O sistema ajusta a dificuldade da atividade em tempo de execução do exercício terapêutico, adequando-se ao desempenho do paciente. Esse ajuste se caracteriza por envolver mudanças em parâmetros do jogo, tais como obstáculos, velocidade, alvos ou nível de desafio. A extensão fornece uma integração experimental da oximetria ao Mixer e às regras/recompensas do DeepDDA, com controle de elegibilidade. O modelo ONNX mantém suas observações legadas; a SpO₂ DEMO não pode acionar regras assistenciais em builds comuns.

---

### UC10 — Registrar Histórico de Sessão

**Objetivo:** Armazenar dados da sessão fisioterápica para avaliação futura.

**Descrição:**
O sistema registra os dados gerados durante a sessão, tais como calibração, desempenho e dados respiratórios capturados. Esses dados constituem o histórico do paciente, podendo ser consultados posteriormente pelo profissional da saúde. A extensão registra também as séries de fluxo, BPM, SpO₂ DEMO e PPG RED/IR, associadas ao paciente e à execução da fase. O backend está consolidado e o envio Unity integra a PR #14; a recuperação integral após pausa e o histórico individual de decisões da IA não estão demonstrados.

---

### UC11 — Consultar Dados / Relatórios

**Objetivo:** Disponibilizar informações obtidas anteriormente para acompanhamento do avanço clínico.

**Descrição:**
O sistema permite que o profissional da saúde consulte os dados e relatórios obtidos das sessões já realizadas. Essa funcionalidade auxilia o profissional na análise da evolução do paciente e tomada de decisões eventuais envolvendo o tratamento. Na extensão, as telas Resultados e Comparativos permitem consultar as séries por execução e filtros de fase/nível, com indicação da natureza demonstrativa da SpO₂. As estimativas não são diagnóstico nem medida clínica validada.

---

### UC12 — Interromper Sessão

**Objetivo:** Garantir soberania do profissional da saúde sobre a sessão terapêutica.

**Descrição:**
O sistema permite que o profissional da saúde interrompa a sessão quando achar necessário. Essa ocorrendo por decisão clínica exclusiva do profissional da saúde, baseada em sua experiência e supervisão sobre o paciente em casos onde o paciente possa estar demonstrando desconforto, dificuldade na execução ou necessidade do encerramento da sessão de terapia.

---

Logo abaixo consta o diagrama de tais casos de uso e suas respectivas correlações: 

<img width="3404" height="4328" alt="image" src="https://github.com/user-attachments/assets/cef341ac-0b1d-4151-b5bc-1792789c4cc3" />

Já para a versão melhorada foram acrescentados os casos referentes ao novo módulo de oximetria, mantendo os objetivos originais e distinguindo a implementação atual das funcionalidades ainda condicionadas à validação.

### UC13 — Capturar Dados Respiratórios e PPG via PITACO Ampliado

**Objetivo:** Ampliar a coleta de dados fisiológicos do paciente, integrando ao PITACO os sinais respiratórios e ópticos necessários à estimativa de oximetria.

**Descrição:**
O PITACO ampliado adquire o sinal respiratório e os pares PPG RED/IR do sensor óptico, detecta contato e realiza a avaliação inicial G1 no firmware. Os dados e metadados são transmitidos diretamente à Unity por USB/serial JSONL. As estimativas de BPM e SpO₂ são produzidas na Unity; a SpO₂ atual é demonstrativa, não calibrada.

**Atendimento:** Implementado em caráter experimental; a variante física e o binário usado em cada ensaio devem ser identificados.

---

### UC14 — Qualificar e Processar Sinais Brutos

**Objetivo:** Avaliar a integridade e a elegibilidade dos dados ópticos e produzir estimativas para monitoramento e análise.

**Descrição:**
O firmware avalia contato e integridade inicial pelo SQI Gate 01, preservando os sinais brutos adquiridos. A Unity verifica contato, G1 vigente, continuidade e frescor temporal, processa as janelas PPG e publica estimativas de BPM e SpO₂ DEMO quando os respectivos critérios são satisfeitos. A reprovação suspende ou invalida estimativas; não implica reconstrução do sinal nem condição fisiológica crítica.

**Atendimento:** Parcial: G1 e estimadores experimentais implementados; qualidade fisiológica integral e calibração clínica não demonstradas.

---

### UC15 — Registrar Dados de Oximetria

**Objetivo:** Armazenar as novas séries fisiológicas para consulta histórica e análise posterior, junto aos dados respiratórios existentes.

**Descrição:**
A captura por execução da fase contempla fluxo respiratório, BPM, SpO₂ DEMO e PPG RED/IR, com timestamps, estados de qualidade e identificação da execução. A Unity prepara JSON local e envio HTTPS; a API valida o contrato e armazena as séries vinculadas ao resultado existente, com controle de reenvio. O histórico pode ser consultado no Health InfoCharts.

**Atendimento:** Parcial na integração consolidada: backend e frontend em main; gravação Unity na PR #14. Marco 04 documenta uma execução persistida, não validação geral nem clínica.

---

### UC16 — Emitir Alerta de Segurança

**Objetivo:** Alertar o profissional da saúde sobre possíveis riscos fisiológicos e distinguir indisponibilidade técnica da medição.

**Descrição:**
A implementação atual sinaliza estados de desconexão, contato inadequado, G1 inválido e indisponibilidade de estimativas por HUD e diagnósticos. A identificação de risco fisiológico e emissão de alertas clínicos por limite personalizado permanecem objetivos da proposta, condicionados à medição validada e política aprovada. Regras experimentais da Unity não autorizam alarmes assistenciais.

**Atendimento:** Parcial: sinalização técnica e mecanismos experimentais; alertas clínicos validados não demonstrados.

---

### UC17 — Pausar/Interromper Sessão por Risco Fisiológico

**Objetivo:** Proteger o paciente durante a sessão, interrompendo a atividade quando houver situação de risco identificada por critérios clínicos aprovados.

**Descrição:**
O profissional mantém autoridade sobre pausa e interrupção. A proposta prevê recomendações ou ações automáticas quando dados fisiológicos válidos e política aprovada indicarem risco; a retomada deve ser autorizada pelo terapeuta. A implementação desenvolvida dispõe de mecanismos experimentais de regras, recompensas e pausa no Mixer, mas a perda de contato ou reprovação G1 suspende a estimativa e não deve ser confundida com risco clínico confirmado. A SpO₂ DEMO não pode acionar decisões clínicas.

**Atendimento:** Experimental e pendente de validação: não demonstrada a política clínica completa de pausa/interrupção/retomada com o novo sensor.

****

Abaixo pode-se ver o diagrama histórico com a melhoria proposta na v1.5. Ele permanece como referência do planejamento, incluindo as funções clínicas condicionadas; não representa sozinho o comportamento operacional atual:

<img width="3284" height="5128" alt="image" src="https://github.com/user-attachments/assets/9f41649e-9723-4fd5-8456-7e1de6a08285" />

**Complemento — casos de uso afetados pela implementação atual:**

```mermaid
flowchart LR
    P[Paciente] --> UC13[UC13 Capturar fluxo e PPG]
    UC13 --> UC14[UC14 Qualificar e processar]
    UC14 --> UC08[UC08 Acompanhar no HUD]
    UC14 --> UC15[UC15 Registrar séries por execução]
    UC15 --> UC10[UC10 Histórico]
    UC10 --> UC11[UC11 Consultar Resultados e Comparativos]
    T[Profissional da saúde] --> UC08
    T --> UC11
    T --> UC12[UC12 Interromper manualmente]
    UC14 --> UC16[UC16 Sinalização técnica]
    UC14 -.-> M[Bridge e Mixer experimental]
    M -.-> UC09[UC09 Ajuste dinâmico legado]
    UC16 -.-> UC17[UC17 Política clínica condicionada]
    T -.-> UC17
```

As linhas tracejadas representam integração experimental ou comportamentos clínicos condicionados, não comprovação de intervenção clínica. O UC15 inclui envio Unity na PR #14. Os diagramas de fluxo e C4 serão reconciliados nos capítulos 3 e 5.

---

## 2.3 Requisitos Funcionais (RF)

  Em vista dos trabalhos já realizados e documentados das versões passadas do software I Blue It, esta proposta de melhoria não se atém aos requisitos funcionais da versão atual do software, e sim apenas aos pertinentes a sua melhoria, nisto consistindo na integração do módulo de monitoramento de SpO2 para apoiar a segurança fisiológica durante as sessões de reabilitação respiratória, os quais estão presentes logo abaixo.
  Para distinguir a melhoria do sistema preexistente, mantém-se a denominação módulo SpO₂ (módulo de oximetria), cuja responsabilidade abrange a aquisição e qualificação inicial de PPG no firmware e o processamento e estimativas na Unity. O SQI avalia a integridade do sinal; não corrige nem reconstrói a forma de onda. Os serviços de persistência e consulta integram o ecossistema I Blue It. Os identificadores originais são preservados; a coluna de atendimento não substitui a especificação nem elimina requisitos não concluídos.  

| ID | Requisito Funcional | Atendimento na revisão v1.6 |
|---|---|---|
| RF01 | O sistema deve permitir que o sensor SpO2 seja conectado ao sistema, sem interromper ou comprometer funcionalidades existentes. | Parcial — integração presente; regressão integral não demonstrada. |
| RF02 | O sistema deve permitir que o módulo de oximetria disponibilize os dados aos componentes pertinentes do I Blue It durante a sessão, respeitando os contratos, a origem, a qualidade e a elegibilidade de cada dado. | Parcial — Unity e caminho experimental Mixer; envio remoto na PR #14. |
| RF03 | O sistema deve permitir que o software I Blue It receba dados do módulo SpO2 em tempo real. | Implementado — recepção USB/serial direta na Unity; latência global não comprovada. |
| RF04 | O sistema deve permitir que o módulo de oximetria detecte o contato óptico do sensor com o paciente e informe sua perda ou recuperação. | Experimental — detector de contato implementado. |
| RF05 | O sistema deve permitir que o módulo de oximetria avalie a qualidade dos sinais PPG mediante critérios de integridade, contato e validade temporal, distinguindo integridade inicial de qualidade fisiológica. | Parcial — Gate 01 implementado; avaliação fisiológica integral pendente. |
| RF06 | O sistema deve permitir que o módulo de oximetria invalide ou suspenda estimativas obtidas de sinais inadequados, sem descartar automaticamente os dados brutos destinados à rastreabilidade. | Parcial — bloqueio e preservação RAW implementados; validação fisiológica pendente. |
| RF07 | O sistema deve permitir que o módulo de oximetria acompanhe estimativas de saturação durante o jogo, identifique explicitamente as demonstrativas e condicione o uso clínico à calibração e validação. | Experimental — SpO₂ DEMO. |
| RF08 | O sistema deve permitir que o terapeuta configure o limite mínimo de saturação sanguínea. | Pendente — configuração personalizada não demonstrada. |
| RF09 | O sistema deve permitir que o módulo SpO2 compare a saturação sanguínea obtida com o limite definido pelo terapeuta. | Pendente — limiares de teste não equivalem a configuração individual. |
| RF10 | O sistema deve permitir que o módulo SpO2 alerte o software I Blue It quando a saturação sanguínea estiver abaixo do limite definido. | Experimental — regras de teste; alerta clínico validado pendente. |
| RF11 | O sistema deve permitir que o módulo de oximetria sinalize desconexão ou perda de telemetria, distinguindo-as da ausência de contato óptico. | Parcial — estados e diagnósticos técnicos; alerta clínico não demonstrado. |
| RF12 | O sistema deve permitir sinalizar mau posicionamento, suspender estimativas inadequadas e orientar reposicionamento. A pausa da sessão por falha de medição permanece condicionada à política aprovada e à supervisão profissional. | Parcial — detecção e interface; política de pausa por mau posicionamento não demonstrada. |
| RF13 | O sistema deve permitir que o módulo de oximetria registre séries temporais de SpO₂, BPM, PPG RED/IR e fluxo respiratório por execução da fase, preservando a natureza demonstrativa e os metadados pertinentes. | Parcial — backend implementado e integração de gravação Unity na PR #14. |
| RF14 | O sistema deve permitir registrar ou consultar o menor valor de SpO₂ por sessão ou execução, identificando a natureza da medição e excluindo entradas inválidas do cálculo. | Parcial — resumo mínimo técnico por execução na API; mínimo clínico de sessão não demonstrado. |
| RF15 | O sistema deve permitir que o módulo SpO2 registre eventos de queda de SpO2. | Pendente — eventos clínicos persistentes de queda não demonstrados. |
| RF16 | O sistema deve permitir registrar eventos de falha ou perda de sinal do módulo de oximetria, com estados, motivos e referências temporais para diagnóstico e rastreabilidade. | Parcial — logs e metadados técnicos; histórico completo de eventos não demonstrado. |
| RF17 | O sistema deve permitir que o módulo SpO2 recomende pausa ao terapeuta quando houver risco fisiológico ao paciente. | Experimental — mecanismos de teste; recomendação clínica validada pendente. |
| RF18 | O sistema deve permitir que o módulo SpO2 pause automaticamente a sessão no software I Blue It caso a saturação sanguínea esteja em condição crítica. | Experimental — mecanismos de pausa/regras de teste; uso clínico com novo sensor não demonstrado. |
| RF19 | O sistema deve permitir que o terapeuta autorize a retomada da sessão após normalização da SpO2. | Pendente — retomada clínica específica não demonstrada. |
| RF20 | O sistema deve permitir que o software I Blue It apresente o estado do monitoramento, as estimativas atuais de BPM e SpO₂ DEMO e o histórico móvel visual de até 60 segundos, distinguindo dados atuais, indisponíveis e retidos. | Implementado em caráter experimental — HUD. |
| RF21 | O sistema deve permitir que o terapeuta visualize os dados do módulo de oximetria durante a sessão no jogo e após sua execução no Health InfoCharts. | Parcial — HUD e web presentes; integração Unity de envio em branch. |
| RF22 | O sistema deve permitir gerar um resumo das séries fisiológicas por execução ou sessão para consulta, identificando valores demonstrativos, indisponibilidade e limitações. | Implementado — resumo técnico por execução na API; resumo clínico integral não demonstrado. |
| RF23 | O sistema deve permitir associar as novas séries aos dados existentes do paciente e da execução da fase, preservando o vínculo ao resultado registrado pelo I Blue It. | Parcial — vínculo no backend e PR Unity #14; vínculo clínico ampliado não concluído. |
| RF24 | O sistema deve permitir que o terapeuta consulte registros fisiológicos anteriores e selecione as séries disponíveis por execução. | Implementado — APIs e frontend; depende de dados enviados e autorização. |
| RF25 | O sistema deve permitir que dados de oximetria elegíveis sejam disponibilizados ao fluxo de ajuste dinâmico DeepDDA por meio do Bridge e Mixer, condicionando uso clínico da SpO₂ à validação e à política aprovada. | Experimental — caminho indireto; SpO₂ DEMO inelegível para uso assistencial. |
| RF26 | O sistema deve permitir que, em caso de eventuais pausas, os dados fisiológicos até então captados não sejam perdidos e possam ser recuperados. | Parcial — persistência local na PR #14; recuperação específica após pausas não demonstrada. |
| RF27 | O módulo DeepDDA deve considerar dados de desempenho do jogo, dados respiratórios e dados de SpO2 para compor o estado observado do paciente. | Pendente — modelo ONNX mantém 16 observações legadas. |
| RF28 | O módulo DeepDDA deve decidir entre manter, aumentar ou reduzir a dificuldade do jogo com base no estado observado. | Legado — decisões existentes; novo parâmetro não validado. |
| RF29 | O módulo DeepDDA deve recomendar pausa ou interrupção quando os dados fisiológicos indicarem condição de risco. | Pendente — recomendação por risco com novo sensor validado não demonstrada. |
| RF30 | O sistema deve registrar cada decisão tomada pelo DeepDDA, incluindo estado observado, ação escolhida, parâmetros alterados, recompensa calculada e horário da decisão. | Parcial — instrumentação; persistência individual integral não demonstrada. |
| RF31 | O sistema deve aplicar no jogo as ações de ajuste de dificuldade decididas pelo DeepDDA. | Legado — aplicação das ações existentes; extensão clínica não demonstrada. |
| RF32 | O sistema deve permitir rastrear os parâmetros do jogo antes e depois de cada ajuste realizado pela IA. | Pendente — snapshots persistentes não localizados. |
| RF33 | O sistema deve calcular ou registrar a recompensa associada à decisão tomada pela IA. | Parcial — recompensas legadas e instrumentação experimental. |
| RF34 | O sistema deve armazenar o estado resultante após a aplicação da ação da IA. | Pendente — armazenamento do estado resultante não demonstrado. |
| RF35 | O sistema deve permitir que o firmware adquira e transmita pares PPG RED/IR e seus metadados de aquisição, juntamente com os dados respiratórios. | Implementado — aquisição e JSONL no firmware. |
| RF36 | O sistema deve permitir que a Unity calcule estimativas de BPM a partir do canal óptico IR, publicando apenas estimativas que satisfaçam os critérios do processamento. | Experimental — autocorrelação IR; acurácia fisiológica não validada. |
| RF37 | O sistema deve permitir preservar os pares PPG RED/IR adquiridos mesmo quando uma estimativa for invalidada, sinalizando eventuais omissões e respeitando os limites do contrato de armazenamento. | Parcial — RAW no firmware e contrato backend; gravação Unity na PR #14. |
| RF38 | O sistema deve permitir reenviar os dados de uma execução sem criar registros duplicados indevidos, identificando-a por clientRunId e validando a identidade da execução. | Parcial — idempotência no backend e reenvio Unity em branch; índice efetivo do Atlas não verificado. |
| RF39 | O sistema deve permitir que o terapeuta compare historicamente as séries e resumos disponíveis por execução, com filtros de fase e nível no Health InfoCharts. | Implementado — Resultados e Comparativos, em escopo técnico. |

---

## 2.4 Requisitos Não Funcionais (RNF)

Os requisitos não funcionais descritos nesta seção seguem o mesmo princípio descrito nos Funcionais, onde o foco para elencá-los foi ter em mente a solução e o que ela alterará no modelo atual, porém agora estipulando métricas qualitativas de desempenho, segurança, confiabilidade, usabilidade, compatibilidade e manutenção que devem ser atendidas pela melhoria proposta.

| ID | Categoria | Requisito Não Funcional | Atendimento na revisão v1.6 |
|---|---|---|---|
| RNF01 | Compatibilidade | O módulo SpO2 deve ser integrado ao software I Blue It sem comprometer as funcionalidades já existentes no software ou hardware. | Parcial — regressão completa não demonstrada. |
| RNF02 | Modularidade | O módulo de oximetria deve separar responsabilidades de aquisição/qualificação no firmware, processamento e interface na Unity e persistência/consulta nos serviços, permitindo manutenção sem alterações desnecessárias do núcleo do I Blue It. | Implementado em código; integrações seguem limites documentados. |
| RNF03 | Interoperabilidade | O módulo deve utilizar contratos definidos para comunicação USB/serial JSONL entre firmware e Unity e JSON/HTTPS entre Unity, API e frontend, preservando compatibilidade legada. | Implementado nos contratos; gravação Unity na PR #14. |
| RNF04 | Desempenho | A atualização de estimativas e feedback deve ser compatível com o acompanhamento da sessão, distinguindo aquisição, formação da janela PPG, cálculo, transporte e apresentação, conforme KPIs do capítulo 1. | Parcial — processamento contínuo; latências não avaliadas sistematicamente. |
| RNF05 | Tempo de resposta | Alertas de risco fisiológico devem ser emitidos em tempo adequado à intervenção do terapeuta após validação da medição e política; avisos técnicos devem distinguir falhas de aquisição, contato e comunicação. Medir separadamente as respectivas latências. | Pendente para alertas clínicos; diagnósticos técnicos presentes. |
| RNF06 | Confiabilidade | O módulo deve evitar o uso de leituras inválidas ou instáveis por critérios de contato, integridade inicial G1 e validade das estimativas, sem confundir aprovação técnica com validade fisiológica; observar RNF25. | Parcial — critérios técnicos implementados; calibração/qualidade integral pendentes. |
| RNF07 | Robustez | A perda de conexão ou de sinal não deve causar travamento ou encerramento inesperado do jogo; filas e estados de comunicação devem permitir diagnóstico, invalidação e recuperação controlada. | Parcial — filas e estados implementados; robustez integral não comprovada. |
| RNF08 | Segurança fisiológica | O módulo SpO2 deve priorizar a segurança do paciente em relação à continuidade da sessão no jogo. | Princípio preservado; segurança clínica não demonstrada. |
| RNF09 | Segurança operacional | O I Blue It deve ser capaz de sinalizar, pausar ou interromper a sessão em condição fisiológica crítica identificada por medição validada e política aprovada, sem utilizar estimativas demonstrativas para decisões assistenciais. | Pendente para política clínica; mecanismos de teste existentes. |
| RNF10 | Usabilidade | O estado do monitoramento deve ser apresentado de forma clara ao terapeuta, distinguindo conexão, contato, qualidade, disponibilidade, valores atuais e histórico visual. | Implementado em caráter experimental — HUD. |
| RNF11 | Clareza de interface | Avisos técnicos e eventuais alertas clínicos devem ser compreensíveis e distintos; estimativas não calibradas devem ser rotuladas como DEMO, e ausências não devem ser apresentadas como valores válidos. | Parcial — rotulagem e estados técnicos presentes; alertas clínicos pendentes. |
| RNF12 | Rastreabilidade | Os dados fisiológicos devem ser associados ao paciente, à execução e ao momento da coleta, utilizando timestamps, sequência e identificadores aplicáveis; a associação clínica completa permanece exigida. | Parcial — metadados e vínculo por execução; integração Unity em branch. |
| RNF13 | Integridade dos dados | Os novos dados e eventos devem ser armazenados sem sobrescrever ou corromper os registros legados, utilizando validação do contrato e controle de idempotência por execução. | Parcial — contrato e idempotência presentes; eventos clínicos pendentes. |
| RNF14 | Persistência | Os registros fisiológicos devem permanecer disponíveis após o encerramento da execução, com persistência remota e recuperação local de envios malsucedidos, quando aplicável. | Parcial — backend e gravação Unity em branch. |
| RNF15 | Privacidade | Os dados fisiológicos do paciente devem ser tratados como informações sensíveis e não devem ser expostos indevidamente. | Parcial — GameToken delimita conta/grupo; autorização granular e exclusão integral não demonstradas. |
| RNF16 | Manutenibilidade | O código do módulo deve ser modular e organizado, com responsabilidades e contratos documentados para facilitar ajustes, correções e expansões. | Implementado em estrutura; manutenção contínua. |
| RNF17 | Testabilidade | O módulo deve permitir testes com dados simulados e de bancada, incluindo testes host, mocks de API e testes de regressão, sem substituir ensaios no hardware e validação clínica. | Parcial — testes host/API e CI documentados; cobertura integral não demonstrada. |
| RNF18 | Extensibilidade | A estrutura do módulo SpO2 deve ser desenvolvida com foco na modularidade com o fim de permitir futura adaptação para outros sensores fisiológicos, caso necessário. | Princípio preservado; extensão a outros sensores não avaliada. |
| RNF19 | Consistência | Nomenclaturas, unidades, versões de protocolo e identificação de dispositivo devem ser consistentes entre firmware, Unity, API e web, distinguindo PITACO 3.0, identificadores legados 2.4 e estimativas DEMO. | Parcial — coexistência de nomes históricos ainda requer padronização. |
| RNF20 | Recuperação de falhas | O módulo deve retomar o monitoramento após falha temporária ou reposicionamento, restabelecendo contato, qualidade e validade temporal antes de publicar novas estimativas. | Parcial — suspensão/reset/retomada implementados; ensaios abrangentes pendentes. |
| RNF21 | Compatibilidade | O módulo deve utilizar tecnologias compatíveis com o ecossistema existente, justificando as escolhas: C/C++ e Arduino Core no ESP32-C3, C# e Unity, JavaScript/Node.js em Azure Functions, MongoDB e React na web. | Implementado na stack observada. |
| RNF22 | Observabilidade | O sistema deve disponibilizar logs e indicadores técnicos para diagnosticar aquisição, processamento, comunicação, persistência e consulta, permitindo correlação por evento ou execução quando aplicável. | Parcial — logs locais/cloud presentes; correlação e documentação de ponta a ponta pendentes. |
| RNF23 | Qualidade de código | O código deve permitir verificação automatizada por testes e análise estática nos componentes aplicáveis, registrando escopo, resultados e limitações. | Parcial — pipelines e ferramentas documentados; aprovação integral não verificada. |
| RNF24 | Entrega contínua | Os componentes aplicáveis devem possuir automação de build, testes e implantação dos serviços remotos, com resultados rastreáveis em CI/CD. | Parcial — CI e deploy backend/frontend documentados; não implica CI de todas as cenas Unity. |
| RNF25 | Consistência temporal | O processamento deve distinguir o instante de aquisição e de recepção, controlar atrasos e descontinuidades e impedir que dados antigos ou retenções visuais sejam publicados como medidas atuais. | Implementado em código Unity; latência absoluta não comprovada. |
| RNF26 | Eficiência e escalabilidade | A consulta e visualização de séries densas devem utilizar estratégias de eficiência, preservando dados originais e lacunas; avaliar latência e capacidade sob volumes representativos antes de definir metas de escala. | Parcial — cache e decimação visual presentes; benchmark de escala pendente. |
| RNF27 | Disponibilidade | Os serviços remotos necessários à persistência e consulta devem ser acessíveis pela internet e possuir critérios verificáveis de disponibilidade e recuperação, a definir conforme o ambiente e uso esperado. | Parcial — deploy Azure documentado; disponibilidade contínua e metas não avaliadas. |

---

## 2.5 Regras de Negócio

As regras de negócio aqui presentes foram elencadas com mesmo intuito de mostrar apenas a melhoria, tratando tanto o módulo da melhoria (módulo SpO2) quanto o sistema I Blue It já existente apenas como um único sistema unificado, porém abrangendo apenas os aspectos presentes no I Blue It que competem a ser tratados na melhoria. Assim, não remodelamos as regras de negócio do sistema biomédico existente.

| Código | Regra de Negócio | Atendimento na revisão v1.6 |
|---|---|---|
| RN01 | Apenas o terapeuta pode definir o limite mínimo de saturação sanguínea. | Política planejada — configuração individual não demonstrada. |
| RN02 | O terapeuta responsável pode pausar ou parar a sessão a qualquer momento. | Legado/princípio preservado; revalidação integral não realizada. |
| RN03 | O terapeuta responsável pode adaptar a sessão conforme sua análise clínica. | Legado/princípio preservado. |
| RN04 | Em situações fisiológicas críticas, a segurança do paciente deve prevalecer em relação à continuidade da sessão em andamento. | Princípio preservado; não implica segurança clínica comprovada. |
| RN05 | Os equipamentos essenciais ao exercício devem estar aptos e corretamente posicionados. A oximetria só pode produzir estimativas quando as condições técnicas forem satisfeitas; a decisão de iniciar ou continuar a sessão sem monitoramento óptico deve respeitar a política clínica e a supervisão profissional. | Parcial — integridade e contato técnicos; política clínica pendente. |
| RN06 | Falhas de equipamento, mau posicionamento ou processamento devem invalidar ou suspender as estimativas e gerar sinalização técnica. A pausa da sessão, quando necessária, deve seguir política clínica aprovada e supervisão profissional; falha óptica isolada não equivale a condição fisiológica crítica. | Parcial — suspensão e sinalização técnicas; política de pausa não concluída. |
| RN07 | Durante as sessões, o sistema deve distinguir avisos de falhas técnicas de alertas de anomalias fisiológicas; estes últimos exigem medição validada e critérios clínicos aprovados. | Parcial — estados técnicos disponíveis; alertas fisiológicos pendentes. |
| RN08 | Em casos de parada da sessão, o sistema deve manter os dados já obtidos da sessão e possibilitar tanto a retomada do exercício do estado atual do exercício, ou eventual encerramento da sessão. | Parcial — persistência local em branch; retomada após pausa específica não demonstrada. |
| RN09 | Apenas a equipe médica e o paciente devem ter acesso aos dados fisiológicos do paciente. | Política preservada; GameToken não comprova autorização individual por paciente/profissional. |
| RN10 | O sistema deve disponibilizar os dados captados do paciente à equipe médica. | Parcial — consulta técnica disponível; autorização granular pendente. |
| RN11 | A sessão pausada só pode ser retomada após autorização do terapeuta. | Política planejada — retomada específica não demonstrada. |
| RN12 | A sessão deve ser pausada caso o sistema identifique risco fisiológico ao paciente. | Política planejada — depende de medição e critérios clínicos validados. |
| RN13 | A leitura do módulo de oximetria só deve ser elegível quando houver contato óptico adequado, qualidade e validade temporal segundo os critérios aplicáveis. | Parcial — contato, G1 e frescor implementados; não comprovam validade fisiológica. |
| RN14 | Estimativas de saturação só devem ser publicadas quando os critérios técnicos do processamento forem atendidos; a classificação como medida fisiológica válida exige calibração e validação. | Experimental — SpO₂ DEMO. |
| RN15 | Leituras inadequadas ou instáveis não devem ser utilizadas como estimativas válidas; os sinais brutos podem ser preservados para diagnóstico, pesquisa e rastreabilidade, conforme o contrato e a política de privacidade. | Parcial — bloqueio e RAW implementados. |
| RN16 | O limite mínimo de saturação sanguínea definido pelo terapeuta deve ser usado como referência para classificar a condição fisiológica do paciente durante a sessão. | Política planejada — configuração clínica individual não demonstrada. |
| RN17 | Os dados do novo módulo SpO2 não devem substituir os dados já presentes no ecossistema I Blue It. | Implementado no contrato; regressão integral não demonstrada. |
| RN18 | Os novos dados de oximetria devem ser integrados aos dados existentes, mantendo o vínculo com o paciente e a execução que os originou. | Parcial — vínculo por execução e envio Unity em branch. |
| RN19 | Eventos de alerta, tais como queda de saturação sanguínea, perda de sinal e/ou pausa da sessão, devem ser registrados no histórico da sessão. | Parcial — logs e metadados técnicos; histórico completo de alertas clínicos pendente. |
| RN20 | Ausências breves ou indisponibilidade de sinal fisiológico não devem ser interpretadas automaticamente como condições críticas do paciente. O estado de monitoramento deve indicar a indisponibilidade ou retenção visual conforme aplicável. | Implementado em lógica técnica experimental; política clínica não validada. |
| RN21 | O terapeuta responsável deve ter acesso aos registros fisiológicos da sessão após seu encerramento. | Parcial — consulta web/API presente; gravação Unity em branch e autorização granular pendente. |
| RN22 | Estimativas de SpO₂ não calibradas devem ser identificadas como DEMO e não utilizadas para decisões clínicas. A experimentação com regras de saturação deve permanecer restrita aos ambientes de desenvolvimento autorizados. | Implementado em código — bloqueio em builds comuns; uso experimental condicionado. |
| RN23 | Medições retidas exclusivamente para apresentação visual, inclusive histórico móvel, não devem alimentar o Mixer ou DeepDDA como novas medições. | Implementado em código Unity — HOLD visual separado da medida atual. |

---

## 2.6 Fora do Escopo

Aqui constam alguns pontos que esta proposta não realizará, apenas ilustrados com fim de sanar eventuais dúvidas sobre o escopo do projeto (entenda o sistema como a melhoria a ser desenvolvida).

- O sistema não realizará diagnóstico médico do paciente.
- O sistema não prescreverá sessões de exercícios respiratórios de forma autônoma.
- O sistema não alterará a lógica principal de jogabilidade e utilização já presentes no I Blue It.
- O sistema não realizará integração com eventuais prontuários eletrônicos externos.
- O sistema não realizará diagnóstico médico, prescrição terapêutica autônoma ou decisão clínica final. A IA poderá realizar decisões operacionais de ajuste dinâmico de dificuldade, alerta, recomendação de pausa e interrupção de segurança, sempre dentro de regras previamente definidas e com supervisão do profissional responsável.
- O sistema não adicionará sensores fisiológicos adicionais além do sensor de oximetria. A estimativa de BPM utiliza o mesmo sensor PPG e não representa inclusão de outro sensor.

**Delimitação da versão atual:** a extensão não constitui um oxímetro clinicamente validado. A calibração fisiológica, os alertas personalizados, a política de pausa/interrupção/retomada por risco e a evolução das observações e rastreabilidade integral do DeepDDA permanecem objetivos da proposta, condicionados à validação e não declarados fora do escopo apenas por estarem incompletos. As referências educativas do dashboard não são limites terapêuticos individualizados.

**Fontes de revisão e rastreabilidade:** [RFC v1.5 original, capítulo 2](RFC_v1.5_original.md#2-engenharia-de-requisitos), [Arquitetura](../ARQUITETURA.md), [Integrações](../INTEGRACOES.md), [Evidências](../EVIDENCIAS.md), [Limitações](../LIMITACOES.md), [Marco 03 firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/marcos/MARCO_03_FECHAMENTO_PPG_SQI_2026-11-22.md), [Marco 03 Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md), [PR Unity #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), [Marco 04 backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md), [resumo técnico da API](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/Pitaco3Read.js) e [Marco 04 frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md). A classificação de atendimento é documental, não relatório de novos testes.

---

# 3. Fluxos e Comportamento do Sistema

Para descrever o fluxo do software nesta seção, utiliza-se o diagrama de sequência, no qual estão contidas as principais funções do sistema biomédico I Blue It, já com o aprimoramento proposto. Mantém-se a divisão original em preparação, execução da sessão e armazenamento/análise dos dados. Os diagramas distinguem o comportamento legado preservado, a implementação experimental da oximetria, a persistência em integração na Unity e os comportamentos clínicos ainda planejados.

Os seis diagramas da proposta original permanecem integralmente disponíveis na [RFC v1.5, capítulo 3](RFC_v1.5_original.md#3-fluxos-e-comportamento-do-sistema). Nesta candidata foram substituídos por representações Mermaid editáveis, mantendo as ações e finalidades originais, exceto as correções de responsabilidade, ordem lógica e condições descritas nesta revisão. Não se pressupõe que a aprovação técnica de um sinal determine a segurança fisiológica do paciente.

**Base de referência:** firmware, Unity, backend e frontend dos Marcos 03 e 04; a gravação das novas séries na Unity está na [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), ainda aberta e em rascunho na conferência de 02/12/2026. Os diagramas representam fluxos funcionais, não a confirmação de todos os caminhos em teste físico ou ambiente clínico.

---

## 3.1 Fluxo Principal do Usuário

Abaixo pode-se observar o fluxo principal completo, desde a seleção do jogo e paciente até a consulta dos dados. O armazenamento é acessado pela aplicação e pelos serviços; o fisioterapeuta não realiza acesso direto ao banco de dados. O bloco de execução representa uma fase ativa, não uma declaração automática de condição fisiológica segura.

### D01 — Fluxo principal completo: sessão fisioterapêutica

```mermaid
sequenceDiagram
    actor P as Paciente
    actor T as Fisioterapeuta
    participant U as I Blue It / Unity
    participant F as PITACO 3.0
    participant M as Mixer / DeepDDA
    participant A as API Azure
    participant D as MongoDB
    participant W as Health InfoCharts
    rect rgb(237, 243, 250)
        Note over T,D: Etapa 01 — Preparação
        T->>U: Selecionar jogo e paciente
        opt Consulta ao perfil e histórico
            T->>W: Selecionar paciente para consulta
            W->>A: Consultar registros autorizados
            A->>D: Consultar dados
            D-->>A: Registros
            A-->>W: Dados do paciente
            W-->>T: Apresentar histórico
        end
        T->>U: Definir parâmetros da sessão
        U->>F: Identificar dispositivo e estabelecer comunicação
        T->>P: Orientar calibração respiratória e posicionamento
        P->>F: Realizar manobras e posicionar sensor
        F-->>U: Dados respiratórios e telemetria óptica
        U->>U: Calibrar respiração e acompanhar contato/G1
        U-->>T: Estado da preparação e monitoramento
    end
    rect rgb(236, 247, 240)
        Note over P,M: Etapa 02 — Execução
        T->>U: Iniciar exercício conforme preparação e supervisão
        U-->>P: Exibir fase
        loop Enquanto fase ativa e não finalizada
            P->>F: Executar manobra respiratória
            F->>F: Adquirir fluxo, PPG e avaliar contato/G1
            F-->>U: Fluxo e telemetria RED/IR via USB
            U->>U: Controle respiratório e processamento PPG
            U-->>T: HUD de BPM, SpO₂ DEMO e estado técnico
            U->>M: Estado legado de jogo e desempenho
            opt Oximetria elegível para experimento autorizado
                U->>M: Snapshot via Bridge, sem novas entradas ONNX
            end
            M-->>U: Ações de ajuste conforme lógica existente
            U->>U: Aplicar ajuste e capturar séries na branch de gravação
            U-->>P: Feedback visual e sonoro
        end
    end
    rect rgb(250, 244, 231)
        Note over U,W: Etapa 03 — Registro e consulta
        P->>U: Finalizar fase e confirmar Borg
        U->>U: Consolidar execução e salvar JSON local
        Note over U,A: Envio Unity na PR #14
        U->>A: POST /api/plataforms
        A->>D: Validar e persistir execução e séries
        D-->>A: Resultado da gravação
        A-->>U: Resposta HTTP
        T->>W: Consultar Resultados ou Comparativos
        W->>A: Solicitar séries e resumos
        A->>D: Consultar registros
        D-->>A: Dados persistidos
        A-->>W: Dados e metadados
        W-->>T: Apresentar gráficos
    end
```

O diagrama completo sintetiza as etapas abaixo. O cenário nominal de gravação representa aceite da API, com os casos de falha tratados na seção 3.2. A consulta ao perfil/histórico é uma ação do profissional por meio do software existente, não um pré-requisito automatizado adicional do jogo.

### D02 — Etapa 01: preparação da sessão fisioterapêutica

A primeira etapa permanece destinada à preparação da sessão pelo fisioterapeuta, com escolha do jogo, identificação do paciente, configuração dos parâmetros e calibração respiratória. Na extensão, a preparação inclui a identificação do PITACO, sua comunicação direta com a Unity e o acompanhamento da disponibilidade do sensor óptico. A calibração respiratória não corresponde à calibração da SpO₂.

```mermaid
sequenceDiagram
    actor P as Paciente
    actor T as Fisioterapeuta
    participant U as I Blue It / Unity
    participant F as PITACO 3.0
    participant W as Health InfoCharts
    participant A as API / armazenamento
    T->>U: Selecionar jogo terapêutico e paciente
    opt Consulta de histórico
        T->>W: Consultar perfil e resultados
        W->>A: Solicitar dados autorizados
        A-->>W: Perfil e histórico disponíveis
        W-->>T: Apresentar dados
    end
    T->>U: Definir parâmetros do exercício
    U->>F: Identificar versão do dispositivo na porta serial
    F-->>U: Identificação e telemetria
    T->>P: Orientar calibração respiratória e posicionamento
    P->>F: Realizar inspiração/expiração
    F-->>U: Sinal respiratório
    U->>U: Procedimento de calibração respiratória legado
    par Disponibilidade do monitoramento óptico
        F->>F: Adquirir RED/IR e avaliar contato/G1
        F-->>U: Telemetria e estado técnico
        U->>U: Acompanhar qualidade e disponibilidade
    and Preparação do exercício
        U-->>T: Estado da preparação respiratória
    end
    U-->>T: Estado do monitoramento quando disponível
    Note over T,U: Início conforme preparação e supervisão profissional
```

A identificação do protocolo moderno pode utilizar a denominação histórica PITACO 2.4 no código; o produto da melhoria é PITACO 3.0. Não foi demonstrada uma regra universal de bloqueio do início da sessão por ausência de PPG ou G1 reprovado. A decisão clínica de iniciar o exercício sem monitoramento óptico permanece dependente de política aprovada e supervisão. Os estados de indisponibilidade e reposicionamento são tratados em D05 e D08.

### D03 — Etapa 02: sessão sendo aplicada

Na segunda etapa, o paciente realiza o exercício supervisionado pelo fisioterapeuta. A captura respiratória continua controlando a mecânica do jogo. Em paralelo, a aquisição óptica fornece sinais PPG RED/IR e metadados que a Unity utiliza para avaliar a elegibilidade e produzir estimativas experimentais.

```mermaid
sequenceDiagram
    actor P as Paciente
    actor T as Fisioterapeuta
    participant F as PITACO / firmware
    participant U as I Blue It / Unity
    participant M as Mixer / DeepDDA
    participant R as Gravador de execução
    T->>U: Iniciar sessão
    U-->>P: Exibir fase
    Note over U,R: Gravador das novas séries na PR #14
    loop Enquanto fase ativa e não finalizada
        P->>F: Executar manobras respiratórias
        F->>F: Capturar sinal respiratório e PPG RED/IR
        F->>F: Detectar contato e avaliar G1 por janela
        F-->>U: Amostras e mensagens G1 via USB / JSONL
        U->>U: Atualizar controle respiratório e desempenho
        U->>U: Processar fila, sequência e validade temporal
        alt Contato e G1 vigentes, janela e estimadores elegíveis
            U->>U: Publicar BPM e SpO₂ DEMO disponíveis
        else Dados inadequados ou indisponíveis
            U->>U: Suspender ou invalidar estimativas
        end
        par Apresentação visual
            U-->>P: Feedback do jogo e HUD
            U-->>T: Estado técnico e estimativas atuais / 60 s
        and Ajuste de dificuldade
            U->>M: Desempenho e estado legado
            opt Integração experimental autorizada
                U->>M: Snapshot de oximetria via Bridge
            end
            M-->>U: Ação de ajuste da lógica existente
            U->>U: Aplicar ajuste de objetos, velocidade ou carga
        and Captura das séries na branch de gravação
            U->>R: Fluxo, BPM, SpO₂ DEMO e PPG bruto
        end
    end
```

O Gate 01 do SQI é decidido no firmware em janelas de aproximadamente 5 s. A Unity avalia seu estado e vigência, contato, continuidade temporal e janela PPG de aproximadamente 8 s, além dos critérios próprios dos estimadores. Um G1 aprovado não garante validade fisiológica nem publicação de todas as métricas. Os valores podem ser nulos; os sinais brutos adquiridos permanecem disponíveis conforme limites do contrato e captura efetiva.

O HUD apresenta o valor atual e a média móvel visual de até 60 s. A retenção de uma medida no HUD não significa nova publicação ao Mixer. A adaptação dinâmica mantém o modelo ONNX legado, com integração experimental indireta descrita em D07. A coleta das quatro séries pelo gravador não depende de decisões da IA.

### D04 — Etapa 03: armazenamento e análise dos dados coletados

Na terceira etapa, o sistema organiza, armazena e disponibiliza os dados coletados para consulta pelo fisioterapeuta. A melhoria preserva os resultados existentes e registra as novas séries por execução de fase, sem pressupor persistência clínica integral de toda a sessão ou de cada decisão da IA.

```mermaid
sequenceDiagram
    actor P as Paciente
    actor T as Fisioterapeuta
    participant U as Unity
    participant L as JSON local
    participant A as Azure Functions
    participant D as MongoDB Atlas
    participant W as Health InfoCharts
    P->>U: Finalizar fase e confirmar escala de Borg
    U->>U: Consolidar resultado, clientRunId e quatro séries
    U->>L: Salvar JSON da execução
    Note over U,L: Gravação e envio Unity na PR #14
    opt Envio remoto habilitado e configurado
        U->>A: POST /api/plataforms via HTTPS
        A->>A: Validar token, contrato e identidade da execução
        A->>D: Persistir séries e overview vinculados
        D-->>A: Resultado da operação
        A-->>U: HTTP 201 ou 200 com sucesso
    end
    T->>W: Selecionar paciente, fase, nível e execução
    W->>A: GET /api/pacients/{pacientId}/plataforms
    A->>D: Consultar execuções no escopo da conta
    D-->>A: Overviews e identificadores
    A-->>W: Histórico de execuções
    alt Resultados
        W->>A: GET /api/flowdata/{flowDataDeviceId}
        A->>D: Consultar quatro séries
        D-->>A: Dados e metadados
        A-->>W: Séries da execução
        W-->>T: Apresentar gráficos selecionados
    else Comparativos
        W->>A: GET /api/pacients/{pacientId}/plataforms/physiology-summary
        A->>D: Consultar dados para resumos técnicos
        D-->>A: Registros
        A-->>W: Resumos por execução
        W-->>T: Apresentar evolução histórica
    end
```

O contrato conserva as coleções existentes: `plataformoverviews` referencia `flowdatadevices` por `flowDataDevicesId`, com identificação da execução por `clientRunId`. As séries são `flowData`, `bpmData`, `spo2Data` e `ppgRawData`. A confirmação HTTP não substitui a conferência independente dos documentos armazenados; o tratamento de falhas e reenvios encontra-se em D09.

No Health InfoCharts, Resultados disponibiliza as quatro modalidades e Comparativos apresenta a evolução histórica e os indicadores correspondentes, sem modificar a tela Informações gerais. As referências gráficas são educativas, não limiares clínicos individualizados. O `GameToken` delimita o acesso à conta/grupo, sem comprovar autorização individualizada por paciente e profissional.

---

## 3.2 Fluxos Alternativos

O fluxo principal descreve o cenário nominal de execução. Esta seção mantém os dois cenários alternativos originalmente previstos — sinais inadequados e risco fisiológico — e incorpora as tratativas desenvolvidas para qualidade, comunicação, integração experimental e persistência.

Para evitar ambiguidades, **suspender monitoramento** significa impedir novas publicações de estimativas inadequadas; **pausar sessão** significa interromper temporariamente o exercício; **encerrar sessão** significa terminar a execução. Esses comportamentos não são equivalentes.

### D05 — Sinal inválido, contato inadequado e reposicionamento

O primeiro cenário original previa um loop de reposicionamento antes da liberação do início da sessão. Na implementação atual, a recuperação do monitoramento óptico pode ocorrer antes ou durante a execução. A indicação do estado parte do sistema, não do paciente. O fluxo não presume que G1 reprovado implique pausa obrigatória do jogo.

```mermaid
sequenceDiagram
    actor P as Paciente
    actor T as Fisioterapeuta
    participant F as PITACO / firmware
    participant U as Unity
    loop Enquanto monitoramento óptico ativo
        F->>F: Adquirir PPG e verificar contato e G1
        F-->>U: RED/IR, contato e estado G1
        alt Contato ausente ou critérios técnicos insuficientes
            U->>U: Suspender publicação ou invalidar estimativas
            U-->>P: Indicar estado / necessidade de reposicionamento
            U-->>T: Apresentar indisponibilidade técnica no HUD
            opt Reposicionamento indicado
                T->>P: Orientar ajuste do sensor
                P->>F: Reposicionar sensor
            end
        else Contato e qualidade recuperados
            U->>U: Reavaliar continuidade e formar janela PPG
            opt Estimadores aprovados
                U-->>P: Atualizar HUD
                U-->>T: Estimativas experimentais disponíveis
            end
        end
    end
```

A nova aquisição ocorre após o reposicionamento, e a recuperação do contato não significa aprovação instantânea da janela. A perda breve de contato pode ser tratada por tolerância controlada, sem transformar valores retidos visualmente em novas medições. Uma falha técnica isolada não comprova risco fisiológico; eventual pausa terapêutica depende de supervisão e política clínica.

### D06 — Intervenção por risco fisiológico (fluxo clínico planejado)

O segundo fluxo alternativo original visa proteger o paciente diante de condição fisiológica crítica. Mantêm-se a avaliação do risco, comunicação ao terapeuta, pausa, preservação dos dados e decisão de retomada ou encerramento. O diagrama foi corrigido para evitar a condição contraditória de um loop que exige paciente seguro ao mesmo tempo que trata risco em seu interior, e para distinguir pausa de encerramento.

**Estado:** fluxo normativo da proposta, condicionado a oximetria calibrada, critérios clínicos aprovados, supervisão e validação. Não representa uma funcionalidade clínica concluída no PITACO 3.0.

```mermaid
sequenceDiagram
    actor P as Paciente
    actor T as Fisioterapeuta
    participant F as PITACO / firmware
    participant U as I Blue It
    participant S as Registro da sessão
    Note over P,S: Fluxo planejado — depende de validação clínica
    loop Enquanto fase ativa e não finalizada
        P->>F: Executar exercício
        F-->>U: Dados adquiridos e qualidade
        U->>U: Avaliar medição validada conforme política aprovada
        opt Risco fisiológico segundo critérios aprovados
            U->>U: Pausar exercício segundo política
            U-->>P: Sinalizar pausa
            U-->>T: Comunicar alerta de segurança
            U->>S: Preservar dados e estado da execução
            T->>P: Avaliar condição fisiológica
            alt Terapeuta decide encerrar
                T->>U: Encerrar sessão
                U->>S: Finalizar registro disponível
                Note over U,S: Término da execução
            else Terapeuta autoriza retomada
                T->>U: Autorizar retomada
                U->>S: Recuperar estado e dados preservados
                S-->>U: Estado da execução
                U->>U: Retomar exercício conforme autorização
                U-->>P: Exibir continuidade da fase
            else Condição ainda não adequada ou sem autorização
                U-->>T: Manter pausa
            end
        end
    end
```

A recuperação de estado é representada de forma lógica, sem afirmar que exista recarga remota do MongoDB durante a pausa. A persistência completa do estado e a retomada específica após risco fisiológico ainda não foram demonstradas. As decisões clínicas pertencem ao profissional; a estimativa DEMO não autoriza a execução desse fluxo.

### D07 — Integração experimental ao Mixer e DeepDDA

O fluxo abaixo detalha a parte desenvolvida do ajuste dinâmico sem alterar o objetivo original de estudar a utilização da oximetria no Flow Psicofisiológico. O Bridge mantém informações sobre origem, idade, disponibilidade e elegibilidade do dado. O Mixer preserva a lógica legada e pode consumir informações de oximetria conforme regras experimentais autorizadas; o modelo ONNX mantém as 16 observações originais, sem inclusão direta de RED, IR, BPM ou SpO₂.

```mermaid
sequenceDiagram
    participant U as Processamento PPG / Unity
    participant H as HUD
    participant B as OximetryDataBridge
    participant M as Mixer
    participant I as DeepDDA / ONNX
    U-->>H: Medida visual e histórico de até 60 s
    U-->>B: LastMeasurement e estado atual
    B->>B: Avaliar origem, frescor, qualidade e elegibilidade
    alt SpO₂ DEMO e experimento autorizado no Editor/Development
        B-->>M: Snapshot elegível para regras de teste
        M->>M: Avaliar regras experimentais
        opt Recompensa ou mecanismo de ajuste aplicável
            M->>I: Interação indireta por lógica/recompensa
        end
    else DEMO inelegível ou dados inválidos
        B-->>M: Snapshot sem elegibilidade para essas regras
        M->>M: Não usar a DEMO nas regras assistenciais
    end
    M->>I: Observações legadas
    I-->>M: Ação do modelo existente
    M-->>U: Aplicar lógica de adaptação existente
    Note over H,I: HOLD visual e média de 60 s não alimentam a IA
```

O opt-in experimental pode estar ativo no Editor/Development; a autorização é bloqueada em release. A preservação do caminho legado não deve ser confundida com fallback silencioso de medidas ópticas no HUD. O comportamento experimental não implica validação clínica, novo treinamento, novo vetor ONNX ou persistência completa de decisões (RF27, RF30, RF32 e RF34).

### D08 — Falhas de comunicação, qualidade e recuperação temporal

Além do reposicionamento, o pipeline possui tratativas para indisponibilidade de telemetria, G1 aguardando/reprovado/expirado, atrasos de fila, perda de contato e rejeição de estimativas. A Unity distingue os estados técnicos e não deve publicar dados antigos como se fossem recentes.

```mermaid
sequenceDiagram
    participant F as PITACO / firmware
    participant S as Serial / fila Unity
    participant C as Coordenador PPG
    participant H as HUD
    participant B as Bridge / Mixer
    F-->>S: Amostras e G1 com sequência e tempo
    S-->>C: Dados e instante monotônico de recepção
    alt Telemetria interrompida, G1 inválido/expirado ou dados antigos
        C->>C: Suspender publicação ou reiniciar estado conforme falha
        C-->>H: Sinalizar indisponibilidade
        C-->>B: Não publicar medida antiga como atual
    else Perda breve de contato ou rejeição de BPM
        C->>C: Aplicar critérios de tolerância e invalidação
        opt Retenção visual elegível por até 2 s
            C-->>H: Exibir retenção visual controlada
        end
        C-->>B: Sem nova medida baseada no HOLD visual
    else Continuidade e critérios válidos
        C->>C: Formar janela e avaliar estimadores
        C-->>H: Atualizar estimativas disponíveis
        C-->>B: Disponibilizar medida atual elegível
    end
    opt Recuperação após falha
        F-->>S: Retomar telemetria
        S-->>C: Novas amostras e G1
        C->>C: Revalidar contato, continuidade e qualidade
    end
```

Na Unity, os estados do G1 são Waiting, Passed, Failed e Stale. O código utiliza vigência máxima de 6.500 ms e mínimo de 50 amostras para aprovação aplicável, além de confirmação de perda de contato em três amostras. Esses são parâmetros de engenharia, não critérios clínicos. O processamento pode suspender ou reinicializar medidas conforme a causa. A recuperação requer nova elegibilidade, sem preencher lacunas com valores inventados.

### D09 — Falhas de persistência e reenvio

A integração de gravação na PR Unity #14 prevê JSON local e preparação de pendência se o envio remoto falhar. O backend implementa validação contratual e idempotência por identidade da execução. O reenvio não pressupõe recuperação automática indiscriminada nem comprovação do índice único no ambiente Atlas.

```mermaid
sequenceDiagram
    participant U as Unity
    participant L as JSON local / pendência
    participant A as API Azure
    participant D as MongoDB Atlas
    U->>L: Salvar execução com clientRunId
    alt Envio remoto habilitado
        U->>A: POST /api/plataforms
        A->>A: Validar contrato e identidade
        alt Execução nova e válida
            A->>D: Gravar séries e overview vinculados
            D-->>A: Resultado da gravação
            A-->>U: HTTP 201 com sucesso
        else Reenvio da mesma execução válida
            A->>D: Consultar execução existente
            D-->>A: Registro correspondente
            A-->>U: HTTP 200 com sucesso
        else Rejeição ou falha do serviço
            A-->>U: HTTP 400, 403, 409, 413 ou 500
            U->>L: Preparar pendência e manter JSON local
        else Falha de rede ou timeout
            U->>L: Preparar pendência e manter JSON local
        end
    else Envio remoto desabilitado
        Note over U,L: Preservar registro local
    end
    opt Reenvio após diagnóstico e correção
        L-->>U: Recuperar JSON e mesmo clientRunId
        U->>A: Reenviar execução com identidade preservada
        A-->>U: Resposta conforme validação
    end
```

O HTTP 201 representa nova gravação e HTTP 200, aceite idempotente quando a identidade corresponde. O HTTP 409 indica conflito; 400 indica contrato rejeitado; 403, autorização inválida; 413, limite de payload; 500, falha interna. Erros de autorização, contrato ou identidade precisam de diagnóstico, não repetição indiscriminada. A preparação da pendência não comprova um mecanismo automático de reenvio nem garante a recuperação de todas as interrupções. O índice único parcial por token e `clientRunId` deve ser confirmado no Atlas antes de validar concorrência.

### Demais exceções e cancelamentos

| Cenário | Comportamento / condição de atendimento |
|---|---|
| Terapeuta solicita pausa ou encerramento | Preservar autoridade profissional e comportamento legado; não afirmar recuperação integral das novas séries ou do estado após cancelamento/pausa sem evidência específica. |
| Consulta sem séries disponíveis | Apresentar ausência de registros ou valores nulos, preservando as lacunas; não inventar medições ou inferir normalidade fisiológica. |
| Falha de acesso à API durante consulta | Tratar indisponibilidade/erro sem apresentar o conjunto ausente como medição válida; a autorização continua sujeita aos limites registrados no capítulo 2. |

### Rastreabilidade com a Engenharia de Requisitos

| Diagrama | Casos de uso principais | Requisitos e regras relacionados |
|---|---|---|
| D01 — Fluxo principal | UC01–UC15 | RF01–07, RF13, RF20–25, RF28, RF31 |
| D02 — Preparação | UC01–UC04, UC13–UC14 | RF01–04, RNF01, RN05, RN13 |
| D03 — Execução | UC05–UC09, UC13–UC15 | RF05–07, RF20–21, RF25, RF28, RF31, RF35–37, RNF04, RNF06, RNF25 |
| D04 — Persistência e consulta | UC10–UC11, UC15 | RF13–14, RF21–24, RF38–39, RNF12–15, RNF26 |
| D05 — Reposicionamento | UC13–UC14, UC16 | RF04–06, RF11–12, RF16, RN05–07, RN13–15, RN20 |
| D06 — Risco fisiológico (planejado) | UC12, UC16–UC17 | RF08–10, RF15, RF17–19, RF26, RF29, RN01–04, RN08, RN11–12, RN16, RN19 |
| D07 — Mixer/DeepDDA | UC09, UC14 | RF25, RF27–34, RNF08–09, RN22–23 |
| D08 — Recuperação | UC08, UC13–UC16 | RF04–06, RF11–12, RF16, RF20, RNF06–07, RNF20, RNF22, RNF25, RN20, RN23 |
| D09 — Falha de persistência | UC10, UC15 | RF13, RF23, RF26, RF37–38, RNF12–14, RNF22, RN08, RN18 |

A vinculação identifica o comportamento a que cada requisito se aplica; não comprova atendimento integral. Os estados de atendimento continuam definidos no capítulo 2, e as metas de sucesso no capítulo 1. A representação detalhada de componentes e dados será reconciliada no capítulo 5.

**Fontes da revisão:** [RFC v1.5 — diagramas originais](RFC_v1.5_original.md#3-fluxos-e-comportamento-do-sistema), [consolidação Unity — Marco 03](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md), [documentação E2E da branch Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/feature/pitaco3-unity-oximetry-persistence/docs/PITACO3_UNITY_END_TO_END.md), [Marco 04 backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md), [Marco 04 frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md), [Arquitetura](../ARQUITETURA.md), [Evidências](../EVIDENCIAS.md) e [Limitações](../LIMITACOES.md). Não foram realizados novos testes nesta revisão.

---

# 4. Mockups e Experiência do Usuário (UX)

Este capítulo preserva a concepção visual da proposta original e identifica o atendimento dos mockups após a implementação da melhoria. Os fluxos de navegação foram atualizados conforme os Marcos 03 e 04; os mockups históricos permanecem como registro de planejamento, não como comprovação da entrega. As interfaces efetivamente desenvolvidas são descritas em 4.2.3 e 4.2.4, com wireframes conceituais provisórios baseados no código, a substituir por capturas reais anonimizadas. Não se assume que o protótipo tenha eficácia clínica validada.

---

## 4.1 Fluxo de Navegação

O sistema biomédico I Blue It é composto por várias camadas, indo desde o IoT físico, frontend e backend até ao jogo em Unity. Sendo assim, nesta etapa, descreveremos os fluxos visuais, os quais a melhoria interfere, sendo eles o de execução do jogo e o de dashboard clínico.

**Fluxo do dashboard clínico — diagrama original (referência histórica):**
<img width="8684" height="1724" alt="image" src="https://github.com/user-attachments/assets/7f6d979d-83b9-4b8e-a35a-a33c07e57b24" />

**Fluxo do jogo — diagrama original (referência histórica):**

<img width="15004" height="1604" alt="image" src="https://github.com/user-attachments/assets/9ff6dcf1-4c9c-4e93-a5c1-475e148ede3c" />

[17]

### Navegação atualizada — Health InfoCharts

A navegação existente foi preservada. A extensão incide sobre as telas Resultados e Comparativos da Plataforma; Informações gerais, calibração e demais páginas legadas não foram ampliadas por esta entrega. O diagrama apresenta o recorte afetado, sem pretensão de substituir todo o mapa de navegação original.

```mermaid
flowchart TD
    A[Acessar Health InfoCharts] --> B[Login]
    B --> C[Selecionar paciente]
    C --> D[Plataforma]
    C --> L[Informações gerais e demais páginas legadas]
    D --> R[Resultados]
    D --> V[Comparativos]
    R --> R1[Selecionar PITACO 3.0]
    R1 --> R2[Filtrar período e selecionar execução]
    R2 --> R3[Escolher sinais e qualidade das amostras]
    R3 --> R4[Fluxo, BPM, SpO₂ DEMO e PPG RED/IR]
    V --> V1[Selecionar PITACO 3.0]
    V1 --> V2[Filtrar fase e nível]
    V2 --> V3[Comparar]
    V3 --> V4[Pico expiratório, BPM médio e SpO₂ média DEMO]
```

Em Resultados, a execução contém identificação de fase/nível; os filtros de fase e nível propriamente ditos pertencem à tela Comparativos. As faixas educativas podem ser exibidas ou ocultadas em ambos os painéis. A análise de sinais não equivale a aprovação clínica do paciente.

### Navegação atualizada — I Blue It / Unity

O monitoramento óptico é uma extensão da interface de execução, não uma nova tela que substitui a jogabilidade. O estado do HUD varia com a disponibilidade das medidas. O fluxo de configuração, calibração respiratória e execução permanece preservado.

```mermaid
flowchart TD
    A[Selecionar jogo e paciente] --> B[Configurar exercício]
    B --> C[Preparação e calibração respiratória]
    C --> D[Executar fase]
    D --> E[HUD e feedback durante a fase]
    E --> F{Disponibilidade do monitoramento óptico}
    F -->|Estimativas disponíveis| G[BPM atual e SpO₂ DEMO com médias visuais]
    F -->|Contato ou qualidade insuficientes| H[Estado técnico e orientação de reposicionamento]
    G --> D
    H --> D
    D --> I[Finalizar fase]
    I --> J[Confirmar escala de Borg]
    J --> K[Salvar resultado e séries na branch de gravação]
```

O caminho de gravação das novas séries pertence à PR Unity #14, aberta e em draft na data de revisão. O retorno ao exercício após sinalização técnica não significa autorização para continuar uma sessão em condição clínica inadequada: a autoridade profissional e o fluxo clínico planejado permanecem descritos nos capítulos 2 e 3.

---

## 4.2 Wireframes ou Mockups das Telas

Os mockups originais foram divididos em dois fluxos: alterações propostas às telas existentes no dashboard e modais de erro/alerta durante a sessão. As subseções 4.2.1 e 4.2.2 preservam os oito mockups de planejamento e registram sua correspondência com a entrega. As subseções 4.2.3 e 4.2.4 apresentam as interfaces atuais.

A política original prevê acesso aos dados de pacientes autorizados pelo profissional e acesso individual do paciente aos próprios registros. Essa política permanece como requisito (RN09 e RNF15), mas o GameToken atual delimita conta/grupo e não comprova autorização individual por paciente e profissional. Não se deve confundir o seletor de paciente da interface com um controle de autorização no servidor.

### 4.2.1 — Dashboard clínico: mockups originalmente planejados

---
#### Adição à tela inicial da taxa de saturação sanguínea média do paciente

<img width="2880" height="1344" alt="image" src="https://github.com/user-attachments/assets/f6d8b151-46bc-4662-9f2c-5b41177ab4eb" />

**Planejado:** a tela inicial apresenta um novo componente de saturação sanguínea média, juntamente com os resumos existentes. **Ação do usuário:** consultar a visão geral do paciente.

**Atendimento:** não implementado nessa tela. Informações gerais foi preservada; a SpO₂ média DEMO é apresentada no contexto de Comparativos por execução, sem equivalência com um indicador clínico geral.

---
#### Adição na tela de calibração do dado de saturação sanguínea do paciente
<img width="1356" height="635" alt="image" src="https://github.com/user-attachments/assets/05ee743c-3213-4464-ab51-e49854f1cd41" />

**Planejado:** acrescentar à leitura basal dos sensores o dado de calibração da saturação sanguínea. **Ação do usuário:** consultar os dados de calibração.

**Atendimento:** não concluído. Foram desenvolvidos mecanismos de contato, integridade G1 e processamento óptico, mas a SpO₂ permanece DEMO, sem calibração fisiológica. A calibração respiratória legada não substitui essa validação.


---
<img width="2880" height="1344" alt="image" src="https://github.com/user-attachments/assets/45281218-707a-4d38-a404-7acbb33d99d4" />

**Planejado:** adicionar acesso ao gráfico de saturação obtida nos minijogos. **Ação do usuário:** selecionar e consultar o indicador ao longo das sessões.

**Atendimento:** implementado por estratégia diferente. Resultados e Comparativos da Plataforma foram ampliados para os sinais do PITACO 3.0, por execução de fase; não se afirma que o botão específico do mockup ou a gravação em todos os minijogos tenham sido implementados.

---
<img width="2880" height="1344" alt="image" src="https://github.com/user-attachments/assets/de172724-b3b9-4398-8b23-71e2841cc5ae" />

**Planejado:** configuração pelo terapeuta do limite mínimo individual de saturação para avisos e intervenção. **Ação do usuário:** definir parâmetros da sessão.

**Atendimento:** não concluído. O dashboard contém referências educativas fixas, opcionais e não editáveis; a Unity possui regras experimentais em ambiente autorizado. Nenhum deles equivale à configuração clínica individualizada do RF08/RN01/RN16.

### 4.2.2 — Modais do jogo: mockups originalmente planejados
---
<img width="743" height="480" alt="image" src="https://github.com/user-attachments/assets/ef362ddb-2468-4426-9d22-da609cbd92b6" />

**Planejado:** modal de mau posicionamento com parada da sessão e orientação de reposicionamento. **Ação do usuário:** ajustar o sensor sob supervisão.

**Atendimento parcial:** HUD e sinalização técnica de contato/reposicionamento desenvolvidos; a suspensão de estimativas não é uma pausa terapêutica obrigatória. O modal e a política integral de pausa não foram demonstrados.

---
<img width="743" height="480" alt="image" src="https://github.com/user-attachments/assets/db1a5e84-db50-45b8-9649-059310092135" />

**Planejado:** modal de alerta crítico, com pausa, avaliação pelo terapeuta e decisão de encerrar ou retomar. **Ação do usuário:** avaliar a condição e autorizar a ação conforme política clínica.

**Atendimento experimental/pendente:** mecanismos de painéis, regras e pausa foram trabalhados no Mixer, sem comprovar esse modal como intervenção clínica validada com a nova oximetria. A DEMO não autoriza o fluxo assistencial.

---
<img width="743" height="480" alt="image" src="https://github.com/user-attachments/assets/b4002980-6968-4f3b-a6d2-c643bf9f618d" />

**Planejado:** modal de aviso fisiológico sem parada imediata, permitindo fechar o aviso ou pausar. **Ação do usuário:** avaliar a situação e decidir sobre a continuidade.

**Atendimento experimental/pendente:** regras e painéis de teste não comprovam detecção clínica de saturação anormal ou previsão de risco com o PITACO ampliado.

---

<img width="1472" height="952" alt="image" src="https://github.com/user-attachments/assets/d33e9db5-aa88-463c-87b0-954ab8200727" />

**Planejado:** modal de registro da motivação de pausa ou encerramento antecipado. **Ação do usuário:** informar o motivo da interrupção.

**Atendimento:** implementação específica não demonstrada. O registro integral dos eventos clínicos, decisões e recuperação da sessão permanece pendente, conforme RF15, RF26, RF30 e RN19.

---


### 4.2.3 — Interfaces implementadas: Resultados e Comparativos

As duas telas preservam o site React/MUI e o padrão de visualização Recharts. Os wireframes a seguir são **representações conceituais provisórias** da organização e dos controles localizados no código. Não são capturas autenticadas, nem incluem dados reais de pacientes. O formato, dimensões, posicionamento e estilo são aproximações editoriais e devem ser substituídos por evidências reais quando disponíveis.

#### Resultados — sinais da execução

![Wireframe conceitual da página Resultados, com seleção de dispositivo, período, execução, sinais, qualidade e gráficos](wireframes/resultados-conceitual.svg)

**Funcionalidade:** consultar o histórico de execuções do PITACO 3.0 para o paciente selecionado e visualizar as séries temporais de fluxo respiratório, frequência cardíaca, SpO₂ (DEMO) e PPG (RED/IR).

**Ações principais:** selecionar PITACO 3.0, definir período e aplicar o filtro, escolher execução identificada por data/fase/nível, marcar ou desmarcar sinais, usar Mostrar todos/Limpar, selecionar a qualidade das amostras e ativar/desativar faixas de referência. Resultado, pontuação, Borg e duração são apresentados quando disponíveis. Não existem filtros independentes de fase e nível nesse painel.

**Estados de interface:** carregamento de histórico/sinais, paciente não selecionado, execução indisponível, erro da API e ausência de execuções no período. Leituras nulas permanecem lacunas. O filtro de qualidade é técnico e não representa validade clínica. A redução visual do PPG é informada quando aplicável.

**Página publicada:** [Resultados](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/resultados). [Componente implementado](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/src/components/pitaco3/Pitaco3ResultsPanel.jsx).

#### Comparativos — evolução histórica por execução

![Wireframe conceitual da página Comparativos, com filtros de fase e nível e três gráficos históricos](wireframes/comparativos-conceitual.svg)

**Funcionalidade:** comparar execuções do paciente por fase e nível, apresentando pico expiratório, frequência cardíaca média e SpO₂ média (DEMO), com uma medição resumida por execução.

**Ações principais:** selecionar PITACO 3.0, escolher fase e nível, clicar em Comparar, consultar os gráficos, inspecionar valores e cobertura técnica no tooltip quando aplicável e controlar a exibição das referências educativas. Os três indicadores são exibidos juntos quando há dados; não há seletor independente de indicador nesse painel.

**Estados de interface:** instrução para selecionar filtros e comparar, carregamento, ausência de estimativas reais disponíveis e erro de consulta. A evolução histórica não demonstra por si só ganho terapêutico.

**Página publicada:** [Comparativos](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/comparativo). [Componente implementado](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/src/components/pitaco3/Pitaco3ComparativePanel.jsx).

#### Decisões de experiência e desempenho

| Aspecto | Implementação atual e finalidade |
|---|---|
| Controles e contraste | Seletores e entradas de data reutilizam padrões existentes, com texto escuro e opções legíveis em superfícies claras. |
| Identificação de métricas | Títulos identificam cada métrica; legenda de curvas quando há múltiplas séries; tooltip e eixos no componente compartilhado. |
| SpO₂ DEMO | Rotulagem explícita de estimativa não calibrada, em vez de apresentação como medida clínica validada. |
| Referências educativas | Faixas fixas, inicialmente habilitadas e ocultáveis, exclusivamente nos gráficos de BPM e SpO₂. BPM 60–100 bpm refere-se ao repouso de muitos adultos; 95–100% de SpO₂ refere-se a oxímetro validado. Não são metas individuais, critérios de aprovação, alertas ou prescrição. |
| Ausência de dados | Valores nulos permanecem lacunas; não preencher com valores artificiais. O comparativo legado passou a usar dados retornados pela API em vez de valores aleatórios. |
| Densidade de séries | Fluxo e PPG usam redução de pontos apenas na visualização, até 1.200 pontos, buscando preservar extremos, limites e lacunas. Não altera dados persistidos nem o retorno HTTP. |
| Animação | Gráficos compartilhados de até 500 pontos usam transição de 320 ms; séries maiores não recebem animação. |
| Cache | Até cinco documentos fisiológicos consultados por paciente na tela Resultados; troca de paciente invalida o cache. A primeira abertura ainda requer transferência dos dados completos. |

Essas decisões descrevem a implementação e suas limitações, não um benchmark de desempenho ou uma avaliação formal de usabilidade. Ver [Marco 04 frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md) e [referências didáticas e UX](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/PITACO3_FRONTEND_REFERENCES.md).

### 4.2.4 — Interface implementada: HUD de monitoramento Unity

![Wireframe conceitual do HUD com estados ativo, sem contato, G1 reprovado e retenção visual](wireframes/hud-unity-conceitual.svg)

**Funcionalidade:** apresentar a disponibilidade do monitoramento óptico, estimativas atuais de BPM e SpO₂ DEMO e médias móveis exclusivamente visuais de até 60 segundos, durante o exercício. O HUD não substitui a interface de controle respiratório do jogo.

**Ações principais:** acompanhar os estados do monitoramento; observar a orientação de reposicionamento quando indicada; aguardar recuperação do contato e da qualidade do sinal. O terapeuta mantém a autoridade sobre o exercício. Não se apresentam botões clínicos novos como se estivessem implementados.

O texto do HUD atual utiliza a identificação histórica `PITACO 2.4` para o protocolo moderno. A denominação da extensão é PITACO 3.0; a coexistência desses nomes permanece documentada em RNF19. A figura utiliza o exemplo de valores do log de 22/11/2026 no estado ativo, não uma captura da tela; os demais estados são ilustrações conceituais.

| Estado | Comportamento visual |
|---|---|
| Conectado e estimativas disponíveis | Três linhas: identificação/estado, BPM atual e média 60 s, O2 DEMO atual e média 60 s. |
| Aguardando dados | Indicação de ausência/espera de PPG ou JSON, ou espera de BPM/O2. |
| Sem contato / reposicionamento | Indicação técnica e estimativas indisponíveis; recuperação exige nova elegibilidade. |
| Aguardando G1 / G1 reprovado | Indicação de qualidade insuficiente ou pendente; publicação bloqueada conforme critérios. |
| Contato instável ou BPM reavaliando | Retenção visual autorizada em condições específicas, marcada com asterisco, por até 2 s. Não é nova medida para o Mixer ou DeepDDA. |
| Ausência de estimativa | Valor atual mostrado como `--`, sem preenchimento artificial pela média. A média pode permanecer enquanto sua janela válida existir, conforme o estado; o histórico é reiniciado em nova sessão, descontinuidade ou perda confirmada de contato. |

As médias são independentes por métrica, não alimentam a IA e não substituem a medida atual. O caminho experimental pelo Bridge/Mixer permanece separado da apresentação visual. A interface não classifica o paciente como clinicamente seguro a partir de G1 ou SpO₂ DEMO. A validação visual em diferentes resoluções e cenas ainda deve ser realizada.

Fontes: [OximetryHudPresenter.cs](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/Assets/_Game/Scripts/Shared/UI/OximetryHudPresenter.cs) e [consolidação Unity — Marco 03](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md).

#### Substituição posterior dos wireframes por capturas reais

| Evidência visual a coletar | Quantidade sugerida | Substituição |
|---|---:|---|
| Resultados — fluxo, BPM, SpO₂ DEMO e RED/IR | 4 | Wireframe de Resultados |
| Comparativos — evolução fisiológica e pico expiratório | 2 | Wireframe de Comparativos |
| Unity — HUD ativo | 1 | Wireframe HUD |
| Unity — HUD sem contato ou qualidade insuficiente | 1 | Wireframe HUD |

As capturas devem ser obtidas com paciente de teste ou dados anonimizados, sem tokens, identificadores pessoais ou informações clínicas identificáveis. As imagens provisórias devem permanecer rotuladas até a substituição; não são evidências de execução.

---

## 4.3 Fluxo de Interação do Usuário

O fluxo abaixo demonstra como o profissional consulta e analisa os dados obtidos. A versão revisada diferencia a consulta individual em Resultados da comparação histórica em Comparativos, preservando a sequência legada de acesso ao sistema. Alterar parâmetros terapêuticos e exportar CSV são operações distintas da consulta fisiológica, não etapas obrigatórias do fluxo. A exportação CSV legada é preservada como referência histórica; não foi demonstrada a inclusão integral das novas séries nessa exportação.

### Fluxo de acesso e análise no sistema

```mermaid
flowchart TD
    A[O usuário acessa o sistema] --> B[Realiza login]
    B --> C[Entra no Health InfoCharts]
    C --> D[Seleciona o paciente]
    D --> E[Consulta informações gerais legadas]
    D --> F[Plataforma — Resultados]
    D --> G[Plataforma — Comparativos]
    F --> F1[Seleciona PITACO 3.0 e período]
    F1 --> F2[Aplica filtro e escolhe execução]
    F2 --> F3[Seleciona sinais, qualidade e referências]
    F3 --> F4[Analisa séries temporais]
    G --> G1[Seleciona PITACO 3.0]
    G1 --> G2[Escolhe fase e nível e clica Comparar]
    G2 --> G3[Analisa evolução histórica e referências]
    F4 --> H[Consulta concluída]
    G3 --> H
    E -.-> I[Operações legadas independentes]
    I -.-> J[Configuração da sessão, quando aplicável]
    I -.-> K[Exportação CSV legada]
```

### Passos da interação atual

| Passo | Resultados | Comparativos |
|---|---|---|
| 1–3 | Acessar, autenticar e selecionar paciente. | Acessar, autenticar e selecionar paciente. |
| 4 | Abrir Plataforma — Resultados e selecionar PITACO 3.0. | Abrir Plataforma — Comparativos e selecionar PITACO 3.0. |
| 5 | Definir intervalo de datas, aplicar Filtrar e escolher execução. | Selecionar fase/nível e clicar Comparar. |
| 6 | Marcar séries, qualidade técnica e referências conforme necessidade. | Consultar pico expiratório, BPM médio e SpO₂ média DEMO; ajustar exibição de referências. |
| 7 | Analisar curvas, lacunas e metadados da execução. | Analisar evolução e cobertura técnica disponível. |

Em caso de ausência de registros, falhas de acesso ou estimativas indisponíveis, a interface deve apresentar estado correspondente, sem inventar valores. Os controles de navegação não comprovam isolamento individual de dados (RN09/RNF15). O acesso depende do backend e dos limites atuais do GameToken.

### Sequência de telas legadas — referência histórica

As oito imagens abaixo são mantidas como documentação da navegação original. As etapas de resumo geral, alteração de parâmetros e exportação não representam automaticamente funcionalidades novas do PITACO 3.0. Para as telas ampliadas, consultar os wireframes provisórios de 4.2.3.

<details>
<summary><strong>O usuário acessa o sistema</strong></summary>

<br>

<img width="1365" height="634" alt="image" src="https://github.com/user-attachments/assets/b1422f6c-45af-406f-96ff-3728d2322e94" />

</details>

<details>
<summary><strong>Realiza login</strong></summary>

<br>

<img width="1365" height="634" alt="image" src="https://github.com/user-attachments/assets/04155bfd-bcb0-40c8-8dbe-43e1123df19b" />

</details>

<details>
<summary><strong>Entra no dashboard / InfoChart</strong></summary>

<br>

<img width="197" height="634" alt="image" src="https://github.com/user-attachments/assets/b90b12dc-68e6-4b6e-bc6e-c56affa4cc1b" />

</details>

<details>
<summary><strong>Seleciona o paciente</strong></summary>

<br>

<img width="197" height="634" alt="image" src="https://github.com/user-attachments/assets/c9e5e76d-fd43-4674-9673-b41b69e7505f" />

</details>

<details>
<summary><strong>Visualiza o resumo dos dados do paciente</strong></summary>

<br>

<img width="1361" height="637" alt="image" src="https://github.com/user-attachments/assets/cd415f66-6093-47e4-b1ff-6d6a6cc90fc8" />

</details>

<details>
<summary><strong>Acessa a análise detalhada do terapeuta e filtra sessões, período ou indicadores</strong></summary>

<br>

<img width="1361" height="637" alt="image" src="https://github.com/user-attachments/assets/e64c1734-0191-49cd-88c4-2b7a64df8640" />

</details>

<details>
<summary><strong>Registra alterações na sessão, se necessário</strong></summary>

<br>

<img width="1361" height="637" alt="image" src="https://github.com/user-attachments/assets/27869996-240b-4551-9b82-58bdfec96f35" />

</details>

<details>
<summary><strong>Exporta os dados</strong></summary>

<br>

<img width="5464" height="2544" alt="image" src="https://github.com/user-attachments/assets/b5e8b6ac-99cc-453b-9763-f462f7fa86c4" />

</details>

---

## 4.4 Feedback Inicial de Usuários (Opcional)

O Playbook prevê feedback inicial de usuários como complemento opcional. Não foi acrescentada uma avaliação formal de usabilidade sem evidências específicas. O encerramento técnico do Marco 04 registra confirmação funcional das duas telas pelo responsável em 23/11/2026; isso não equivale a entrevista, teste com pacientes, avaliação de acessibilidade ou aceite clínico. Caso haja feedback documentado do LARVA, orientador ou profissionais, acrescentar contexto, data, sugestões, decisões e evidências correspondentes.

### Rastreabilidade com requisitos e fluxos

| Elemento de UX | Requisitos relacionados | Fluxos do capítulo 3 |
|---|---|---|
| Resultados e Comparativos | RF13–14, RF21–24, RF35–39, RNF10–15, RNF26 | D04, D09 |
| HUD e reposicionamento | RF04–07, RF11–12, RF20–21, RF36, RNF06–07, RNF10–11, RNF20, RNF25, RN13–15, RN20, RN22–23 | D02, D03, D05, D08 |
| Modais clínicos e limite individual (planejados) | RF08–10, RF15, RF17–19, RN01–04, RN11–12, RN16, RN19 | D06, D07 |
| Navegação e registros autorizados | RF23–24, RN09–10, RN21, RNF15 | D01, D04 |

**Fontes e limites da revisão:** [mockups originais da RFC v1.5](RFC_v1.5_original.md#4-mockups-e-experi%C3%AAncia-do-usu%C3%A1rio-ux), código dos painéis e do HUD, registros de encerramento dos Marcos 03/04, [Playbook — modelo de RFC](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/documentation/RFC/modelo-de-RFC.md) e [PR Unity #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14). As imagens originais não foram inspecionadas individualmente em nova renderização, e os wireframes conceituais não constituem capturas reais ou evidência de usabilidade. Não foram realizados novos ensaios nem acesso autenticado às telas publicadas.

---

# 5. Arquitetura do Sistema
---

## 5.1 Diagrama C4

### 5.1.1 Nível 1 — Diagrama de Contexto

O diagrama de contexto apresenta o sistema biomédico I Blue It com a melhoria proposta como uma caixa preta central. Neste nível, tratamos todos os componentes internos do sistema, como jogo, backend, banco de dados, dashboard e sensores como um único ecossistema. O objetivo é mostrar apenas como o sistema se relaciona com os principais atores externos.

Os principais atores são: 

- Paciente, que realiza os exercícios respiratórios e recebe feedback durante a sessão,
- Profissional da saúde, que configura os parâmetros terapêuticos, acompanha os dados registrados e analisa os resultados.

<img width="5208" height="1048" alt="image" src="https://github.com/user-attachments/assets/cb25a766-02ff-4838-9c78-b2bc4d4f6532" />

---
### 5.1.2 Nível 2 — Diagrama de Containers

Neste nível, mostramos quais são os seus principais componentes, stacks e protocolos de comunicação, tendo um resumo em forma de tabela logo abaixo e abaixo deste o diagrama referente: 

| Container | Função no sistema |
|---|---|
| **Jogo I Blue It** | Executa a sessão de reabilitação, controla o personagem, ajusta dinamicamente a dificuldade, interpreta os sinais respiratórios e aplica as regras de pausa ou interrupção da sessão.|
| **Dispositivos biomédicos** | Capturam sinais respiratórios e fisiológicos do paciente, como fluxo respiratório, pressão, expansão torácica e saturação sanguínea. |
| **Back-end / API** | Recebe os dados gerados pelo jogo, processa requisições do dashboard e centraliza a comunicação com o banco de dados. |
| **Banco de Dados** | Armazena pacientes, sessões, medições, histórico de uso, eventos de pausa, eventos de interrupção e dados de segurança. |
| **Health InfoCharts** | Interface web utilizada pelo profissional da saúde para visualizar gráficos, histórico, estatísticas e eventos relevantes da sessão. |
| **Módulo de Exportação** | Permite gerar arquivos ou relatórios com os dados registrados, facilitando análises externas ou documentação clínica. |
<!-- <img width="7040" height="2228" alt="image" src="https://github.com/user-attachments/assets/61d7fb7f-51ac-4984-8dc9-f0c608b36c23" /> -->

<img width="7040" height="2768" alt="image" src="https://github.com/user-attachments/assets/2999079d-73b7-4ad7-8fb0-7623eb79ec14" />

---

### 5.1.3 Nível 3 — Diagrama de Componentes

Neste nível selecionamos para o aprofundamento e detalhamento sobre a estrutura e organização do software do novo sensor ao PITACO, o SpO2(oxímetro), presente abaixo:

<img width="6448" height="3760" alt="image" src="https://github.com/user-attachments/assets/54b82195-488a-4a96-861f-ce4b1a23e57e" />

---
## 5.2 Modelo de Dados

O modelo abaixo contempla uma abstração DER (diagrama entidade-relacionamento) das principais entidades presentes no banco de dados NoSQL MongoDB do sistema biomédico I Blue It atualmente.

<img width="4156" height="2920" alt="image" src="https://github.com/user-attachments/assets/6a4cd675-c584-4966-bcbd-578d2f8a035c" />

A melhoria utiliza-se de todo o escopo demonstrado no DER, porém estende os atributos das entidades e suas conexões para suportar o Flow Psicofisiológico com DeepDDA. Dessa forma, o modelo passa a registrar não apenas os dados da sessão, dos dispositivos e dos resultados do jogo, mas também os dados psicofisiológicos observados pela IA, as decisões tomadas pelo agente, as ações aplicadas no jogo, as recompensas calculadas e os parâmetros antes e depois dos ajustes dinâmicos. Tais mudanças podem ser vistas abaixo, junto às suas explicações.

Vale resltar que como o DeepDDA opera por ciclos de observação, decisão, ação e recompensa, o modelo de dados precisa registrar não apenas os dados fisiológicos e de desempenho, mas também o estado observado pela IA, a ação escolhida, os parâmetros alterados, a recompensa atribuída e o resultado da decisão. Essa rastreabilidade é necessária para analisar se a integração com dados reais está reproduzindo corretamente o comportamento previsto na prova de conceito de Dias (2024).[2]


<img width="11472" height="13528" alt="image" src="https://github.com/user-attachments/assets/00151e1e-1dde-4abc-9d5b-adb594d2bb4b" />

Segue abaixo uma lista das alterações que a melhoria realiza no banco de dados atual:

#### Renomear FLOW_DATA_DEVICE para SESSION_DEVICE_DATA
- A estrutura deixa de representar apenas dados de fluxo respiratório. Isso foi feito porque agora a sessão também pode receber dados de outros dispositivos, como o oxímetro, além dos dispositivos respiratórios já utilizados no sistema.

#### Renomear DEVICE_FLOW para DEVICE_SIGNAL
- O dispositivo passa a registrar diferentes tipos de sinais, não apenas fluxo. Isso foi feito para permitir sinais como flowValue, SpO2 e respiratoryRate.

#### Renomear FLOW_SAMPLE para DEVICE_SAMPLE
- Cada amostra passa a representar qualquer leitura de dispositivo. Isso foi feito porque uma amostra pode ser de fluxo respiratório, SpO2 ou outro sinal fisiológico usado no Flow Psicofisiológico.

#### Adicionar oxímetro como dispositivo da sessão
- O oxímetro passa a ser tratado junto aos demais dispositivos usados durante o jogo. Isso foi feito para incluir o monitoramento fisiológico sem criar uma estrutura paralela ao modelo atual.

#### Adicionar campos de status em PLAY_SESSION
- A sessão passa a armazenar estados como iniciada, em andamento, pausada, finalizada, interrompida ou com erro. Isso foi feito para registrar corretamente sessões que não terminam de forma normal.

#### Adicionar dados de pausa e interrupção em PLAY_SESSION
- A sessão passa a guardar informações como quantidade de pausas, momento da interrupção, origem da interrupção e motivo. Isso foi feito para explicar por que uma sessão foi pausada ou encerrada antes do previsto.

#### Adicionar limites fisiológicos da sessão
- A sessão passa a armazenar valores usados para monitoramento, como limite mínimo de SpO2, ação em caso de SpO2 baixa e demais parâmetros de segurança. Isso foi feito para deixar claro quais regras foram usadas pelo sistema durante a execução da sessão.

#### Adicionar eventos da sessão em PLAY_SESSION
- A sessão passa a guardar eventos como pausa por SpO2 baixa, retomada, interrupção, alerta fisiológico ou ação gerada pela IA. Isso foi feito para manter um histórico do que aconteceu durante a execução do jogo.

#### Adicionar playSessionId em PLATAFORM_OVERVIEW e MINIGAME_OVERVIEW
- Os resultados da plataforma e dos minigames passam a estar ligados diretamente a uma sessão. Isso foi feito para saber em qual sessão cada resultado ocorreu, especialmente quando houver pausa, interrupção ou ajuste dinâmico durante o uso do jogo.

#### Adicionar suporte ao Flow Psicofisiológico com DeepDDA
- O modelo passa a registrar se a sessão utilizou o módulo DeepDDA, qual modelo de IA foi usado, quais observações foram feitas, quais ações foram tomadas e quais recompensas foram calculadas. Isso foi feito porque o Flow Psicofisiológico considera dados multimodais, multidados e inteligência artificial para ajustar o esforço exigido ao estado do paciente.

#### Adicionar registro de decisões do DeepDDA
- Cada decisão tomada pela IA passa a ser registrada com os dados observados, a ação escolhida, o estado resultante e a recompensa recebida. Isso foi feito para garantir rastreabilidade e permitir análise posterior das decisões tomadas pelo agente.

#### Adicionar snapshots dos parâmetros do jogo
- Os parâmetros do jogo passam a ser registrados antes e depois de ajustes realizados pela IA. Isso foi feito para saber quais configurações estavam ativas no momento da decisão e quais alterações foram aplicadas.

#### Adicionar elementos de ajuste dinâmico de dificuldade
- O modelo passa a incluir alteração de fase, nível, velocidade, tamanho, posição, repetição ou outros parâmetros do jogo, quando definidos pelo DeepDDA. Isso foi feito porque a melhoria proposta implementa o Flow Psicofisiológico, e não apenas pausa ou interrupção da sessão.

---

Como já citado, o banco de dados da aplicação será o NoSQL MongoDB. Segue abaixo a lista de coleções, diagrama NoSQL/documental e, por fim, os JSONs de exemplificação.

---

```text
MongoDB
 ├── pacients
 ├── userAccounts
 ├── calibrationOverviews
 ├── gameParameters
 ├── playSessions
 ├── plataformOverviews
 ├── minigameOverviews
 ├── sessionDeviceData
 ├── deepDdaModels
 ├── deepDdaDecisions
 └── gameParameterSnapshots
```

### Suas conexões:

<img width="4976" height="1972" alt="image" src="https://github.com/user-attachments/assets/2d7cde95-61d9-42c8-a823-301e7e90630c" />

## Estrutura dos dados em JSON:

<details>
<summary><strong>pacients</strong></summary>

#### pacients

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",

  "name": "string",
  "birthday": "Date",
  "sex": "string",
  "height": "number",
  "weight": "number",
  "condition": "string",
  "ethnicity": "string",
  "observations": "string",

  "capacitiesPitaco": {
    "insPeakFlow": "number",
    "expPeakFlow": "number",
    "insFlowDuration": "number",
    "expFlowDuration": "number",
    "respiratoryRate": "number"
  },

  "capacitiesMano": {
    "insPeakFlow": "number",
    "expPeakFlow": "number",
    "insFlowDuration": "number",
    "expFlowDuration": "number",
    "respiratoryRate": "number"
  },

  "capacitiesCinta": {
    "insPeakFlow": "number",
    "expPeakFlow": "number",
    "insFlowDuration": "number",
    "expFlowDuration": "number",
    "respiratoryRate": "number"
  },

  "unlockedLevels": "number",
  "accumulatedScore": "number",
  "playSessionsDone": "number",

  "calibrationPitacoDone": "boolean",
  "calibrationManoDone": "boolean",
  "calibrationCintaDone": "boolean",
  "howToPlayDone": "boolean",

  "pitacoThreshold": "number",
  "manoThreshold": "number",
  "cintaThreshold": "number",

  "defaultMinSpo2": "number",
  "defaultSpo2Action": "string",

  "created_at": "Date",
  "updated_at": "Date"
}
```

</details>

<details>
<summary><strong>userAccounts</strong></summary>

#### userAccounts

```json
{
  "_id": "ObjectId",

  "fullname": "string",
  "username": "string",
  "password": "string",
  "email": "string",
  "role": "string",

  "pacientId": "ObjectId",

  "gameToken": {
    "token": "string",
    "description": "string"
  },

  "created_at": "Date",
  "updated_at": "Date"
}
```

</details>

<details>
<summary><strong>calibrationOverviews</strong></summary>

#### calibrationOverviews

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",

  "pacientId": "ObjectId",
  "gameDevice": "string",
  "calibrationExercise": "string",
  "calibrationValue": "number",

  "created_at": "Date"
}
```

</details>

<details>
<summary><strong>gameParameters</strong></summary>

#### gameParameters

```json
{
  "_id": "ObjectId",

  "pacientId": "ObjectId",
  "stageId": "number",
  "phase": "number",
  "level": "number",

  "ObjectSpeedFactor": "number",
  "HeightIncrement": "number",
  "HeightUpThreshold": "number",
  "HeightDownThreshold": "number",
  "SizeIncrement": "number",
  "SizeUpThreshold": "number",
  "SizeDownThreshold": "number",
  "Loops": "number",

  "gameScript": [
    {
      "ObjectType": "string",
      "DifficultyFactor": "number",
      "PositionYFactor": "number",
      "PositionXSpacing": "number"
    }
  ],

  "source": "string",
  "basedOnParameterId": "ObjectId",
  "appliedDuringSessionId": "ObjectId",
  "changeReason": "string",

  "created_at": "Date",
  "updated_at": "Date"
}
```

</details>

<details>
<summary><strong>playSessions</strong></summary>

#### playSessions

```json
{
  "_id": "ObjectId",

  "pacientId": "ObjectId",
  "sessionNumber": "number",

  "startedAt": "Date",
  "finishedAt": "Date",
  "status": "string",

  "wasPaused": "boolean",
  "pauseCount": "number",
  "totalPausedDuration": "number",
  "lastPauseAt": "Date",
  "lastResumeAt": "Date",

  "wasInterrupted": "boolean",
  "interruptedAt": "Date",
  "interruptionReason": "string",
  "interruptionDescription": "string",
  "interruptionSource": "string",

  "minSpo2Allowed": "number",
  "actionOnLowSpo2": "string",

  "deepDdaEnabled": "boolean",
  "deepDdaModelId": "ObjectId",
  "initialGameParameterId": "ObjectId",
  "finalGameParameterId": "ObjectId",

  "flowPsychophysiologicalSummary": {
    "avgPsychicFlow": "number",
    "avgPhysiologicalFlow": "number",
    "minSpo2": "number",
    "avgSpo2": "number",
    "avgRespiratoryRate": "number",
    "totalDdaAdjustments": "number",
    "totalSafetyEvents": "number"
  },

  "sessionEvents": [
    {
      "eventType": "string",
      "reason": "string",
      "timestamp": "Date",
      "source": "string",

      "signal": "string",
      "measuredValue": "number",
      "thresholdValue": "number",
      "unit": "string",

      "actionTaken": "string",
      "description": "string"
    }
  ],

  "created_at": "Date",
  "updated_at": "Date"
}
```

</details>

<details>
<summary><strong>plataformOverviews</strong></summary>

#### plataformOverviews

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",

  "pacientId": "ObjectId",
  "playSessionId": "ObjectId",
  "sessionDeviceDataId": "ObjectId",

  "gameDevice": "string",
  "devices": ["string"],

  "playStart": "Date",
  "playFinish": "Date",
  "duration": "number",
  "result": "string",

  "sessionStatus": "string",
  "finishReason": "string",

  "stageId": "number",
  "phase": "number",
  "level": "number",
  "relaxTimeSpawned": "boolean",

  "deepDdaUsed": "boolean",
  "initialPhase": "number",
  "initialLevel": "number",
  "finalPhase": "number",
  "finalLevel": "number",
  "ddaAdjustmentsCount": "number",

  "score": "number",
  "maxScore": "number",
  "scoreRatio": "number",

  "TargetsSpawned": "number",
  "TargetsSuccess": "number",
  "TargetsInsSuccess": "number",
  "TargetsExpSuccess": "number",
  "TargetsFails": "number",
  "TargetsInsFail": "number",
  "TargetsExpFail": "number",

  "ObstaclesSpawned": "number",
  "ObstaclesSuccess": "number",
  "ObstaclesInsSuccess": "number",
  "ObstaclesExpSuccess": "number",
  "ObstaclesFail": "number",
  "ObstaclesInsFail": "number",
  "ObstaclesExpFail": "number",

  "PlayerHp": "number",
  "BorgScale": "number",

  "deviceDataSummary": {
    "minSpo2": "number",
    "avgSpo2": "number",
    "respiratoryFlowPeak": "number"
  },

  "created_at": "Date"
}
```

</details>

<details>
<summary><strong>minigameOverviews</strong></summary>

#### minigameOverviews

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",

  "pacientId": "ObjectId",
  "playSessionId": "ObjectId",

  "gameDevice": "string",
  "minigameName": "string",
  "respiratoryExercise": "string",
  "devices": ["string"],

  "sessionStatus": "string",
  "finishReason": "string",

  "deepDdaUsed": "boolean",
  "ddaAdjustmentsCount": "number",
  "initialDifficulty": "number",
  "finalDifficulty": "number",

  "flowDataRounds": [
    {
      "minigameRound": "number",
      "roundScore": "number",
      "roundFlowScore": "number",
      "sessionDeviceDataId": "ObjectId",
      "roundStatus": "string",
      "finishReason": "string"
    }
  ],

  "created_at": "Date"
}
```

</details>

<details>
<summary><strong>sessionDeviceData</strong></summary>

#### sessionDeviceData

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",

  "pacientId": "ObjectId",
  "playSessionId": "ObjectId",

  "deviceName": "string",
  "deviceType": "string",
  "connectionStatus": "string",

  "startedAt": "Date",
  "finishedAt": "Date",
  "lastConnectionAt": "Date",
  "disconnectedAt": "Date",

  "deviceErrorCode": "string",
  "deviceErrorDescription": "string",

  "deviceSummary": {
    "minValue": "number",
    "maxValue": "number",
    "avgValue": "number",
    "minSpo2": "number",
    "avgSpo2": "number",
    "signalQualityAvg": "number"
  },

  "signals": [
    {
      "signalName": "string",
      "signalType": "string",
      "unit": "string",
      "signalRole": "string",
      "samplingRate": "number",

      "samples": [
        {
          "timestamp": "Date",
          "measuredValue": "number",
          "signalQuality": "number",
          "isValid": "boolean",
          "invalidReason": "string"
        }
      ]
    }
  ],

  "created_at": "Date",
  "updated_at": "Date"
}
```

</details>

<details>
<summary><strong>deepDdaModels</strong></summary>

#### deepDdaModels

```json
{
  "_id": "ObjectId",

  "name": "string",
  "version": "string",
  "algorithm": "string",
  "framework": "string",
  "modelFile": "string",

  "observationSpace": [
    "scoreRatio",
    "targetsSuccessRate",
    "obstaclesFailRate",
    "spo2",
    "respiratoryRate",
    "borgScale",
    "flowPsychic",
    "flowPhysiological"
  ],

  "actionSpace": [
    "KEEP_DIFFICULTY",
    "INCREASE_DIFFICULTY",
    "DECREASE_DIFFICULTY",
    "PAUSE_SESSION",
    "INTERRUPT_SESSION"
  ],

  "isActive": "boolean",

  "created_at": "Date",
  "updated_at": "Date"
}
```

</details>

<details>
<summary><strong>deepDdaDecisions</strong></summary>

#### deepDdaDecisions

```json
{
  "_id": "ObjectId",

  "playSessionId": "ObjectId",
  "pacientId": "ObjectId",
  "deepDdaModelId": "ObjectId",

  "timestamp": "Date",

  "observation": {
    "phase": "number",
    "level": "number",
    "scoreRatio": "number",
    "targetsSuccessRate": "number",
    "obstaclesFailRate": "number",

    "spo2": "number",
    "respiratoryRate": "number",
    "borgScale": "number",

    "flowPsychic": "number",
    "flowPhysiological": "number"
  },

  "action": {
    "actionType": "string",
    "description": "string"
  },

  "previousGameParameterId": "ObjectId",
  "newGameParameterId": "ObjectId",

  "reward": {
    "value": "number",
    "reason": "string"
  },

  "resultingState": {
    "phase": "number",
    "level": "number",
    "spo2": "number",
    "scoreRatio": "number"
  },

  "created_at": "Date"
}
```

</details>

<details>
<summary><strong>gameParameterSnapshots</strong></summary>

#### gameParameterSnapshots

```json
{
  "_id": "ObjectId",

  "playSessionId": "ObjectId",
  "pacientId": "ObjectId",

  "source": "string",
  "basedOnParameterId": "ObjectId",

  "stageId": "number",
  "phase": "number",
  "level": "number",

  "ObjectSpeedFactor": "number",
  "HeightIncrement": "number",
  "HeightUpThreshold": "number",
  "HeightDownThreshold": "number",
  "SizeIncrement": "number",
  "SizeUpThreshold": "number",
  "SizeDownThreshold": "number",
  "Loops": "number",

  "gameScript": [
    {
      "ObjectType": "string",
      "DifficultyFactor": "number",
      "PositionYFactor": "number",
      "PositionXSpacing": "number"
    }
  ],

  "changeReason": "string",
  "created_at": "Date"
}
```

</details>

---

#### 5.3 Principais Componentes

A melhoria proposta para o I Blue It mantém a estrutura principal do sistema biomédico atual, mas adiciona componentes voltados ao Flow Psicofisiológico com DeepDDA, permitindo que o sistema utilize dados do jogo, dados respiratórios, biossinais e percepção de esforço para apoiar o ajuste dinâmico de dificuldade durante a sessão terapêutica.

Nesse sentido este trabalho dá continuidade à tese de Dias (2024), implementando no sistema I Blue It a integração prática do Flow Psicofisiológico com DeepDDA, substituindo dados emulados por dados coletados durante a sessão e ajustando o modelo de dados, o fluxo da sessão, o registro de decisões da IA e a visualização dos resultados.[2]

Nesse escopo, o sistema atual já possui componentes como cadastro de jogador, calibração respiratória, histórico de uso, registros de dados da plataforma e dos minigames, além de dashboards para acompanhamento do quadro por parte dos profissionais da saúde. A melhoria amplia esse sistema ao incorporar o monitoramento fisiológico, o registro das decisões da IA, o controle de segurança e os ajustes dinâmicos de dificuldade realizados pelo DeepDDA.

Abaixo consta, em duas partes, uma lista com os componentes do sistema e suas respectivas funções ou alterações feitas pela melhoria, consistindo na primeira parte os componentes já presentes no ecossistema atual e, na segunda, os novos módulos adicionados ou aprofundados pela melhoria.

---

#### 5.3.1 - Componentes já presentes no ecossistema atual

Os componentes desta subseção são descritos a partir dos repositórios e trabalhos do ecossistema I Blue It. Eles não estão contidos nem foram executados no checkout de firmware auditado. Para uma alegação de integração, cada componente deverá ser fixado por repositório/commit e coberto por teste ponta a ponta.

#### Jogo / Plataforma I Blue It

A plataforma é o componente principal do jogo. Nela, o paciente controla o personagem Blue por meio da respiração, realizando ações como alcançar alvos e desviar de obstáculos.

Na melhoria proposta, esse componente é mantido, mas passa a se comunicar com o módulo DeepDDA. Dessa forma, além de executar a sessão terapêutica, o jogo passa a fornecer dados de desempenho, fase, nível, pontuação, acertos, erros, alvos, obstáculos e estado atual da sessão para que a IA possa avaliar o desempenho psicofisiológico do paciente.

Além disso, o jogo pode receber ações da IA relacionadas ao ajuste dinâmico de dificuldade, como manter, aumentar ou reduzir o desafio, alterar parâmetros do exergame, pausar a sessão ou interrompê-la em caso de risco fisiológico.

---

#### Cadastro e Perfil do Jogador

O sistema atual já possui cadastro de jogador e carregamento dos dados do paciente. Esse componente permite identificar o jogador e associar suas sessões ao seu histórico de uso.

Na melhoria, esse componente passa a associar o perfil do jogador também aos dados psicofisiológicos usados pelo DeepDDA. Assim, o histórico do paciente pode ser utilizado para análise de desempenho, recomendação de parâmetros, acompanhamento da evolução terapêutica e registro das decisões tomadas pela IA durante as sessões.

---

#### Calibração Respiratória

O I Blue It já possui calibração respiratória antes da execução da plataforma e dos minigames. Essa calibração permite ajustar os parâmetros respiratórios do jogo conforme a capacidade do paciente.

Na melhoria, a calibração respiratória não é substituída. Ela passa a compor o conjunto de dados iniciais utilizados pelo Flow Psicofisiológico, servindo como base para o setup inicial do exergame e para a avaliação do desempenho fisiológico durante a sessão.

Além dos dados respiratórios já existentes, a sessão passa a considerar também biossinais, como SpO2, quando disponíveis, para que o DeepDDA tenha uma visão mais completa do estado do paciente.

---

#### Histórico e Persistência de Dados

O sistema atual já registra dados como histórico, calibração, dados da plataforma e minigames. Esses dados podem ser usados pelos profissionais como base de acompanhamento do desempenho do paciente.

A melhoria se apoia nesse componente, mas amplia o tipo de informação registrada. Além dos dados de desempenho, o sistema passa a registrar dados psicofisiológicos, decisões da IA, ações aplicadas no jogo, recompensas calculadas e parâmetros antes e depois dos ajustes realizados pelo DeepDDA.

| Novo dado registrado | Finalidade |
|---|---|
| Status da sessão | Identificar se a sessão foi concluída, pausada ou interrompida |
| Dados de biossinais | Registrar SpO2 e outros sinais fisiológicos |
| Observações do DeepDDA | Armazenar o estado analisado pela IA |
| Ação escolhida pela IA | Registrar se a dificuldade foi mantida, aumentada, reduzida, pausada ou interrompida |
| Recompensa calculada | Registrar a avaliação usada no aprendizado por reforço |
| Parâmetros anteriores | Saber qual configuração estava ativa antes da decisão |
| Parâmetros novos | Registrar o ajuste aplicado pela IA |
| Motivo da decisão | Justificar a ação tomada pelo agente |
| Momento da decisão | Identificar em qual fase, nível ou instante ocorreu o ajuste |
| Observação do terapeuta | Permitir registro clínico complementar |

---

#### Dashboards / Relatórios de Acompanhamento

O ecossistema do I Blue It também possui recursos voltados à visualização de dados e acompanhamento profissional, como dashboards, gráficos e relatórios.

Na melhoria, esse componente pode ser aproveitado para destacar não apenas os dados de desempenho, mas também os dados relacionados ao Flow Psicofisiológico. Assim, os dashboards passam a apresentar informações sobre biossinais, ajustes dinâmicos, decisões do DeepDDA, evolução da dificuldade, pausas, interrupções e tolerância fisiológica do paciente durante a atividade.

---

#### IA / Ajuste Dinâmico de Dificuldade

No escopo da melhoria, a IA deixa de ser tratada como um recurso separado e passa a ser o núcleo do Flow Psicofisiológico. O DeepDDA atua durante a sessão, analisando dados do jogo, dados respiratórios, biossinais e percepção de esforço para ajustar dinamicamente a dificuldade do exergame.

Esse componente tem como objetivo manter o equilíbrio entre desafio, segurança, conforto físico, conforto motivacional e diversão, evitando que o paciente fique em um estado de fadiga, marasmo, frustração ou tédio.

---

#### 5.3.2 - Componentes adicionados ou aprofundados pela melhoria

#### Módulo de Monitoramento Psicofisiológico

Este é um dos principais componentes da melhoria. Ele recebe os dados fisiológicos e respiratórios do paciente durante a sessão, principalmente fluxo respiratório, a saturação sanguínea e a frequência respiratória.

Sua função é fornecer ao DeepDDA uma visão do estado atual do paciente. Esses dados são utilizados para avaliar se o desafio do jogo está adequado à condição fisiológica e psíquica do paciente durante a sessão.

---

#### Módulo DeepDDA

O módulo DeepDDA é o agente de Inteligência Artificial responsável por realizar o ajuste dinâmico de dificuldade no I Blue It. Ele observa o estado atual da sessão, interpreta os dados do paciente e decide qual ação deve ser tomada no jogo.

Esse módulo utiliza dados como desempenho no jogo, fase, nível, pontuação, acertos, erros, saturação sanguínea e frequência respiratória, escala de Borg e demais informações psicofisiológicas disponíveis.

| Entrada analisada | Finalidade |
|---|---|
| Pontuação | Avaliar desempenho geral no jogo |
| Acertos e erros | Medir sucesso nas tarefas propostas |
| Fase e nível | Identificar o desafio atual |
| Dados respiratórios | Avaliar execução do exercício terapêutico |
| SpO2 | Verificar segurança fisiológica |
| Escala de Borg | Considerar percepção subjetiva de esforço |
| Histórico do paciente | Apoiar decisões mais personalizadas |

---

#### Módulo de Observação do Estado

Esse módulo organiza os dados que serão enviados ao DeepDDA em cada momento da sessão. Ele transforma os dados coletados pelo jogo e pelos dispositivos em um estado observável pela IA.

Esse estado pode conter dados de desempenho, dados fisiológicos, dados respiratórios e dados subjetivos do paciente. A partir dessa observação, o DeepDDA decide se deve manter, aumentar ou reduzir a dificuldade, ou se deve acionar uma pausa/interrupção por segurança.

Exemplo de estado observado:

| Dado observado | Exemplo |
|---|---|
| Fase atual | Fase 2 |
| Nível atual | Nível 3 |
| Desempenho | 78% |
| SpO2 | 93% |
| Escala de Borg | 4 |
| Erros em obstáculos | 3 |
| Acertos em alvos | 12 |

---

#### Módulo de Decisão do DeepDDA

Esse módulo representa a etapa em que a IA escolhe uma ação com base no estado observado. A decisão pode envolver a manutenção da dificuldade, o aumento do desafio, a redução do desafio, a pausa da sessão ou a interrupção por segurança.

| Condição identificada | Ação possível do sistema |
|---|---|
| Desempenho adequado e sinais estáveis | Mantém a dificuldade |
| Desempenho alto e sinais estáveis | Aumenta gradualmente a dificuldade |
| Desempenho baixo ou sinais de esforço elevado | Reduz a dificuldade |
| SpO2 abaixo do limite de alerta | Pausa a sessão ou reduz o desafio |
| SpO2 abaixo do limite crítico | Interrompe a sessão |
| Sinal fisiológico inválido ou desconectado | Pausa a sessão e solicita verificação |

---

#### Módulo de Ação no Jogo

Esse módulo aplica no jogo a decisão tomada pelo DeepDDA. Ele é responsável por transformar a ação da IA em alterações concretas na sessão.

As ações podem envolver ajustes de dificuldade, alteração de parâmetros do jogo ou controle da sessão.

| Ação da IA | Efeito no jogo |
|---|---|
| Manter dificuldade | O jogo continua com a configuração atual |
| Aumentar dificuldade | A fase, nível, velocidade ou desafio pode ser elevado |
| Reduzir dificuldade | A fase, nível, velocidade ou desafio pode ser reduzido |
| Pausar sessão | O jogo é temporariamente interrompido |
| Interromper sessão | A sessão é encerrada antes do previsto |

---

#### Módulo de Recompensa

Esse módulo calcula a recompensa usada pelo aprendizado por reforço. A recompensa indica se a ação tomada pela IA foi adequada ou não para o estado do paciente.

A recompensa pode considerar desempenho, segurança, conforto físico, conforto motivacional e equilíbrio da dificuldade. Assim, o DeepDDA aprende a buscar ações que mantenham o paciente em um estado adequado de Flow Psicofisiológico.

| Situação | Tipo de recompensa |
|---|---|
| Bom desempenho com sinais estáveis | Recompensa positiva |
| Desafio adequado à capacidade do paciente | Recompensa positiva |
| SpO2 em queda | Penalidade |
| Excesso de esforço percebido | Penalidade |
| Dificuldade muito baixa | Penalidade por marasmo/tédio |
| Dificuldade muito alta | Penalidade por fadiga/frustração |

---

#### Módulo de Snapshots de Parâmetros

Esse módulo registra os parâmetros do jogo antes e depois das decisões tomadas pela IA. Ele permite rastrear como o DeepDDA modificou a sessão durante o uso.

Esse registro é importante porque o sistema precisa saber qual configuração estava ativa antes da decisão, qual nova configuração foi aplicada e por qual motivo o ajuste ocorreu.

| Dado registrado | Finalidade |
|---|---|
| Parâmetro anterior | Saber como o jogo estava configurado |
| Novo parâmetro | Saber o que foi alterado |
| Motivo da alteração | Justificar a decisão da IA |
| Momento da alteração | Identificar quando o ajuste ocorreu |
| Sessão associada | Relacionar o ajuste ao histórico do paciente |

---

#### Módulo de Controle de Estado da Sessão

Esse módulo controla a situação atual da sessão terapêutica. Ele permite que o sistema diferencie uma sessão concluída normalmente de uma sessão pausada, retomada ou interrompida.

No escopo do Flow Psicofisiológico, esse módulo não substitui o DeepDDA. Ele apenas registra e controla o estado da sessão conforme as decisões tomadas pelo sistema ou pelo terapeuta.

| Estado da sessão | Descrição |
|---|---|
| Em andamento | Sessão ocorrendo normalmente |
| Pausada | Sessão temporariamente parada |
| Retomada | Sessão reiniciada após uma pausa |
| Interrompida | Sessão encerrada antes do previsto |
| Finalizada | Sessão concluída normalmente |

---

#### Módulo de Registro de Decisões e Eventos

Esse módulo registra os eventos importantes ocorridos durante a sessão. Ele armazena tanto eventos de segurança, como pausas e interrupções, quanto decisões do DeepDDA relacionadas ao ajuste dinâmico de dificuldade.

| Dado | Exemplo |
|---|---|
| Tipo do evento | Ajuste de dificuldade, pausa, retomada, interrupção |
| Motivo | Queda de SpO2, baixo desempenho, esforço elevado |
| Horário do evento | 10:35 |
| Fase e nível | Fase 2, Nível 3 |
| SpO2 registrada | 88% |
| Ação da IA | Reduzir dificuldade |
| Recompensa | -0.5 |
| Observação | Paciente relatou cansaço |

---

#### Módulo de Setup Terapêutico e Parâmetros do Exergame

Esse módulo permite definir os parâmetros iniciais da sessão antes do início do jogo. Ele pode utilizar dados de calibração respiratória, histórico do paciente, perfil clínico e recomendações do sistema para configurar o setup inicial.

Esses parâmetros servem como ponto de partida para o DeepDDA, que poderá ajustá-los dinamicamente durante a sessão.

| Parâmetro | Exemplo |
|---|---|
| Fase inicial | Fase 1 |
| Nível inicial | Nível 2 |
| Velocidade dos objetos | 1.0 |
| Limite mínimo de SpO2 | 90% |
| Tempo máximo de sessão | 10 minutos |
| Escala de Borg inicial | 3 |
| Permitir ajustes automáticos | Sim |

---

#### Módulo de Relatório Psicofisiológico da Sessão

Esse módulo organiza os dados da sessão em uma visualização útil para o profissional. Ele complementa os relatórios já existentes, acrescentando informações sobre Flow Psicofisiológico, decisões da IA, ajustes de dificuldade, segurança e tolerância fisiológica do paciente durante a atividade.

| Informação | Utilidade |
|---|---|
| Sessão finalizada ou interrompida | Saber se o exercício foi concluído |
| Quantidade de ajustes da IA | Identificar quanto o jogo precisou se adaptar |
| Motivos dos ajustes | Apoiar decisão terapêutica |
| Menor SpO2 registrada | Avaliar segurança fisiológica |
| Evolução da dificuldade | Observar progressão ou redução do desafio |
| Recompensas calculadas | Avaliar resposta do agente |
| Observações do terapeuta | Registrar contexto clínico |

---

#### Resumo dos componentes e alterações

| Componente | Situação | Papel na melhoria |
|---|---|---|
| Jogo / Plataforma | Já existente | Passa a enviar dados ao DeepDDA e receber ações de ajuste |
| Cadastro e Perfil | Já existente | Associa paciente, histórico, sessões e decisões da IA |
| Calibração Respiratória | Já existente | Continua sendo usada como base respiratória e entrada do setup |
| Histórico e Persistência | Já existente | É ampliado para registrar biossinais, decisões, recompensas e parâmetros |
| Dashboards / Relatórios | Já existente no ecossistema | Passa a exibir dados psicofisiológicos, ajustes e decisões da IA |
| IA / Ajuste Dinâmico de Dificuldade | Aprofundado pela melhoria | Torna-se o núcleo do Flow Psicofisiológico com DeepDDA |
| Monitoramento Psicofisiológico | Adicionado/aprofundado | Captura SpO2, frequência respiratória e percepção de esforço |
| Módulo DeepDDA | Novo/aprofundado | Observa o estado da sessão e decide ações de dificuldade ou segurança |
| Observação do Estado | Novo | Organiza os dados que serão analisados pela IA |
| Decisão do DeepDDA | Novo | Define manter, aumentar, reduzir, pausar ou interromper |
| Ação no Jogo | Novo | Aplica no jogo a ação decidida pela IA |
| Recompensa | Novo | Avalia se a ação tomada foi adequada ao estado do paciente |
| Snapshots de Parâmetros | Novo | Registra parâmetros antes e depois dos ajustes |
| Controle de Estado da Sessão | Novo/aprofundado | Registra sessão em andamento, pausada, retomada, interrompida ou finalizada |
| Registro de Decisões e Eventos | Novo | Salva decisões da IA, eventos, motivos e contexto |
| Setup Terapêutico e Parâmetros | Novo/aprofundado | Define configuração inicial para a sessão e para o DeepDDA |
| Relatório Psicofisiológico | Novo/aprofundado | Exibe desempenho, biossinais, ajustes e segurança da sessão |

---
## 5.4 Stack Tecnológica

O sistema I Blue It é composto por diferentes camadas tecnológicas: o jogo sério, os dispositivos biomédicos, a comunicação entre hardware e software, o back-end, o banco de dados, o painel web e os módulos de inteligência artificial. Abaixo consta uma lista simplificada das stacks no sistema atual sem a melhoria.

#### Stack atual do sistema

“Stack atual do sistema” refere-se ao ecossistema I Blue It documentado nas fontes externas. Neste repositório, foram verificados somente C, ESP-IDF, FreeRTOS, CMake, ESP32-C3, I2C e serial. As demais tecnologias abaixo não constituem implementação confirmada neste checkout.

| Camada | Tecnologias contempladas |
|---|---|
| Jogo sério | Unity, C# |
| Dispositivos biomédicos | PITACO, MANO-BD, Arduino/microcontroladores |
| Comunicação | USB/Serial |
| Arquitetura multimodal | 123-SGR |
| Inteligência Artificial | DeepDDA, ML-Agents, TensorFlow, PyTorch |
| Back-end/API | Node.js, Microsoft Azure Functions |
| Banco de dados | MongoDB Atlas, Mongoose |
| Dashboard web | React, Material UI, Recharts, Axios |
| Infraestrutura | Docker, Nginx |

A melhoria, por sua vez, adiciona novo componente de hardware, novas funções e ajustes, porém tendo sempre em mente o ecossistema em que está inserida, sendo assim priorizamos e não alteramos as stacks já presentes no sistema. Tendo isso em mente, abaixo está a lista de componentes adicionados, suas stacks e justificativas.

#### Stack adicionada pela melhoria proposta

| Componente adicionado | Stack / tecnologia utilizada | Justificativa |
|---|---|---|
| Oxímetro de pulso | Sensor biomédico / hardware de monitoramento | Adicionado para capturar dados fisiológicos do paciente durante a sessão, principalmente SpO2. |
| Leitura do oxímetro | Firmware em C/C++ com ESP-IDF | Utilizado para programar o microcontrolador responsável pela leitura dos dados do oxímetro. |
| Integração com o jogo | Unity e C# | Utilizada para receber os dados do oxímetro dentro do jogo e acionar ações como pausa, retomada ou interrupção da sessão. |
| Registro de eventos da sessão | Node.js e Azure Functions | Adicionado para permitir que a API registre eventos como pausa, retomada, interrupção, motivo da interrupção e horário da ocorrência. |
| Módulo de monitoramento fisiológico | C# | Adicionado para interpretar os dados de SpO2, comparando-os com limites de segurança definidos para o paciente. |
| Controle de estado da sessão | C# | Adicionado para registrar e controlar os estados da sessão, como em andamento, pausada, retomada, interrompida ou finalizada. |
| Regras de pausa e interrupção | C# | Utilizadas para pausar ou interromper a sessão quando os sinais fisiológicos indicarem risco, sem alterar diretamente a mecânica principal do jogo. |
| Persistência dos novos dados | MongoDB Atlas e Mongoose | Utilizada para armazenar os novos dados da melhoria, como valores fisiológicos, estado da sessão e eventos de segurança. |
| Atualização do dashboard | React, Material UI, Recharts e Axios | Adicionada para permitir que o profissional visualize pausas, interrupções e dados fisiológicos coletados durante a sessão. |
| Logs de segurança | Node.js, MongoDB Atlas e Mongoose | Adicionados para garantir rastreabilidade dos eventos críticos, permitindo análise posterior pelo profissional ou equipe técnica. |

---

# 6. Segurança e Privacidade

O ecossistema I Blue It, em sua versão 5.0, manipula dados sensíveis relacionados ao acompanhamento terapêutico de pacientes em sessões de reabilitação respiratória. Esses dados incluem informações de cadastro, calibração respiratória, histórico de sessões, desempenho no jogo, parâmetros definidos pelo fisioterapeuta e sinais fisiológicos utilizados pelo sistema para adaptação da dificuldade. Tais dados são utilizados em diversas camadas de tecnologias e protocolos, os quais já foram citados ao longo deste documento, abaixo, podemos ver uma abstração das principais preocupações de segurança e como são sanadas já pelo modelo atual: 

As medidas abaixo são alegações do ecossistema/documentação externa e não foram verificadas por teste de segurança nesta auditoria. Antes de tratar o conjunto como controle confirmado, devem ser fixados os commits, avaliados autenticação/autorização, gestão de segredos, criptografia, logs, retenção, exclusão e resposta a incidentes.

| Preocupação de segurança                          | Aplicação no I Blue It 5.0                                                                                                                                                                            |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Autenticação de usuários**                      | O sistema atual utiliza acesso por **e-mail e senha**, permitindo que apenas usuários cadastrados acessem o ambiente.                                                                                 |
| **Autorização por roles**                         | O sistema diferencia os perfis de acesso por **roles**, principalmente entre **paciente** e **fisioterapeuta**, limitando as ações disponíveis para cada tipo de usuário.                             |
| **Controle de acesso do paciente**                | O paciente acessa apenas os próprios dados, como histórico, sessões e informações relacionadas ao seu acompanhamento.                                                                                 |
| **Controle de acesso do fisioterapeuta**          | O fisioterapeuta acessa os dados dos pacientes vinculados ao seu acompanhamento, podendo visualizar informações de sessões e exportar dados quando autorizado.                                        |
| **Exportação controlada em CSV**                  | Os dados podem ser exportados em **CSV** pelo fisioterapeuta autorizado, mantendo a retirada de informações restrita ao perfil profissional responsável.                                              |
| **Comunicação segura via HTTPS**                  | A comunicação entre o sistema web, o backend e os serviços associados ocorre por **HTTPS/TLS**, protegendo os dados trafegados contra interceptação durante a transmissão.                            |
| **Arquitetura cliente-servidor**                  | O sistema separa interface, backend e banco de dados. Com isso, pacientes e fisioterapeutas não acessam diretamente a base de dados, mas passam pela aplicação.                                       |
| **Comunicação frontend-backend**                  | A aplicação web se comunica com o backend por requisições HTTP seguras, com envio de dados estruturados, como JSON, permitindo que o backend valide usuário, role e dados solicitados.                |
| **Backend como camada intermediária**             | O backend centraliza as regras de acesso, valida as requisições e controla quais dados podem ser consultados, gravados ou exportados.                                                                 |
| **Comunicação jogo-backend**                      | Após a sessão, o jogo envia os dados coletados ao backend, mantendo o vínculo entre jogo, paciente, sessão e registros armazenados.                                                                   |
| **Envio controlado da sessão**                    | Os dados da sessão não são enviados de forma isolada; eles são associados ao paciente, à sessão e ao contexto terapêutico correspondente.                                                             |
| **Comunicação local com dispositivos de captura** | Dispositivos como o **PITACO** se comunicam localmente com o jogo por conexão física/local, como USB/serial, reduzindo a exposição direta do sensor na rede.                                          |
| **Separação entre sensor, jogo e banco**          | O dispositivo captura os sinais respiratórios, o jogo processa a sessão e o backend armazena os dados, evitando que o sensor tenha acesso direto ao banco de dados.                                   |
| **Banco de dados centralizado**                   | Os dados são armazenados em **MongoDB em nuvem**, acessado pela aplicação/backend e não diretamente pelos usuários finais.                                                                            |
| **Restrição de acesso ao banco**                  | O acesso ao banco ocorre por credenciais da aplicação/backend, reduzindo a possibilidade de acesso direto por paciente, fisioterapeuta ou jogo fora do fluxo esperado.                                |
| **Organização por sessão**                        | Os dados coletados são vinculados à sessão realizada, permitindo relacionar paciente, fisioterapeuta, desempenho e histórico terapêutico.                                                             |
| **Rastreabilidade por usuário autenticado**       | Como o acesso ocorre por usuários identificados, ações como visualização, exportação e consulta podem ser relacionadas ao perfil responsável.                                                         |
| **Proteção dos dados em trânsito**                | O uso de **HTTPS/TLS** protege os dados durante o tráfego entre cliente, backend e serviços do sistema.                                                                                               |
| **Proteção contra falhas de controle de acesso**  | A separação entre paciente e fisioterapeuta atua como proteção contra falhas de controle de acesso, uma das categorias tratadas pela OWASP Top 10.                                                    |
| **Proteção contra falhas criptográficas**         | O uso de HTTPS/TLS no tráfego dos dados contribui para mitigar falhas criptográficas relacionadas à exposição de dados sensíveis em trânsito.                                                         |
| **Proteção contra injeção e dados inválidos**     | Como as requisições passam pelo backend antes de chegar ao banco, o sistema possui uma camada central para validação dos dados recebidos do jogo e da aplicação web.                                  |
| **Proteção contra exposição direta do banco**     | O banco de dados não é acessado diretamente pela interface do usuário, mas por meio do backend, reduzindo riscos de exposição indevida.                                                               |

O modelo atual contempla medidas básicas associadas à autenticação, autorização, criptografia em trânsito, controle de acesso e separação de camadas, que se relacionam com riscos presentes na OWASP Top 10, assim já apresentando nativamente um foco em segurança.

Ao adicionar o módulo SpO2 ao PITACO, os controles de dados precisarão ser reavaliados em todas as camadas. USB serial reduz exposição direta à rede, mas não fornece, por si só, autenticação, confidencialidade, integridade ou associação correta a paciente e sessão. Jogo, InfoChart e backend deverão demonstrar os controles aplicáveis por revisão e testes.

---

## 6.1 Privacidade e LGPD

Abaixo consta uma lista de todos os dados coletados (já imaginando um cenário com a melhoria implantada) adjunto de onde ele é armazenado e processo de exclusão:

| Categoria                                 | Dados coletados                                                                                                                                                                                | Como são armazenados no modelo atual                                                                                                                                                                                                                      | Como podem ser removidos                                                                                                                                                                                          |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cadastro do paciente**                  | Nome, sexo, data de nascimento, peso, altura, etnia, condição respiratória e observações clínicas                                                                                              | Coleção `Pacient` no MongoDB Atlas, via backend em Azure Functions/Mongoose. O schema público mostra campos como `name`, `sex`, `birthday`, `condition`, `weight`, `height`, `ethnicity` e `observations`.                                                | Pela rota `DELETE /pacients/{pacientId}`. O backend possui uma função `DeletePacient` que remove o paciente mediante `GameToken`.                                                                                 |
| **Capacidades respiratórias do paciente** | Pico inspiratório, pico expiratório, duração da inspiração, duração da expiração e frequência respiratória para PITACO, Manovacuômetro e Cinta                                                 | Também ficam no documento `Pacient`, em `capacitiesPitaco`, `capacitiesMano` e `capacitiesCinta`.                                                                                                                                                         | Removidas junto ao cadastro do paciente, se a exclusão completa for executada.                                                                                                                                    |
| **Conta de acesso**                       | Nome completo, usuário, credencial, e-mail, papel/perfil de acesso, vínculo com paciente e token do jogo                                                                                        | Coleção `UserAccount`, com campos `fullname`, `username`, `password`, `email`, `role`, `pacientId` e `gameToken`. O schema exemplificativo não comprova hashing, política de senha ou gestão segura de tokens; esses controles precisam ser verificados no backend. | A função documentada `DeletePacient` remove a conta vinculada ao `pacientId`; integridade e completude da exclusão ainda exigem teste. |
| **Calibração respiratória**               | Dispositivo usado, exercício calibrado e valor de calibração                                                                                                                                   | Coleção `CalibrationOverview`, com `pacientId`, `gameDevice`, `calibrationExercise` e `calibrationValue`.                                                                                                                                                 | A exclusão completa remove registros de `CalibrationOverview` associados ao paciente.                                                                                                                             |
| **Parâmetros personalizados do jogo**     | Fase, nível, velocidade dos objetos, quantidade de loops, incrementos de altura/tamanho e limiares de ajuste                                                                                   | Coleção `GameParameter`, associada ao `pacientId`.                                                                                                                                                                                                        | **Ponto de atenção:** a função `DeletePacient` atual não mostra remoção de `GameParameter`, então esses dados devem ser incluídos na rotina de exclusão para adequação à LGPD.                                    |
| **Sessão/jogada da plataforma**           | Início, fim, duração, resultado, fase, nível, pontuação, pontuação máxima, razão de pontuação, vida do jogador, Borg, alvos gerados/capturados/falhados e obstáculos gerados/evitados/falhados | Coleção `PlataformOverview`. Cada jogada gera um registro com `pacientId`, `playStart`, `playFinish`, `duration`, `result`, `stageId`, `phase`, `level`, `score`, `BorgScale`, entre outros campos.                                                       | A exclusão completa remove `PlataformOverview` do paciente.                                                                                                                                                       |
| **Dados brutos dos dispositivos**         | Nome do dispositivo, valor medido e timestamp. Exemplo: `deviceName`, `flowValue`, `timestamp`                                                                                                 | Coleção `FlowDataDevice`, separada dos resumos da sessão. A plataforma salva uma referência `flowDataDevicesId` para esses dados brutos.                                                                                                                  | **Ponto crítico:** a função `DeletePacient` atual não remove explicitamente `FlowDataDevice`. Assim, dados brutos podem ficar órfãos no banco se não forem apagados por referência antes da exclusão dos resumos. |
| **Minigames**                             | Nome do minigame, exercício respiratório, rodada, pontuação da rodada, pontuação do fluxo e referência aos dados dos dispositivos                                                              | Coleção `MinigameOverview`, com referências para `FlowDataDevice`.                                                                                                                                                                                        | A exclusão completa remove `MinigameOverview`, mas deve também remover os `FlowDataDevice` referenciados.                                                                                                         |
| **Sessão clínica/dia de uso**             | Identificador do paciente e número da sessão                                                                                                                                                   | Coleção `PlaySession`, com `pacientId` e `sessionNumber`.                                                                                                                                                                                                 | A função `DeletePacient` remove `PlaySession` do paciente.                                                                                                                                                        |
| **SpO2 / biossinais da melhoria**         | Saturação de oxigênio e, possivelmente, eventos de alerta, pausa ou interrupção por queda de SpO2                                                                                              | Na tese, o oxímetro entra como dispositivo de monitoramento fisiológico para segurança do paciente; porém, no backend público consultado, os validadores aceitam PITACO, Manovacuômetro e Cinta, mas ainda não listam “Oxímetro” como dispositivo válido. | Para a melhoria, a remoção deve seguir o mesmo vínculo por `pacientId`, mas o schema/validador precisa ser atualizado para garantir que os dados de SpO2 também sejam apagados.                                   |

Esses dados são propostos para processamento durante a sessão, análise posterior e eventual apoio à segurança. O protótipo não garante segurança clínica. Compartilhamento, acesso e eventual uso por terceiros devem seguir base legal, consentimento quando aplicável, minimização e governança documentada; não podem ser inferidos apenas deste RFC.

Abaixo, podemos ver uma abstração do fluxo de captura e processamento dos dados pelo software:

```code
Pitaco/Oxímetro
   ↓ capta os dados
Unity / I Blue It
   ↓ envia JSON com GameToken
Azure Function
   ↓ valida token e dados
MongoDB Atlas
   ↓ armazena por coleções
Health InfoCharts
   ↓ consulta e exibe ao terapeuta/paciente
```
No modelo proposto, os dados são centralizados em MongoDB e associados por identificadores. A possibilidade de exclusão completa ainda precisa ser demonstrada: o próprio levantamento identifica possíveis lacunas para `GameParameter` e `FlowDataDevice`. A rotina deve ser transacionalmente testada, abranger referências e backups conforme a política de retenção e produzir evidência auditável da solicitação e do resultado.

---

# 7. Planejamento do Projeto

O cronograma foi organizado em marcos de desenvolvimento, priorizando primeiro a preparação do ambiente e a prova de conceito do módulo SpO2, depois a integração com o jogo, backend, banco de dados, dashboard e, por fim, a etapa de testes, ajustes e documentação.

| Marco | Descrição | Prazo |
|---|---|---|
| M1 | Setup do ambiente de desenvolvimento, análise do código existente do I Blue It, definição dos pontos de integração com o PITACO, Unity, backend, banco de dados e dashboard. | 27/07/2026 a 07/08/2026 |
| M2 | Prova de conceito da leitura do sensor SpO2 integrado ao PITACO ampliado, incluindo captura inicial de saturação sanguínea, validação de contato e testes com dados simulados. | 10/08/2026 a 21/08/2026 |
| M3 | Integração inicial entre o módulo SpO2 e o jogo I Blue It, permitindo que o Unity receba dados fisiológicos em tempo de execução sem comprometer a captura respiratória já existente. | 24/08/2026 a 04/09/2026 |
| M4 | Implementação da validação, filtragem e tratamento dos sinais fisiológicos, incluindo identificação de leituras inválidas, perda de sinal, mau posicionamento do sensor e inconsistências nos dados. | 07/09/2026 a 18/09/2026 |
| M5 | Implementação das regras de monitoramento fisiológico, alertas de segurança, recomendação de pausa e interrupção automática da sessão em casos críticos de SpO2. | 21/09/2026 a 02/10/2026 |
| M6 | Atualização do backend, API e modelo de dados para registrar SpO2, eventos de alerta, pausas, interrupções e associação desses dados à sessão terapêutica. | 05/10/2026 a 16/10/2026 |
| M7 | Integração dos dados fisiológicos ao módulo DeepDDA, permitindo que a IA utilize SpO2 como parâmetro adicional no ajuste dinâmico de dificuldade e nas decisões de segurança. | 19/10/2026 a 30/10/2026 |
| M8 | Atualização do dashboard clínico Health InfoCharts para exibir dados de saturação sanguínea, eventos de pausa/interrupção, resumo fisiológico da sessão e histórico dos novos registros. | 02/11/2026 a 13/11/2026 |
| M9 | Consolidação do MVP funcional da melhoria, integrando PITACO ampliado, módulo SpO2, jogo, backend, banco de dados, dashboard e registros de eventos da sessão. | 16/11/2026 a 20/11/2026 |
| M10 | Testes funcionais, testes de integração, testes com dados simulados, verificação dos requisitos funcionais e não funcionais, correções e ajustes finais. | 23/11/2026 a 04/12/2026 |
| M11 | Finalização da documentação técnica, revisão do RFC, organização dos resultados, preparação da apresentação e entrega final da melhoria. | 07/12/2026 a 11/12/2026 |

## 7.1 Entregas Esperadas por Etapa

| Etapa | Entrega esperada |
|---|---|
| Setup e estudo do sistema | Ambiente configurado e pontos de integração identificados |
| Prova de conceito do SpO2 | Leitura inicial do sensor validada com dados reais ou simulados |
| Integração com o jogo | Unity recebendo dados fisiológicos durante a sessão |
| Monitoramento fisiológico | Regras de alerta, pausa e interrupção implementadas |
| Persistência dos dados | Banco de dados e backend preparados para armazenar os novos registros |
| Integração com DeepDDA | IA considerando SpO2 e biossinais no ajuste da sessão |
| Dashboard clínico | Dados de saturação sanguínea e eventos de segurança visíveis ao terapeuta |
| MVP funcional | Fluxo completo da melhoria operando de forma integrada |
| Testes e ajustes | Requisitos verificados e falhas corrigidas |
| Entrega final | Documentação, apresentação e versão final da proposta concluídas |

---

# 8. Referências

- [1]SANTOS, Adam Mews dos; GRIMES, Renato Hartmann; HOUNSELL, Marcelo da Silva; NOVELETTO, Fabrício; SOARES, Antônio Vinícius; SILVA, Helton Eckermann da. I Blue It: Um Jogo Sério para auxiliar na Reabilitação Respiratória. SBGames, 2018.
- [2] DIAS, Claudinei. Flow Psicofisiológico em Jogos Digitais: Inteligência Artificial em Jogos Sérios Multimodais para Reabilitação Respiratória. Tese de Doutorado, UDESC, 2024.
- [3] GRIMES, Renato Hartmann. **Sistema Biomédico com Jogo Sério e Dispositivo Especial para Reabilitação Respiratória**. Dissertação de Mestrado, Universidade do Estado de Santa Catarina, Joinville, 2018.

- [4] DIAS, Claudinei; ROMAGNO, Amilto; HOUNSELL, Marcelo da Silva; SOMA, Rodrigo Yuji Seto; TONDORF, Diego Fellipe; LEAL, André Bittencourt; ENGLEITNER, Matheus. **Uso da Inteligência Artificial em Jogos Digitais aplicados à Reabilitação Respiratória: um mapeamento sistemático da literatura**. SBGames, 2020.

- [5] NERY, Jhonatan Thallisson Cabral; HENRIQUE, Yuri Andreas May; HOUNSELL, Marcelo da Silva. **123-SGR: Uma Arquitetura para Jogos Sérios Multimodais para Reabilitação**. SBGames, 2020.

- [6] UDESC-LARVA. **iblueit-health-InfoCharts**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/iblueit-health-InfoCharts. Acesso em: 7 jun. 2026.

- [7] UDESC-LARVA. **iblueit-multimodal**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/iblueit-multimodal. Acesso em: 7 jun. 2026.

- [8] UDESC-LARVA. **iblueit-psychophysiological-flow**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/iblueit-psychophysiological-flow. Acesso em: 7 jun. 2026.

- [9] UDESC-LARVA. **BlueApiFunctions**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/BlueApiFunctions. Acesso em: 7 jun. 2026.

- [10] UDESC-LARVA. **BlueApiFront**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/BlueApiFront. Acesso em: 7 jun. 2026.

---

# 9. Apêndices

- [11] HCILAB. **BubbleBreather: breathing exercise games for pneumonia recovery**. GitHub.  
  Link: https://github.com/hcilab/BubbleBreather

- [12] CAMBRIDGE JUDGE BUSINESS SCHOOL. **PlayPhysio venture profile**.  
  Link: https://www.jbs.cam.ac.uk/ventures/playphysio/

- [13] PLAYPHYSIO. **PlayPhysio official website**.  
  Link: https://play.physio/

- [14] ACCELERATED CARE PLUS. **ACPlus Respiratory Assessment**.  
  Link: https://acplus.com/acplus-respiratory-assessment-lp/

- [15] ACCELERATED CARE PLUS. **OmniFlow: respiratory therapy technology**.  
  Link: https://acplus.com/technology/omniflow/

- [16] ACCELERATED CARE PLUS. **OmniFlow in action: restoring speech, confidence and connection**.  
  Link: https://acplus.com/blog/success-stories/omniflow-in-action-restoring-speech-confidence-and-connection/

- [17] O protótipo visual da melhoria pode ser consultado no Figma:
  Link: https://www.figma.com/design/38AvtwGYmDuDnZylhIduTf/Melhoria-Iblueit?m=auto&t=n2BUf4xlO5QlKDo9-1

---

# 10. Parecer do Comitê de Avaliação

(A ser preenchido pelos professores)

**Avaliador 1:** __________________________  
**Status:** [ ] Aprovado  [ ] Ajustar

Observações:

---

**Avaliador 2:** __________________________  
**Status:** [ ] Aprovado  [ ] Ajustar

Observações:

---
