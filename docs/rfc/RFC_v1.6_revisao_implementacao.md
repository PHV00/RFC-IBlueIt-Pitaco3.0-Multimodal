**Engenharia de Software – Católica SC**

---

# Identificação

- **Título do Projeto:**  
  Sistema de Monitoramento e Detecção de Anomalias da Oximetria durante a Fisioterapia Respiratória usando o Jogo Sério Ativo I Blue It.

- **Linha de Projeto (Direction):**  
  IoT — Internet das Coisas (linha adotada na documentação técnica). Áreas complementares: inteligência artificial, análise de dados e jogos sérios. A classificação administrativa registrada deve ser confirmada pelo responsável.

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

**Estado da revisão v1.6 (02/12/2026):** esta candidata preserva o título, a finalidade e a estrutura da [RFC v1.5 original](RFC_v1.5_original.md). Os capítulos 1 a 10 foram revisados documentalmente à luz dos Marcos 03 e 04 e do modelo do Playbook. O desenvolvimento da melhoria está encerrado, conforme informação do responsável. As 19 evidências visuais selecionadas e autorizadas foram incorporadas; a candidata aguarda conferência final de renderização e revisão humana; não há novo cronograma de implementação. A implementação atual contempla aquisição PPG no PITACO, Gate 01 do SQI, processamento na Unity, integração experimental ao Mixer/DeepDDA, API, persistência de séries e visualização web. A integração de gravação da Unity está na [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), aberta e em rascunho na data de corte. A SpO₂ é demonstrativa e não calibrada; os registros de engenharia não caracterizam validação clínica. Para o estado operacional e as evidências, consultar [Arquitetura](../ARQUITETURA.md) e [Evidências](../EVIDENCIAS.md).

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

As pesquisas citadas fundamentam a demanda e a relevância do sistema de origem. A comprovação formal do vínculo específico desta Iniciação Científica e o aceite da melhoria pelo parceiro, quando aplicáveis, devem ser documentados com os respectivos registros; os resultados históricos não os substituem. O Apêndice H reserva a referência para essa evidência, ainda não disponibilizada nesta revisão.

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
    P["Paciente"] --> UC13["UC13 Capturar fluxo e PPG"]
    UC13 --> UC14["UC14 Qualificar e processar"]
    UC14 --> UC08["UC08 Acompanhar no HUD"]
    UC14 --> UC15["UC15 Registrar séries por execução"]
    UC15 --> UC10["UC10 Histórico"]
    UC10 --> UC11["UC11 Consultar Resultados e Comparativos"]
    T["Profissional da saúde"] --> UC08
    T --> UC11
    T --> UC12["UC12 Interromper manualmente"]
    UC14 --> UC16["UC16 Sinalização técnica"]
    UC14 -.-> M["Bridge e Mixer experimental"]
    M -.-> UC09["UC09 Ajuste dinâmico legado"]
    UC16 -.-> UC17["UC17 Política clínica condicionada"]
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

- O sistema não alterará a lógica principal de jogabilidade e utilização já presentes no I Blue It.
- O sistema não realizará integração com eventuais prontuários eletrônicos externos.
- O sistema não realizará diagnóstico médico, prescrição terapêutica autônoma ou decisão clínica final. A IA poderá realizar decisões operacionais de ajuste dinâmico de dificuldade, alerta, recomendação de pausa e interrupção de segurança, sempre dentro de regras previamente definidas e com supervisão do profissional responsável.
- O sistema não adicionará sensores fisiológicos adicionais além do sensor de oximetria. A estimativa de BPM utiliza o mesmo sensor PPG e não representa inclusão de outro sensor.
- A melhoria não inclui refatoração global do I Blue It legado, de sua autenticação, cadastro, jogabilidade ou infraestrutura. Dependências que afetam diretamente a extensão são explicitadas nos capítulos 5 e 6, sem atribuir sua manutenção integral ao Portfólio.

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
        Note over U,A: Envio Unity na PR 14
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
    Note over U,R: Gravador das novas séries na PR 14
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
    Note over U,L: Gravação e envio Unity na PR 14
    opt Envio remoto habilitado e configurado
        U->>A: POST /api/plataforms via HTTPS
        A->>A: Validar token, contrato e identidade da execução
        A->>D: Persistir séries e overview vinculados
        D-->>A: Resultado da operação
        A-->>U: HTTP 201 ou 200 com sucesso
    end
    T->>W: Selecionar paciente, fase, nível e execução
    W->>A: GET /api/pacients/#123;pacientId#125;/plataforms
    A->>D: Consultar execuções no escopo da conta
    D-->>A: Overviews e identificadores
    A-->>W: Histórico de execuções
    alt Resultados
        W->>A: GET /api/flowdata/#123;flowDataDeviceId#125;
        A->>D: Consultar quatro séries
        D-->>A: Dados e metadados
        A-->>W: Séries da execução
        W-->>T: Apresentar gráficos selecionados
    else Comparativos
        W->>A: GET /api/pacients/#123;pacientId#125;/plataforms/physiology-summary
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

Este capítulo preserva a concepção visual da proposta original e identifica o atendimento dos mockups após a implementação da melhoria. Os fluxos de navegação foram atualizados conforme os Marcos 03 e 04; os mockups históricos permanecem como registro de planejamento, não como comprovação da entrega. As interfaces efetivamente desenvolvidas são descritas em 4.2.3 e 4.2.4. O HUD e as interfaces web são apresentados por capturas reais fornecidas e autorizadas pelo responsável. Os três wireframes conceituais permanecem como referência histórica no Apêndice A. Não se assume que o protótipo tenha eficácia clínica validada.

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
    A["Acessar Health InfoCharts"] --> B["Login"]
    B --> C["Selecionar paciente"]
    C --> D["Plataforma"]
    C --> L["Informações gerais e demais páginas legadas"]
    D --> R["Resultados"]
    D --> V["Comparativos"]
    R --> R1["Selecionar PITACO 3.0"]
    R1 --> R2["Filtrar período e selecionar execução"]
    R2 --> R3["Escolher sinais e qualidade das amostras"]
    R3 --> R4["Fluxo, BPM, SpO₂ DEMO e PPG RED/IR"]
    V --> V1["Selecionar PITACO 3.0"]
    V1 --> V2["Filtrar fase e nível"]
    V2 --> V3["Comparar"]
    V3 --> V4["Pico expiratório, BPM médio e SpO₂ média DEMO"]
```

Em Resultados, a execução contém identificação de fase/nível; os filtros de fase e nível propriamente ditos pertencem à tela Comparativos. As faixas educativas podem ser exibidas ou ocultadas em ambos os painéis. A análise de sinais não equivale a aprovação clínica do paciente.

### Navegação atualizada — I Blue It / Unity

O monitoramento óptico é uma extensão da interface de execução, não uma nova tela que substitui a jogabilidade. O estado do HUD varia com a disponibilidade das medidas. O fluxo de configuração, calibração respiratória e execução permanece preservado.

```mermaid
flowchart TD
    A["Selecionar jogo e paciente"] --> B["Configurar exercício"]
    B --> C["Preparação e calibração respiratória"]
    C --> D["Executar fase"]
    D --> E["HUD e feedback durante a fase"]
    E --> F{"Disponibilidade do monitoramento óptico"}
    F -->|"Estimativas disponíveis"| G["BPM atual e SpO₂ DEMO com médias visuais"]
    F -->|"Contato ou qualidade insuficientes"| H["Estado técnico e orientação de reposicionamento"]
    G --> D
    H --> D
    D --> I["Finalizar fase"]
    I --> J["Confirmar escala de Borg"]
    J --> K["Salvar resultado e séries na branch de gravação"]
```

**Tela inicial do I Blue It**

![Tela inicial do I Blue It versão 5.0 com indicador histórico Pitaco 2.4](capturas/unity/tela-inicial-dispositivo.webp)

*Figura — Tela inicial do jogo com o indicador do dispositivo identificado historicamente como Pitaco 2.4. O registro mostra a versão 5.0 na interface e não comprova um release 6.0.*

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

**Atendimento parcial:** HUD e sinalização técnica de contato/reposicionamento desenvolvidos, com aviso amarelo comprovado pela captura em 4.2.4; a suspensão de estimativas não é uma pausa terapêutica obrigatória. O modal originalmente proposto e a política integral de pausa não foram demonstrados.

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

As duas telas preservam o site React/MUI e o padrão de visualização Recharts. As capturas reais a seguir foram fornecidas e autorizadas pelo responsável para documentação. Os wireframes conceituais originais permanecem no Apêndice A como referência de planejamento. As capturas demonstram a interface e seus registros específicos, não validação clínica ou estabilidade contínua do serviço.

#### Resultados — sinais da execução

![Tela Resultados com seleção do PITACO 3.0, período, execução e sinais](capturas/web/resultados-controles.webp)

*Figura — Controles da tela Resultados: dispositivo, período, execução, sinais, qualidade e referências. O indicador de carregamento está visível nesse registro; as capturas seguintes mostram os gráficos carregados.*

![Gráfico de fluxo respiratório na tela Resultados](capturas/web/resultados-fluxo.webp)

*Figura — Série temporal de fluxo respiratório da execução selecionada. Os rótulos decimais extensos do eixo vertical são uma limitação visual preservada na captura.*

![Gráficos de frequência cardíaca e SpO₂ DEMO na tela Resultados](capturas/web/resultados-bpm-spo2.webp)

*Figura — Séries de BPM e SpO₂ DEMO, com faixas educativas e lacuna visível na série de BPM. A estimativa de SpO₂ não é calibrada.*

![Gráficos de SpO₂ DEMO e PPG RED e IR](capturas/web/resultados-ppg.webp)

*Figura — Sinais PPG RED/IR; o painel informa 4.374 pontos recebidos e 739 pontos na visualização reduzida. A redução de densidade gráfica não comprova por si só a quantidade persistida no banco.*

**Funcionalidade:** consultar o histórico de execuções do PITACO 3.0 para o paciente selecionado e visualizar as séries temporais de fluxo respiratório, frequência cardíaca, SpO₂ (DEMO) e PPG (RED/IR).

**Ações principais:** selecionar PITACO 3.0, definir período e aplicar o filtro, escolher execução identificada por data/fase/nível, marcar ou desmarcar sinais, usar Mostrar todos/Limpar, selecionar a qualidade das amostras e ativar/desativar faixas de referência. Resultado, pontuação, Borg e duração são apresentados quando disponíveis. Não existem filtros independentes de fase e nível nesse painel.

**Estados de interface:** carregamento de histórico/sinais, paciente não selecionado, execução indisponível, erro da API e ausência de execuções no período. Leituras nulas permanecem lacunas. O filtro de qualidade é técnico e não representa validade clínica. A redução visual do PPG é informada quando aplicável.

**Página publicada:** [Resultados](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/resultados). [Componente implementado](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/src/components/pitaco3/Pitaco3ResultsPanel.jsx).

#### Comparativos — evolução histórica por execução

![Tela Comparativos com filtros de fase e nível e gráfico de pico expiratório](capturas/web/comparativos-pico-expiratorio.webp)

*Figura — Comparação de duas execuções, uma medição resumida por execução, com controles de fase, nível e referências.*

![Gráficos comparativos de frequência cardíaca média e SpO₂ média DEMO](capturas/web/comparativos-bpm-spo2.webp)

*Figura — Comparativos de BPM médio e SpO₂ média DEMO para as duas execuções. As faixas são educativas e não constituem critérios clínicos individuais.*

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

As capturas a seguir documentam estados distintos do HUD durante a execução do jogo. Os valores exibidos pertencem aos registros específicos fornecidos, não constituem validação fisiológica.

**Monitoramento ativo**

![Jogo com HUD conectado, BPM e O2 DEMO atuais e médias de 60 segundos](capturas/unity/hud-conectado.webp)

*Figura — Estado conectado, com BPM e O2 DEMO atuais e médias visuais de 60 segundos.*

**G1 reprovado**

![Jogo com HUD indicando G1 reprovado e estimativas atuais indisponíveis](capturas/unity/hud-g1-reprovado.webp)

*Figura — G1 reprovado; as estimativas atuais ficam indisponíveis e as médias anteriores ainda aparecem.*

**Aguardando estimativas**

![Jogo com HUD aguardando BPM e O2](capturas/unity/hud-aguardando-estimativas.webp)

*Figura — Estado de espera por estimativas elegíveis, sem preencher a medida atual com a média.*

**Sem contato óptico**

![Jogo com HUD sem contato e valores indisponíveis](capturas/unity/hud-sem-contato.webp)

*Figura — Ausência de contato, com valores atuais e médias indisponíveis.*

**Funcionalidade:** apresentar a disponibilidade do monitoramento óptico, estimativas atuais de BPM e SpO₂ DEMO e médias móveis exclusivamente visuais de até 60 segundos, durante o exercício. O HUD não substitui a interface de controle respiratório do jogo.

**Ações principais:** acompanhar os estados do monitoramento; observar a orientação de reposicionamento quando indicada; aguardar recuperação do contato e da qualidade do sinal. O terapeuta mantém a autoridade sobre o exercício. Não se apresentam botões clínicos novos como se estivessem implementados.

O texto do HUD atual utiliza a identificação histórica `PITACO 2.4` para o protocolo moderno. A denominação da extensão é PITACO 3.0; a coexistência desses nomes permanece documentada em RNF19. As figuras acima são capturas reais do jogo. A identificação histórica e os valores foram preservados sem retoques; não se trata de um release 6.0 comprovado.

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

#### Avisos técnicos de contato

![Aviso amarelo Reposicione o dedo durante a execução](capturas/unity/aviso-reposicionamento.webp)

*Figura — Orientação técnica de reposicionamento: cobrir corretamente a área óptica do sensor.*

![Alerta vermelho Atenção verifique o sensor durante o jogo](capturas/unity/alerta-verificar-sensor.webp)

*Figura — Alerta técnico de ausência de contato óptico, orientando o ajuste do dedo e sua manutenção imóvel.*

<p align="center"><img src="capturas/unity/confirmacao-contato.webp" alt="Aviso de confirmação de contato, solicitando manter o dedo estável por dois segundos" width="355"></p>

*Figura — Recorte do aviso de confirmação do contato: manter o dedo estável por dois segundos. O recorte documenta um estado distinto, sem inferir que a estimativa fisiológica já esteja disponível.*

Os três avisos evidenciam feedback visual para ajuste físico e recuperação do contato do sensor, não diagnóstico de dessaturação nem confirmação de pausa terapêutica obrigatória.

#### Evidências visuais incorporadas

| Evidência visual | Quantidade | Localização |
|---|---:|---|
| Resultados — controles, fluxo, BPM, SpO₂ DEMO e RED/IR | 4 | 4.2.3 |
| Comparativos — pico expiratório, BPM e SpO₂ DEMO | 2 | 4.2.3 |
| Unity — HUD ativo, G1 reprovado, aguardando estimativas e sem contato | 4 | 4.2.4 |
| Unity — orientação, alerta técnico e confirmação de contato | 3 | 4.2.4 |
| Unity — tela inicial | 1 | 4.1 |

As 14 capturas de interface integram o conjunto de 19 evidências visuais autorizadas, incluindo hardware e diagnóstico (capítulo 5 e apêndices B e F). Os arquivos originais foram preservados sem retoques. As capturas não demonstram todos os estados de erro, resoluções, critérios de segurança ou eficácia clínica. Os três SVG conceituais continuam disponíveis no Apêndice A como registro histórico.

---

## 4.3 Fluxo de Interação do Usuário

O fluxo abaixo demonstra como o profissional consulta e analisa os dados obtidos. A versão revisada diferencia a consulta individual em Resultados da comparação histórica em Comparativos, preservando a sequência legada de acesso ao sistema. Alterar parâmetros terapêuticos e exportar CSV são operações distintas da consulta fisiológica, não etapas obrigatórias do fluxo. A exportação CSV legada é preservada como referência histórica; não foi demonstrada a inclusão integral das novas séries nessa exportação.

### Fluxo de acesso e análise no sistema

```mermaid
flowchart TD
    A["O usuário acessa o sistema"] --> B["Realiza login"]
    B --> C["Entra no Health InfoCharts"]
    C --> D["Seleciona o paciente"]
    D --> E["Consulta informações gerais legadas"]
    D --> F["Plataforma — Resultados"]
    D --> G["Plataforma — Comparativos"]
    F --> F1["Seleciona PITACO 3.0 e período"]
    F1 --> F2["Aplica filtro e escolhe execução"]
    F2 --> F3["Seleciona sinais, qualidade e referências"]
    F3 --> F4["Analisa séries temporais"]
    G --> G1["Seleciona PITACO 3.0"]
    G1 --> G2["Escolhe fase e nível e clica Comparar"]
    G2 --> G3["Analisa evolução histórica e referências"]
    F4 --> H["Consulta concluída"]
    G3 --> H
    E -.-> I["Operações legadas independentes"]
    I -.-> J["Configuração da sessão, quando aplicável"]
    I -.-> K["Exportação CSV legada"]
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

As oito imagens abaixo são mantidas como documentação da navegação original. As etapas de resumo geral, alteração de parâmetros e exportação não representam automaticamente funcionalidades novas do PITACO 3.0. Para as telas ampliadas, consultar as capturas reais de 4.2.3.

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

A arquitetura preserva a finalidade do sistema biomédico I Blue It e a fundamentação do Flow Psicofisiológico de Dias (2024).[2] A arquitetura multimodal 123-SGR é o contexto preexistente; a contribuição desta pesquisa permanece a integração da oximetria no PITACO e no ecossistema. A implementação evoluiu por extensão incremental, preservando o jogo, a inferência ONNX, os serviços e o modelo documental legado quando possível.

Esta revisão distingue **implementado em código**, **experimental**, **legado**, **integração em branch** e **planejado/pendente**, conforme capítulo 2. A API e o frontend encontram-se consolidados em main; a gravação das novas séries pela Unity está na [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), aberta em rascunho em 02/12/2026. A SpO₂ é DEMO não calibrada; a integridade do PPG não comprova segurança fisiológica.

Os diagramas originais, inclusive os modelos de dados planejados, permanecem na [RFC v1.5, capítulo 5](RFC_v1.5_original.md#5-arquitetura-do-sistema). Os diagramas Mermaid desta revisão são representações arquiteturais editáveis, não capturas ou provas de execução.

## 5.1 Diagrama C4

### 5.1.1 Nível 1 — Diagrama de Contexto

O sistema biomédico I Blue It com a melhoria proposta é representado como uma caixa preta. Os dispositivos, jogo, serviços e dashboard integram a mesma fronteira conceitual. Os atores permanecem os mesmos: paciente que realiza exercícios respiratórios e recebe feedback, e profissional da saúde que configura, supervisiona e consulta resultados. Serviços de hospedagem utilizados pelo sistema são detalhados no nível 2; não se presume nova integração externa com prontuário ou identidade.


```mermaid
flowchart LR
    P["Paciente — pessoa"]
    T["Profissional da saúde — pessoa"]
    S["I Blue It — sistema biomédico<br/>Exergame respiratório com extensão de oximetria PITACO 3.0"]
    P -->|"Realiza exercício e fornece sinais"| S
    S -->|"Feedback do jogo e estado técnico"| P
    T -->|"Configura, supervisiona e consulta"| S
    S -->|"Apresenta resultados e histórico"| T
```

O valor entregue é a disponibilização de dados respiratórios e ópticos para acompanhamento e pesquisa, não diagnóstico automatizado. A finalidade de apoio à segurança fisiológica permanece condicionada a validação.

### 5.1.2 Nível 2 — Diagrama de Containers

Neste nível decompõe-se o sistema em unidades de execução e armazenamento. As aplicações estão distribuídas em quatro repositórios de implementação; o repositório central reúne documentação e artefatos de pesquisa. A Unity executa localmente e atua como **gateway de aplicação IoT**, estabelecendo conexão direta com o dispositivo e comunicação pela internet com a API. Não há exigência de acesso direto do ESP32 à internet.


```mermaid
flowchart TB
    P["Paciente"]
    T["Profissional da saúde"]
    subgraph SYS["Sistema I Blue It"]
        F["PITACO 3.0 — firmware<br/>ESP32-C3 / Arduino C/C++<br/>Pressão, PPG, contato e G1"]
        U["I Blue It — aplicativo local / Unity C#<br/>Controle, estimadores, HUD, Mixer e DeepDDA"]
        L[("Registro local de execução<br/>JSON — PR 14")]
        A["API — Azure Functions / Node.js<br/>Endpoints HTTP, validação e acesso aos dados"]
        D[("MongoDB Atlas<br/>Documentos fisiológicos e legados")]
        W["Health InfoCharts — aplicação web<br/>React / MUI / Recharts"]
        F -->|"USB serial direto / JSONL"| U
        U -->|"JSON local — PR 14"| L
        U -->|"HTTPS / JSON POST — novas séries na PR 14"| A
        A -->|"Driver MongoDB via Mongoose"| D
        W -->|"HTTPS / JSON GET"| A
    end
    P -->|"Exercício e contato óptico"| F
    U -->|"Feedback"| P
    T -->|"Configuração e supervisão"| U
    T -->|"Consulta em navegador"| W
    F -.->|"USB ou BLE auxiliar"| X["Utilitário Python independente<br/>Bancada, monitoramento e diagnóstico"]
```

| Container | Responsabilidade | Tecnologia / limite |
|---|---|---|
| Dispositivo PITACO | Captura respiratória e óptica, contato, G1, BPM auxiliar e transmissão de telemetria. | ESP32-C3; MPX5010DP e MAX30105 no firmware canônico; MAX30102 em variantes de bancada. |
| Jogo I Blue It | Controle respiratório, processamento PPG, estimativas, HUD, adaptação e gateway IoT. | Unity/C#; ONNX legado; integração Mixer experimental. |
| Registro local | Armazenamento de resultado/séries e preparação de pendência de envio. | JSON local na PR #14, não serviço remoto independente. |
| Backend/API | Validação de contratos, escrita e leitura, idempotência, resumos técnicos. | Azure Functions/Node.js; Function-per-Endpoint, utilitários e modelos compartilhados. |
| Banco de dados | Documentos legados e séries por execução; associação por identificadores. | MongoDB Atlas/Mongoose; eventos clínicos e decisões completas não persistidos conforme proposta original. |
| Health InfoCharts | Consulta e visualização de resultados e comparativos. | Aplicação React/MUI/Recharts/Axios; não acessa diretamente o banco. |

O módulo de exportação do RFC original é uma funcionalidade do ecossistema, não uma unidade de execução independente comprovada; a exportação completa das novas séries ainda não foi demonstrada. MANO-BD/manovacuômetro e cinta pertencem ao ecossistema legado, preservado; o recorte detalhado é o PITACO. BLE/GATT e OTA existem no firmware como recursos auxiliares, mas não são o transporte principal da Unity. O bridge Python é independente, não intermediário obrigatório; evitar consumidores simultâneos da mesma porta serial.

### 5.1.3 Nível 3 — Diagrama de Componentes

O detalhamento original do sensor é preservado em finalidade e ampliado para representar cada container separadamente. As setas indicam dependências ou fluxo lógico, não necessariamente chamadas síncronas, classes isoladas ou processos independentes.

#### C4-C01 — Firmware PITACO


```mermaid
flowchart TB
    O["Sensor MAX3010x — I2C"]
    R["MPX5010DP — entrada analógica"]
    subgraph F["Container firmware ESP32-C3"]
        M["Orquestrador — frimeware2.4.ino"]
        D["Driver SparkFun local — FIFO64"]
        P["Aquisição PPG — pitaco_ppg_sensor.ino"]
        A["Aquisição respiratória — pitaco_respiration.ino"]
        C["Contato / SQI — pitaco_ppg_contact_sqi.ino"]
        B["BPM auxiliar — pitaco_ppg_bpm.ino"]
        G["Gate 01 — gate_01_integrity.ino"]
        J["Serialização — pitaco_ppg_json.ino"]
        K["Comandos — pitaco_commands.ino"]
        T["Transporte USB / BLE / OTA — pitaco_ble_ota.ino"]
        M --> P
        M --> A
        M --> K
        D --> P
        P --> C
        P --> B
        P --> G
        C --> J
        B --> J
        G --> J
        P --> J
        A --> J
        J --> T
        K --> T
    end
    O --> D
    R --> A
    T -->|"USB JSONL"| U["Unity"]
    T -.->|"USB ou BLE"| X["Diagnóstico auxiliar"]
```

| Componente | Responsabilidade / localização |
|---|---|
| Orquestrador | `frimeware2.4/frimeware2.4.ino`: setup, loop, estado compartilhado e inclusão explícita dos módulos. |
| Aquisição respiratória | `sensors/pitaco_respiration.ino`: leitura e processamento de pressão, mantendo o fluxo legado. |
| Aquisição PPG | `sensors/pitaco_ppg_sensor.ino`: inicialização, polling, FIFO, pares RED/IR, timestamps, diagnóstico de falhas. |
| Driver | `src/vendor_sparkfun_max3010x/`: biblioteca SparkFun local, com proteção FIFO64 e licença preservada. |
| Contato | `processing/pitaco_ppg_contact_sqi.ino`: presença óptica e qualificação por janela. |
| BPM auxiliar | `processing/pitaco_ppg_bpm.ino`: detecção de batimentos e indicação de validade; não é o estimador principal da Unity. |
| SQI | `sqi/gate_01_integrity.ino`: avaliação inicial de integridade RED/IR, sem reconstrução da forma de onda. |
| Serialização | `communication/pitaco_ppg_json.ino`: mensagens sample e g1 com valores e estados. |
| Comunicação | `communication/pitaco_commands.ino` e `pitaco_ble_ota.ino`: comandos legados, USB serial, BLE e OTA. |

O sketch mantém módulos .ino incluídos textualmente e estado global compartilhado. Isso separa responsabilidades no código, mas não equivale a módulos C++ independentes encapsulados. O firmware canônico usa MAX30105; estudos MAX30102/Uno e o ensaio registrado no Marco 04 representam variantes, cuja associação ao binário físico precisa ser rastreada. A nomenclatura histórica 2.4 em diretórios, handshake e classes não redefine o produto PITACO 3.0.

Fonte: [arquitetura do firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/ARCHITECTURE.md) e [sketch](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/tree/main/frimeware2.4).

#### C4-C02 — Aplicação Unity


```mermaid
flowchart TD
    F["PITACO — telemetria USB"]
    subgraph U["Container I Blue It / Unity"]
        M["PitacoConnectionManager"]
        S["SerialControllerPitaco24 — parser e filas"]
        C["PpgProcessingCoordinator — contato, G1, tempo e janela"]
        E["Estimadores BPM IR e SpO₂ DEMO RED/IR"]
        H["OximetryHudPresenter — apresentação"]
        B["OximetryDataBridge — origem e elegibilidade"]
        X["MixerManager / regras e recompensas experimentais"]
        I["DeepDDAAgent — inferência ONNX legada"]
        G["Controle respiratório / jogo e desempenho"]
        R["Gravação de execução e quatro séries — PR 14"]
        D["DataManager / integração HTTP — PR 14"]
        M --> S
        S --> C
        S --> G
        C --> E
        E --> C
        C --> H
        C --> B
        B --> X
        G --> I
        X -.->|"Integração indireta"| I
        I -->|"Ações legadas"| G
        X -.->|"Regras experimentais"| G
        S --> R
        C --> R
        G --> R
        R --> D
    end
    F --> S
    D -->|"HTTPS / JSON"| A["API Azure"]
    R --> L[("JSON local")]
```

| Componente | Responsabilidade |
|---|---|
| PitacoConnectionManager / SerialControllerPitaco24 | Identificar protocolo, receber e interpretar JSONL, distribuir amostras e estados, acompanhar fila e tempos. |
| PpgProcessingCoordinator | Orquestrar elegibilidade técnica, contato, G1, continuidade, reset/recuperação e publicação. |
| Estimadores | BPM por autocorrelação do IR; SpO₂ demonstrativa por relação RED/IR; valores indisponíveis permanecem nulos. |
| OximetryHudPresenter | Estado técnico, estimativas atuais e médias móveis de até 60 s; retenções visuais delimitadas. |
| OximetryDataBridge | Snapshot de origem, frescor, validade e elegibilidade; não consome HOLD visual como medida nova. |
| Mixer e DeepDDAAgent | Regras/recompensas experimentais e adaptação legada; ONNX de 16 observações preservado. |
| Captura / DataManager | Gravação por execução, JSON local e envio remoto na branch PR #14; não comprova persistência integral de decisões. |

O jogo não depende de um serviço Python para interpretar os sinais. O coordenador respeita o G1 decidido no firmware; diagnósticos shadow não o substituem. Ver [consolidação Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md) e [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14).

#### C4-C03 — Backend


```mermaid
flowchart TD
    U["Unity — POST"]
    W["Health InfoCharts — GET"]
    subgraph A["Container Azure Functions"]
        S["SendPlataformOverview — escrita"]
        Q["GetPacientPlataformOverview / GetFlowDataDevice<br/>GetPacientPlataformPhysiologySummary — leitura"]
        V["Utilitários de autenticação / GameToken e validações"]
        C["Pitaco3Contract — contrato e identidade"]
        R["Pitaco3Read — filtros e resumos"]
        P["PlataformOverview — schema Mongoose"]
        F["FlowDataDevice — schema Mongoose"]
        S --> V
        Q --> V
        S --> C
        Q --> R
        S --> P
        S --> F
        Q --> P
        Q --> F
    end
    U --> S
    W --> Q
    P --> D[("MongoDB Atlas")]
    F --> D
```

O padrão preservado é Function-per-Endpoint, com funções HTTP e módulos compartilhados. Não implica microsserviços independentes. O contrato puro valida séries sem depender de MongoDB; a função de escrita calcula resumo respiratório, verifica identidade, grava documentos e tenta limpeza compensatória em falha. Não se afirma transação multi-documento. Os endpoints de leitura aplicam escopo por token e produzem resumos técnicos. O índice parcial único por token/run está declarado no schema; sua existência no Atlas precisa de verificação.

Fonte: [Marco 04 backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md), [SendPlataformOverview](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/SendPlataformOverview/index.js), [Pitaco3Contract](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/Pitaco3Contract.js) e [Pitaco3Read](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/Pitaco3Read.js).

#### C4-C04 — Frontend


```mermaid
flowchart TD
    T["Profissional da saúde"]
    subgraph W["Container Health InfoCharts"]
        R["Página Resultados"]
        C["Página Comparativos"]
        P["Pitaco3ResultsPanel"]
        Q["Pitaco3ComparativePanel"]
        A["services/api/pitaco3.js — Axios"]
        D["services/pitaco3Data.js — adaptadores"]
        F["services/pitaco3References.js"]
        S["SignalChart"]
        L["SharedLineChart — Recharts"]
        R --> P
        C --> Q
        P --> A
        Q --> A
        P --> D
        Q --> D
        P --> S
        Q --> L
        S --> L
        F --> S
        F --> L
    end
    T --> R
    T --> C
    A -->|"HTTPS / JSON"| API["Azure Functions"]
```

Os painéis PITACO 3.0 reutilizam os seletores existentes e as rotas de Plataforma. Os adaptadores constroem séries e comparativos a partir de dados reais, preservando nulos, filtros e metadados; a camada gráfica compartilhada trata responsividade, referências educativas e redução da densidade visual. Resultados e Comparativos são as telas afetadas; Informações gerais permanece legada. A figura não representa cada componente visual do site.

Fonte: [Marco 04 frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md) e [referências e UX](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/PITACO3_FRONTEND_REFERENCES.md).

### Contratos e integração entre containers

| Caminho | Contrato e protocolo |
|---|---|
| Sensor óptico → firmware | I²C, driver SparkFun, FIFO de amostras RED/IR. |
| Sensor respiratório → firmware | Leitura analógica e processamento de pressão MPX5010DP. |
| Firmware → Unity | USB/serial 115200, identificação histórica `i` → `echo2.4p`, mensagens JSONL e comandos legados. |
| Firmware → utilitário auxiliar | USB ou BLE/GATT, notificações JSONL fragmentadas em 20 bytes; OTA é auxiliar. |
| Unity → API | HTTPS / JSON POST, GameToken, identidade de execução e quatro séries na PR #14. |
| API → MongoDB | Modelos Mongoose e driver MongoDB, persistência e consultas documentais. |
| Web → API | HTTPS / JSON GET, escopo GameToken e filtros de consulta. |

Exemplos **ilustrativos**, não logs capturados, do protocolo firmware (cada objeto é uma linha; abaixo formatado para leitura):


```json
{
  "type": "sample",
  "seq": 120,
  "t_ms": 6000,
  "ppg": {
    "red": 54000,
    "ir": 68000,
    "bpm": null,
    "bpm_valid": false
  },
  "mpx5010dp": {
    "pressure_pa": 125,
    "valid": true
  },
  "sqi": {
    "g1": true,
    "reason": 0,
    "contact": true
  }
}
```

```json
{
  "type": "g1",
  "t_ms": 5000,
  "window": 1,
  "sqi": {
    "g1": true,
    "reason": 0,
    "samples": 125
  }
}
```

Os tempos do dispositivo são relativos em milissegundos; `seq` é sequência do firmware, não identificador global. O BPM auxiliar pode ser nulo mesmo com G1 aprovado. O código diferencia ausência de contato por reason 10 no sample. A Unity mantém controle temporal próprio; não confundir timestamp de recepção, deviceTimeMs e horário persistido.

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | `/api/plataforms` | Gravar resultado e séries por execução; 201 novo, 200 reenvio idempotente, 409 conflito. |
| GET | `/api/pacients/{pacientId}/plataforms` | Histórico com filtros e paginação conforme contrato. |
| GET | `/api/flowdata/{flowDataDeviceId}` | Documento de sinais. |
| GET | `/api/pacients/{pacientId}/plataforms/physiology-summary` | Resumos técnicos por execução. |

A API rejeita contrato inválido (400), token inválido (403), payload acima do limite (413) e falha interna (500). O detalhe dos fluxos de erro está em D09; não se pressupõe reenvio automático universal. As rotas legadas permanecem. A descrição dos formatos não substitui a documentação de observabilidade com exemplos reais de logs.

---

## 5.2 Modelo de Dados

O banco é NoSQL MongoDB. A proposta original contemplava reorganização genérica de sinais, rastreabilidade completa das decisões DeepDDA e estados clínicos da sessão. A implementação preservou as coleções e referências existentes, acrescentando campos e séries específicos para compatibilidade com o legado. A justificativa científica permanece: como o DeepDDA opera por ciclos de observação, decisão, ação e recompensa, o registro desses elementos é necessário para avaliar a reprodução do Flow Psicofisiológico de Dias (2024).[2] A persistência integral desse ciclo não foi concluída.

### 5.2.1 Modelo lógico e legado preservado


```mermaid
erDiagram
    PACIENT ||--o{ PLAY_SESSION : "pacientId lógico"
    PACIENT ||--o{ CALIBRATION_OVERVIEW : "pacientId lógico"
    PACIENT ||--o{ GAME_PARAMETER : "pacientId lógico"
    PACIENT ||--o{ PLATAFORM_OVERVIEW : "pacientId lógico"
    PACIENT ||--o{ MINIGAME_OVERVIEW : "pacientId lógico"
    PACIENT o|--o{ USER_ACCOUNT : "pacientId opcional"
    PLATAFORM_OVERVIEW }o--o| FLOW_DATA_DEVICE : "flowDataDevicesId"
    MINIGAME_OVERVIEW ||--o{ ROUND_EMBEDDED : "incorpora rodadas"
    ROUND_EMBEDDED }o--o| FLOW_DATA_DEVICE : "flowDataDevicesId"
    FLOW_DATA_DEVICE ||--o{ DEVICE_EMBEDDED : "incorpora dispositivos"
    DEVICE_EMBEDDED ||--o{ FLOW_SAMPLE : "incorpora"
    DEVICE_EMBEDDED ||--o{ BPM_SAMPLE : "incorpora"
    DEVICE_EMBEDDED ||--o{ SPO2_SAMPLE : "incorpora"
    DEVICE_EMBEDDED ||--o{ PPG_SAMPLE : "incorpora"
    PACIENT {
        ObjectId id PK "campo _id no MongoDB"
        string gameToken "campo _gameToken no MongoDB"
    }
    PLAY_SESSION {
        string pacientId
        number sessionNumber
    }
    PLATAFORM_OVERVIEW {
        ObjectId id PK "campo _id no MongoDB"
        string pacientId
        string gameToken "campo _gameToken no MongoDB"
        string clientRunId
        ObjectId flowDataDevicesId
    }
    FLOW_DATA_DEVICE {
        ObjectId id PK "campo _id no MongoDB"
        string gameToken "campo _gameToken no MongoDB"
    }
    DEVICE_EMBEDDED {
        string deviceName
        number schemaVersion
        number rawSamplesOmitted
    }
```

O DER é uma abstração lógica, não um schema relacional executado: as associações por `pacientId` usam string e as referências a FlowDataDevice usam ObjectId; MongoDB não impõe chaves estrangeiras como em banco relacional. As cardinalidades expressam estrutura pretendida/possível conforme campos do schema, não restrições de integridade referencial garantidas. Não há associação direta por `playSessionId` nos resultados observados. Os documentos incorporados não são coleções independentes.

### 5.2.2 Alterações previstas na v1.5 e decisão atual

| Alteração originalmente prevista | Revisão de arquitetura e estado |
|---|---|
| Renomear FLOW_DATA_DEVICE para SESSION_DEVICE_DATA | **Alterada:** manter FlowDataDevice; extensão aditiva sem migração de nome. |
| Renomear DEVICE_FLOW para DEVICE_SIGNAL | **Alterada:** manter flowDataDevices[] e usar arrays específicos de sinais. |
| Renomear FLOW_SAMPLE para DEVICE_SAMPLE | **Alterada:** manter amostra respiratória legada e definir campos próprios para BPM, SpO₂ e RAW. |
| Adicionar oxímetro como dispositivo da sessão | **Alterada:** sensor incorporado ao PITACO 3.0, não um documento separado obrigatório. |
| Adicionar status em PLAY_SESSION | **Pendente:** schema permanece pacientId/sessionNumber, sem estados clínicos ampliados. |
| Adicionar dados de pausa e interrupção em PLAY_SESSION | **Pendente:** preservação local por execução não demonstra registro completo de pausa e retomada. |
| Adicionar limites fisiológicos da sessão | **Pendente:** limites individuais do terapeuta não implementados no schema; referências educativas não equivalem a limites. |
| Adicionar eventos da sessão em PLAY_SESSION | **Pendente:** logs técnicos e metadados não equivalem a eventos clínicos persistidos. |
| Adicionar playSessionId em PLATAFORM_OVERVIEW e MINIGAME_OVERVIEW | **Alterada/parcial:** vínculo por pacientId e flowDataDevicesId; clientRunId na plataforma. Associação clínica integral pendente. |
| Adicionar suporte ao Flow Psicofisiológico com DeepDDA | **Parcial:** integração experimental do Mixer, modelo ONNX legado; modelo documental ampliado não demonstrado. |
| Adicionar registro de decisões do DeepDDA | **Parcial:** instrumentação, sem coleção de decisões e persistência integral por decisão. |
| Adicionar snapshots dos parâmetros do jogo | **Pendente:** parâmetros existentes não equivalem a snapshots antes/depois vinculados à decisão. |
| Adicionar elementos de ajuste dinâmico de dificuldade | **Parcial:** ações/recompensas legadas e regras experimentais; trilha persistente completa não concluída. |

As alterações não eliminam os requisitos pendentes. Os objetivos e os esquemas propostos de sessão, limites, decisões e snapshots continuam rastreáveis na v1.5 e no capítulo 2. A estrutura genérica de documentos foi substituída na entrega atual por um contrato versionado e compatível com os consumidores existentes.

### 5.2.3 Modelo documental implementado


```mermaid
flowchart TD
    P["pacients — perfil e capacidades"]
    U["useraccounts — conta e gameToken"]
    C["calibrationoverviews — calibração"]
    G["gameparameters — parâmetros"]
    S["playsessions — contador de sessões"]
    O["plataformoverviews — execução, clientRunId, pacientId, flowDataDevicesId"]
    M["minigameoverviews — flowDataRounds"]
    F["flowdatadevices — documento com _gameToken"]
    D["flowDataDevices[] — Pitaco 3.0 / schemaVersion 1"]
    P -->|"pacientId lógico"| C
    P -->|"pacientId lógico"| G
    P -->|"pacientId lógico"| S
    P -->|"pacientId lógico"| O
    P -->|"pacientId lógico"| M
    U -.->|"Escopo de conta / paciente opcional"| P
    O -->|"ObjectId flowDataDevicesId"| F
    M -->|"ObjectId por rodada"| F
    F --> D
    D --> A["flowData[] — fluxo e timestamp"]
    D --> B["bpmData[] — estimativas e qualidade"]
    D --> E["spo2Data[] — DEMO e qualidade"]
    D --> R["ppgRawData[] — RED / IR e metadados"]
```

O recorte relevante contém oito modelos/coleções correspondentes aos schemas consultados, não um inventário exaustivo de toda a base Atlas. As denominações camelCase usadas neste RFC são nomes lógicos históricos; Mongoose utiliza nomes de coleção pluralizados em minúsculas por padrão, como `plataformoverviews` e `flowdatadevices`.

A execução possui `clientRunId` (GUID de 32 caracteres hexadecimais, obrigatório para Pitaco 3.0), escopo `_gameToken` e referência `flowDataDevicesId`. O backend valida identidade por paciente, stageId, fase, nível, início e fim; reenvio idêntico retorna o registro existente, conflito retorna 409. O índice parcial único `unique_plataform_stage_run_by_token` é declarado em Mongoose, sem confirmação de aplicação no Atlas. O índice ignora históricos sem clientRunId. Não se afirma que reenvio com mesma identidade compara byte a byte todas as séries.

| Limite contratual | Valor |
|---|---:|
| Dispositivos por payload | 1 a 4 |
| Amostras de fluxo por dispositivo | até 100.000 |
| Estimativas BPM por dispositivo | até 30.000 |
| Estimativas SpO₂ por dispositivo | até 30.000 |
| Pares RAW RED/IR por dispositivo | até 12.000 |
| Payload JSON | até 9 MiB |

As séries ópticas opcionais são compatíveis com registros antigos; `rawSamplesOmitted` explicita omissões quando informado. O contrato valida tipos, timestamps e intervalos numéricos, não a precisão fisiológica. A SpO₂ da entrega é DEMO; `isDemonstration` é booleano no contrato, não certificado de calibração para valores futuros. Os limites são regras de validação, não capacidade de produção comprovada.

### 5.2.4 Estrutura dos dados em JSON — schemas atuais

Os exemplos seguintes são **mapas de campos/tipos** do schema Mongoose, não payloads de produção, registros reais ou indicação de obrigatoriedade de todos os campos. Date é BSON Date na persistência e normalmente ISO 8601 na comunicação JSON; ObjectId é identificador BSON, distinto dos campos string. Subdocumentos podem conter _id gerado pelo Mongoose e documentos podem conter metadados automáticos como __v, omitidos nos mapas por clareza. Os campos de timestamps seguem a configuração observada: created_at, updated_at, updated_At ou updatedAt conforme o modelo.

<details>
<summary><strong>pacients — schema atual</strong></summary>

#### pacients

Perfil e capacidades respiratórias existentes. Não contém defaultMinSpo2 ou defaultSpo2Action no schema observado.

Fonte: [Pacient.js](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/Pacient.js).

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",
  "name": "string",
  "sex": "string",
  "observations": "string",
  "condition": "string",
  "ethnicity": "string",
  "birthday": "Date",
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
  "currentPerformance": "number",
  "currentBorgScale": "number",
  "weight": "number",
  "height": "number",
  "pitacoThreshold": "number",
  "manoThreshold": "number",
  "cintaThreshold": "number",
  "calibrationPitacoDone": "boolean",
  "calibrationManoDone": "boolean",
  "calibrationCintaDone": "boolean",
  "howToPlayDone": "boolean",
  "created_at": "Date",
  "updated_at": "Date"
}
```

</details>

<details>
<summary><strong>userAccounts — schema atual</strong></summary>

#### userAccounts

Conta e escopo de acesso. password identifica o campo do schema, não um valor real ou afirmação sobre proteção criptográfica; política de autorização e armazenamento de credenciais serão examinadas no capítulo 6.

Fonte: [UserAccount.js](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/UserAccount.js).

```json
{
  "_id": "ObjectId",
  "fullname": "string",
  "username": "string",
  "password": "string",
  "email": "string",
  "role": "string",
  "pacientId": "string",
  "gameToken": {
    "token": "string",
    "description": "string",
    "createdAt": "Date"
  },
  "created_at": "Date",
  "updated_At": "Date"
}
```

</details>

<details>
<summary><strong>calibrationOverviews — schema atual</strong></summary>

#### calibrationOverviews

Registros legados de calibração respiratória, sem calibração fisiológica de SpO₂ demonstrada.

Fonte: [CalibrationOverview.js](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/CalibrationOverview.js).

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",
  "pacientId": "string",
  "gameDevice": "string",
  "calibrationExercise": "string",
  "calibrationValue": "number",
  "created_at": "Date",
  "updatedAt": "Date"
}
```

</details>

<details>
<summary><strong>gameParameters — schema atual</strong></summary>

#### gameParameters

Parâmetros existentes. gameScript, source, basedOnParameterId, appliedDuringSessionId e changeReason não fazem parte deste schema; não confundir a configuração em memória na Unity com a persistência.

Fonte: [GameParameter.js](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/GameParameter.js).

```json
{
  "_id": "ObjectId",
  "pacientId": "string",
  "stageId": "number",
  "phase": "number",
  "level": "number",
  "ObjectSpeedFactor": "number",
  "Loops": "number",
  "HeightIncrement": "number",
  "HeightUpThreshold": "number",
  "HeightDownThreshold": "number",
  "SizeIncrement": "number",
  "SizeUpThreshold": "number",
  "SizeDownThreshold": "number",
  "created_at": "Date",
  "updated_at": "Date"
}
```

</details>

<details>
<summary><strong>playSessions — schema atual</strong></summary>

#### playSessions

Associação e contagem legadas de sessões. Estados clínicos, eventos, limites e snapshots previstos não estão neste schema.

Fonte: [PlaySession.js](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/PlaySession.js).

```json
{
  "_id": "ObjectId",
  "pacientId": "string",
  "sessionNumber": "number",
  "created_at": "Date",
  "updatedAt": "Date"
}
```

</details>

<details>
<summary><strong>plataformOverviews — schema atual</strong></summary>

#### plataformOverviews

Resultado por execução da fase. O clientRunId identifica o envio moderno; flowDataDevicesId referencia o documento de séries. Não contém playSessionId, sessionDeviceDataId ou os campos de decisões planejados.

Fonte: [PlataformOverview.js](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/PlataformOverview.js).

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",
  "clientRunId": "string",
  "pacientId": "string",
  "gameDevice": "string",
  "devices": [
    "string"
  ],
  "flowDataDevicesId": "ObjectId",
  "flowDataDevicesValues": [
    {
      "deviceName": "string",
      "maxFlowValue": "number | null",
      "minFlowValue": "number | null",
      "meanFlowValue": "number | null"
    }
  ],
  "playStart": "Date",
  "playFinish": "Date",
  "duration": "number",
  "result": "string",
  "stageId": "number",
  "phase": "number",
  "level": "number",
  "relaxTimeSpawned": "boolean",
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
  "created_at": "Date",
  "updatedAt": "Date"
}
```

</details>

<details>
<summary><strong>minigameOverviews — schema atual</strong></summary>

#### minigameOverviews

Modelo legado por rodada. A existência da referência a FlowDataDevice não comprova a captura/envio moderno em todos os minigames.

Fonte: [MinigameOverview.js](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/MinigameOverview.js).

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",
  "pacientId": "string",
  "gameDevice": "string",
  "respiratoryExercise": "string",
  "minigameName": "string",
  "devices": [
    "string"
  ],
  "flowDataRounds": [
    {
      "minigameRound": "number",
      "roundScore": "number",
      "roundFlowScore": "number",
      "flowDataDevicesId": "ObjectId"
    }
  ],
  "created_at": "Date",
  "updatedAt": "Date"
}
```

</details>

<details>
<summary><strong>flowDataDevices — schema atual</strong></summary>

#### flowDataDevices

Documento de séries por execução, contendo dispositivos incorporados. Os arrays novos são opcionais no schema para compatibilidade; o contrato moderno exige schemaVersion 1 e clientRunId no payload da execução, não neste documento.

Fonte: [FlowDataDevice.js](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/FlowDataDevice.js).

```json
{
  "_id": "ObjectId",
  "_gameToken": "string",
  "flowDataDevices": [
    {
      "deviceName": "Pitaco 3.0",
      "schemaVersion": 1,
      "rawSamplesOmitted": "number (opcional)",
      "flowData": [
        {
          "flowValue": "number",
          "timestamp": "Date"
        }
      ],
      "bpmData": [
        {
          "timestamp": "Date",
          "deviceTimeMs": "number",
          "bpm": "number | null",
          "autocorrelation": "number | null (opcional)",
          "status": "string",
          "contactConfirmed": "boolean",
          "g1Approved": "boolean",
          "queueLagMs": "number"
        }
      ],
      "spo2Data": [
        {
          "timestamp": "Date",
          "deviceTimeMs": "number",
          "spo2Percent": "number | null",
          "ratioOfRatios": "number | null (opcional)",
          "isDemonstration": "boolean",
          "status": "string",
          "contactConfirmed": "boolean",
          "g1Approved": "boolean",
          "queueLagMs": "number"
        }
      ],
      "ppgRawData": [
        {
          "timestamp": "Date",
          "deviceTimeMs": "number",
          "seq": "number",
          "red": "number",
          "ir": "number",
          "contact": "boolean | null",
          "sqiReason": "number | null (opcional)",
          "queueLagMs": "number"
        }
      ]
    }
  ],
  "created_at": "Date",
  "updatedAt": "Date"
}
```

</details>

### 5.2.5 Exemplo de envio moderno e vínculo persistido

Exemplo sintético mínimo do corpo POST, recortado para explicar o contrato, não um payload completo para execução de teste. No envio real são incluídos os campos legados exigidos pelo validador do resultado.


```json
{
  "clientRunId": "0123456789abcdef0123456789abcdef",
  "pacientId": "000000000000000000000001",
  "gameDevice": "Pitaco 3.0",
  "stageId": 1,
  "phase": 1,
  "level": 1,
  "playStart": "2026-11-23T13:00:00.000Z",
  "playFinish": "2026-11-23T13:01:00.000Z",
  "flowDataDevices": [
    {
      "deviceName": "Pitaco 3.0",
      "schemaVersion": 1,
      "rawSamplesOmitted": 0,
      "flowData": [
        {
          "timestamp": "2026-11-23T13:00:05.000Z",
          "flowValue": 12.3
        }
      ],
      "bpmData": [
        {
          "timestamp": "2026-11-23T13:00:09.000Z",
          "deviceTimeMs": 9000,
          "bpm": null,
          "autocorrelation": null,
          "status": "EXEMPLO_ILUSTRATIVO",
          "contactConfirmed": true,
          "g1Approved": true,
          "queueLagMs": 15
        }
      ],
      "spo2Data": [
        {
          "timestamp": "2026-11-23T13:00:09.000Z",
          "deviceTimeMs": 9000,
          "spo2Percent": null,
          "ratioOfRatios": null,
          "isDemonstration": true,
          "status": "EXEMPLO_ILUSTRATIVO",
          "contactConfirmed": true,
          "g1Approved": true,
          "queueLagMs": 15
        }
      ],
      "ppgRawData": [
        {
          "timestamp": "2026-11-23T13:00:09.000Z",
          "deviceTimeMs": 9000,
          "seq": 225,
          "red": 54000,
          "ir": 68000,
          "contact": true,
          "sqiReason": 0,
          "queueLagMs": 15
        }
      ]
    }
  ]
}
```

O token é transmitido no cabeçalho gametoken; o backend define `_gameToken` e deriva `devices` e `flowDataDevicesValues` do payload, separa `flowDataDevices` do overview, grava o documento de séries e associa seu _id a `flowDataDevicesId`. Os resumos de BPM/SpO₂ são calculados nas consultas de fisiologia; não se presume persistência de campos de resumo clínico no PlaySession. O exemplo contém valores e status sintéticos para ilustrar a nulabilidade, não enumeração oficial de status.

### 5.2.6 Estruturas originalmente planejadas — não implementadas

A seguir preservam-se os exemplos de estrutura propostos para o modelo genérico de sinais e para a rastreabilidade de IA, como referência de planejamento, não coleção existente. Os demais campos propostos de perfil, sessões, resultados e parâmetros (incluindo limites, eventos e ligação por playSessionId) permanecem integralmente na [v1.5, seção 5.2](RFC_v1.5_original.md#52-modelo-de-dados).

<details>
<summary><strong>sessionDeviceData — proposta histórica, não implementada</strong></summary>

#### sessionDeviceData

**Planejado na v1.5.** Não corresponde ao schema operacional atual. Mantido para rastrear a decisão de arquitetura e os requisitos ainda não concluídos.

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
<summary><strong>deepDdaModels — proposta histórica, não implementada</strong></summary>

#### deepDdaModels

**Planejado na v1.5.** Não corresponde ao schema operacional atual. Mantido para rastrear a decisão de arquitetura e os requisitos ainda não concluídos.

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
<summary><strong>deepDdaDecisions — proposta histórica, não implementada</strong></summary>

#### deepDdaDecisions

**Planejado na v1.5.** Não corresponde ao schema operacional atual. Mantido para rastrear a decisão de arquitetura e os requisitos ainda não concluídos.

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
<summary><strong>gameParameterSnapshots — proposta histórica, não implementada</strong></summary>

#### gameParameterSnapshots

**Planejado na v1.5.** Não corresponde ao schema operacional atual. Mantido para rastrear a decisão de arquitetura e os requisitos ainda não concluídos.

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
As observações e ações desses exemplos não correspondem ao contrato de 16 entradas ONNX atual. Valores exemplificativos de SpO₂ e ações clínicas representam hipóteses de pesquisa, não prescrições, validação fisiológica ou política operacional.

---

## 5.3 Principais Componentes

A melhoria mantém a estrutura principal do sistema biomédico atual e desenvolve a integração prática da oximetria ao Flow Psicofisiológico, dando continuidade à tese de Dias (2024).[2] O objetivo é ampliar a disponibilidade de sinais físicos no lugar de depender apenas de dados emulados. O uso de PPG físico não comprova SpO₂ fisiologicamente calibrada nem a reprodução integral da prova de conceito. Os componentes abaixo distinguem responsabilidade, entradas, saídas e atendimento, preservando a divisão original.

### 5.3.1 Componentes já presentes no ecossistema atual

#### Jogo / Plataforma I Blue It

O paciente controla o personagem Blue por meio da respiração, alcançando alvos e desviando de obstáculos. A mecânica e o ajuste dinâmico existentes são preservados. Entradas: sinais respiratórios, parâmetros da fase/nível e desempenho. Saídas: feedback visual/sonoro, resultados, estado utilizado pela IA legada. A extensão acrescenta monitoramento óptico e integração experimental indireta. Pausa/interrupção por risco com o novo sensor permanece condicionada à validação (D03, D06 e D07).

#### Cadastro e Perfil do Jogador

Identifica o paciente e associa seu histórico ao cadastro. Entradas: perfil, capacidades respiratórias e seleção pelo usuário. Saídas: identificação para consulta, configuração e registros. O vínculo das novas séries ocorre por execução/pacientId e referência ao resultado. Não foi implementado um perfil clínico ampliado de SpO₂ ou associação persistida de todas as decisões da IA. A autorização por conta não comprova isolamento individual.

#### Calibração Respiratória

Procedimento legado anterior à plataforma e minigames, usado para adequar parâmetros respiratórios à capacidade do paciente. Entradas: manobras e medidas respiratórias. Saídas: picos, durações e capacidades utilizados pelo setup e lógica existente. A extensão preserva esse procedimento. Contato, G1 e estimadores ópticos não constituem calibração fisiológica da SpO₂.

#### Histórico e Persistência de Dados

Mantém registros de calibração, plataforma, minigames e sessões legadas. A extensão adiciona quatro séries por execução, vínculo ao overview e identificação idempotente. O backend está consolidado; captura e envio Unity na PR #14.

| Informação prevista no RFC original | Atendimento atual |
|---|---|
| Status da sessão | Modelo clínico ampliado pendente; resultado por execução existente. |
| Biossinais | Fluxo, BPM, SpO₂ DEMO e PPG RAW; integração de envio Unity em branch. |
| Observações do DeepDDA | Vetor legado em execução; persistência por decisão pendente. |
| Ação escolhida | Lógica e instrumentação, sem trilha persistente completa. |
| Recompensa | Lógica legada e experimentação; persistência integral pendente. |
| Parâmetros anteriores e novos | Configuração legada; snapshots persistentes pendentes. |
| Motivo e momento da decisão | Diagnósticos técnicos parciais, sem modelo completo de eventos/decisões. |
| Observação do terapeuta | Perfil e registros existentes; registro clínico específico de evento não demonstrado. |

#### Dashboards / Relatórios de Acompanhamento

Entradas: histórico e séries da API. Saídas: gráficos por execução, comparativos por fase/nível, metadados e referências educativas. As telas Resultados e Comparativos foram ampliadas; Informações gerais não foi alterada. Não exibem a trilha integral de decisões, recompensas, pausas e interrupções planejada. Ver capítulo 4.

#### IA / Ajuste Dinâmico de Dificuldade

O Flow Psicofisiológico relaciona desafio, conforto físico, motivação e desempenho, buscando evitar fadiga, frustração, marasmo e tédio. Esse fundamento permanece. O DeepDDA já existe no ecossistema; a melhoria fornece dados ópticos a um caminho experimental de regras/recompensas do Mixer, sem novo treinamento ou alteração do vetor ONNX. Segurança clínica não pode ser inferida das regras experimentais.

### 5.3.2 Componentes adicionados ou aprofundados pela melhoria

#### Módulo de Monitoramento Psicofisiológico

Integra aquisição respiratória e óptica, qualificação inicial, processamento e apresentação. Entradas: fluxo/pressão, RED/IR, contato, qualidade, tempos e sequência. Saídas: estimativas disponíveis de BPM e SpO₂ DEMO, estados técnicos e dados para HUD, captura e Bridge. A frequência respiratória e percepção de esforço pertencem aos dados legados/contextuais; não se afirma um novo estimador respiratório implantado pela oximetria. A finalidade de apoio ao ajuste e segurança permanece experimental.

#### Aquisição respiratória e óptica — PITACO

O MPX5010DP fornece sinal respiratório e o MAX3010x os canais RED/IR. O firmware canônico ESP32-C3 usa MAX30105, SparkFun local e FIFO64. A aquisição respiratória ocorre em torno de 20 Hz e PPG em torno de 25 Hz efetivos conforme implementação. O firmware mantém timestamps, sequência, contato, contadores de overflow/atraso e BPM auxiliar. Os valores de frequência são nominais/observados no código, não uma garantia de taxa em toda condição. O Marco 04 documenta variante MAX30102; identificar montagem e binário em cada ensaio.

**Montagem física do protótipo PITACO 3.0**

<p align="center"><img src="capturas/hardware/pitaco-montagem-geral.webp" alt="Vista geral da montagem física do PITACO com pegador e módulo óptico acoplados" width="420"></p>

*Figura — Vista geral do protótipo físico da melhoria, fornecida pelo responsável. O pegador e o módulo óptico estão acoplados à estrutura respiratória, com cabeamento até o compartimento eletrônico. Detalhes da montagem no [Apêndice B](#apêndice-b--hardware-e-prototipação).*

A fotografia demonstra o acoplamento físico, mas não identifica inequivocamente o modelo do sensor ou o binário utilizado nem comprova proteção óptica, ergonomia ou validação clínica.

#### Qualificação de sinal — SQI Gate 01

O G1 avalia integridade inicial do RAW, sem melhorar ou reconstruir a forma de onda. A hierarquia de gates estudada na fundamentação não está integralmente implementada; a entrega utiliza G1. A janela é de aproximadamente 5 s, com os seguintes critérios atuais de bancada:

| Parâmetro | Valor no código |
|---|---:|
| Média mínima RED e IR | 5.000 contagens |
| Amplitude mínima RED | 350 contagens |
| Amplitude mínima IR | 500 contagens |
| Mínimo de amostras por janela | 50 |
| Início de clipping | 260.095 contagens (262.143 − 2.048) |

| Reason | Significado |
|---|---|
| 0 | PASS |
| 1 | Ausência de amostras |
| 2–3 | Média RED/IR abaixo do limiar |
| 4–5 | Amplitude RED/IR insuficiente |
| 6–7 | Clipping RED/IR |
| 8 | Número insuficiente de amostras |
| 9 | Descontinuidade de aquisição |
| 10 | Ausência de contato no JSON de sample, não código de avaliação da janela G1 |

Os limiares são experimentais e requerem reavaliação conforme sensor/montagem; a fonte normativa desta descrição é o [código Gate 01](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/frimeware2.4/sqi/gate_01_integrity.ino). PASS não certifica BPM/SpO₂ clinicamente válidos. Os sinais RAW adquiridos são preservados conforme os limites efetivos da captura e contrato.

#### Comunicação e filas Unity

O PitacoConnectionManager e SerialControllerPitaco24 identificam e recebem o dispositivo moderno por USB serial, interpretando JSONL e mantendo informações de recepção/atraso. Entradas: mensagens sample/g1 e comandos. Saídas: amostras e estados para controle respiratório, coordenador PPG e captura. O protocolo BLE e a ferramenta Python não são intermediários obrigatórios do jogo. Falhas, perda de mensagens e atrasos devem ser diagnosticados sem interpretar dado antigo como atual.

#### Processamento temporal e estimadores

PpgProcessingCoordinator acompanha contato, G1 e validade temporal, forma janela PPG de aproximadamente 8 s e orquestra o BPM por autocorrelação do IR e a SpO₂ DEMO por razão de razões RED/IR. Os algoritmos possuem critérios próprios de aceitação; aprovação G1 não garante publicação de ambas as estimativas.

| Parâmetro de engenharia observado | Valor |
|---|---:|
| Período de recálculo | 400 ms |
| Vigência máxima G1 | 6.500 ms |
| Mínimo de amostras G1 | 50 |
| Timeout de telemetria | 3 s |
| Confirmação de perda de contato | 3 amostras |
| Atraso máximo de fila para publicação atual | 2.000 ms |
| Retenção visual aplicável | até 2 s |
| Média móvel visual | até 60 s |

A janela de estimativa, a periodicidade de cálculo e a latência de comunicação são diferentes; esses parâmetros não comprovam cumprimento dos KPIs temporais de 800 ms. As medidas são experimentais e os nulos indicam indisponibilidade, não valor zero. A recuperação depende de novos dados elegíveis.

#### Módulo DeepDDA

O agente ML-Agents utiliza o modelo ONNX legado. Recebe o estado observado existente e produz ações de adaptação. O objetivo de incorporar oximetria permanece; nesta implementação o caminho é indireto, por OximetryDataBridge/Mixer, com regras e recompensas experimentais, sem alterar a dimensão do vetor ONNX ou afirmar novo treinamento.

#### Módulo de Observação do Estado

O método CollectObservations de DeepDDAAgent mantém as 16 observações abaixo, na ordem do código.

| Nº | Entrada real | Finalidade |
|---:|---|---|
| 1 | consecutiveTargetsMiss | Erros consecutivos em alvos |
| 2 | consecutiveObstacleHit | Colisões consecutivas com obstáculos |
| 3 | consecutiveTargetsHit | Acertos consecutivos em alvos |
| 4 | consecutiveObstacleMiss | Desvios consecutivos de obstáculos |
| 5 | ObjectSpeedFactor | Fator de velocidade |
| 6 | TargetsSucceeded | Alvos alcançados |
| 7 | TargetsFailed | Alvos não alcançados |
| 8 | currentPerformance | Desempenho atual |
| 9 | flowState | Estado de Flow |
| 10 | scaleBorgDelta | Variação da escala de Borg |
| 11 | performanceDelta | Variação de desempenho |
| 12 | episodePerformanceDelta | Variação de desempenho do episódio |
| 13 | InsPeakFlow | Pico inspiratório, com sinal/multiplicador conforme código |
| 14 | ExpPeakFlow | Pico expiratório, com multiplicador |
| 15 | InsFlowDuration | Duração inspiratória, com sinal/multiplicador |
| 16 | ExpFlowDuration | Duração expiratória, com multiplicador |

As últimas quatro entradas são zero quando não se satisfaz a condição do estado da sessão/perfil; a dimensão permanece fixa. Não incluem diretamente RED, IR, BPM ou SpO₂. O estado multimodal ampliado proposto na v1.5 (fase, nível, desempenho, SpO₂, Borg, alvos e obstáculos) permanece como referência de pesquisa, não o vetor atual. Fonte: [DeepDDAAgent.cs](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/Assets/_Game/Scripts/Core/Agents/DeepDDAAgent.cs).

#### Bridge de oximetria e elegibilidade

OximetryDataBridge utiliza LastMeasurement e mantém origem, idade, disponibilidade, natureza demonstrativa e elegibilidade para regras. O flag allowUncalibratedSpo2GameRulesForTesting pode estar ativo no Editor/Development; o uso da DEMO nas regras é bloqueado em builds comuns. A retenção visual e a média do HUD não alimentam decisões como novas medidas. O caminho legado é preservado; não confundir fallback de fonte elegível com substituição silenciosa de valores do HUD.

#### Módulo de Decisão do DeepDDA e Mixer

A decisão legada utiliza o estado observado e a lógica existente. A extensão trabalha regras experimentais pelo Mixer; não constitui nova política clínica ou modelo treinado. As ações abaixo mantêm a finalidade da proposta e delimitam o atendimento.

| Condição / ação prevista | Situação |
|---|---|
| Manter dificuldade em desempenho adequado | Lógica legada preservada. |
| Aumentar desafio em desempenho alto | Lógica legada preservada. |
| Reduzir desafio em desempenho baixo ou esforço | Lógica legada e experimentação; efeito da nova SpO₂ não validado clinicamente. |
| Reduzir ou pausar por limite de SpO₂ | Regra experimental, não limite individual aprovado. |
| Interromper por condição crítica | Política clínica planejada; depende de medição e critérios validados. |
| Sinal inválido ou desconectado | Suspender estimativas e sinalizar estado; não inferir risco nem pausa obrigatória. |

#### Módulo de Ação no Jogo

Transforma ações em alterações do exergame. Manter, aumentar e reduzir dificuldade pertencem à lógica legada; alterações podem afetar velocidade, parâmetros de objetos e dificuldade. Pausar e interromper por risco são finalidades planejadas, não ações clínicas comprovadas do novo sensor. O estado de monitoramento é independente do estado terapêutico.

#### Módulo de Recompensa

A recompensa representa avaliação da ação em relação ao objetivo do aprendizado por reforço. O Flow Psicofisiológico fundamenta equilíbrio entre desempenho, desafio, conforto físico/motivacional e diversão. Recompensas e diagnósticos experimentais foram trabalhados sem comprovar novo treinamento, aprendizado online ou efetividade clínica.

| Situação originalmente planejada | Recompensa conceitual / atendimento |
|---|---|
| Bom desempenho e desafio adequado | Positiva na proposta; lógica de desempenho legada. |
| SpO₂ em queda | Penalidade experimental; depende de validação da medição para uso clínico. |
| Esforço elevado | Penalidade conceitual conforme política do Flow; integração completa não demonstrada. |
| Dificuldade muito baixa ou alta | Penalidade conceitual por marasmo/tédio ou fadiga/frustração; não comprova estado clínico. |

#### HUD de monitoramento

Recebe estado técnico e medidas do coordenador. Exibe conexão, contato, qualidade, BPM atual, O2 DEMO atual e médias móveis de até 60 s. Retenções marcadas visualmente são temporárias e não alimentam a IA. A nomenclatura histórica PITACO 2.4 permanece no texto atual do HUD; não implica alteração da denominação PITACO 3.0. Ver capturas reais e estados no capítulo 4.

#### Módulo de Snapshots de Parâmetros

**Planejado, não concluído.** Deve registrar parâmetro anterior, novo parâmetro, motivo, instante e sessão/execução associada. Configuração em memória e GameParameter legado não equivalem a snapshots vinculados a decisões. Preserva-se o modelo proposto em 5.2.6 e RF32.

#### Módulo de Controle de Estado da Sessão

**Parcial/planejado.** O legado controla início e finalização de execução; a extensão controla disponibilidade técnica da oximetria, suspensão e recuperação de estimativas. A máquina clínica originalmente proposta distingue em andamento, pausada, retomada, interrompida e finalizada. A persistência e retomada completa desses estados por risco fisiológico não foram demonstradas; ver D06. O profissional mantém autoridade de intervenção.

#### Módulo de Registro de Decisões e Eventos

**Parcial.** Diagnósticos do firmware, Unity/Mixer e API registram estados e informações técnicas. O registro completo planejado inclui tipo de evento, motivo, instante, fase/nível, medição validada, ação, recompensa e observação profissional. Os logs atuais não equivalem à persistência individual de decisões, nem estabelecem história clínica completa. As coleções deepDdaDecisions e gameParameterSnapshots permanecem propostas. Exemplos clínicos da v1.5 não são registros reais.

#### Módulo de Setup Terapêutico e Parâmetros do Exergame

Configuração inicial usa parâmetros de fase/nível, capacidades respiratórias e velocidade conforme legado. O profissional define a sessão. A proposta prevê também limite mínimo individual de SpO₂, tempo máximo, Borg inicial e permissões de ajuste; a extensão clínica de limites e regras não foi demonstrada. Faixas do dashboard não são configuráveis para tratamento.

#### Captura e persistência por execução

**Integração em branch PR #14.** A captura associa resultado da fase a fluxo, BPM, SpO₂ DEMO e PPG RAW; consolida os dados após finalização e confirmação da Borg, produz JSON local e envio HTTPS quando habilitado. Preserva identidade clientRunId para reenvio; prepara pendência em falha. A recuperação integral de pausa/cancelamento e todas as cenas/minigames ainda deve ser demonstrada. O Marco 04 registra uma execução de engenharia, não uma taxa geral de sucesso.

#### Validação de contrato e idempotência

**Implementado no backend.** Pitaco3Contract valida estrutura, dispositivos, limites e tipos; SendPlataformOverview verifica identidade, deriva resumo respiratório e vincula documento de séries ao overview. Reenvio com mesma identidade retorna 200, nova gravação 201, conflito 409. Limpeza compensatória reduz risco de órfãos, não constitui garantia transacional. Índice parcial único declarado, implantação efetiva no Atlas ainda não conferida.

#### API de consulta e resumos técnicos

**Implementado no backend.** As funções de leitura consultam histórico, documento de sinais e resumos de fisiologia. Pitaco3Read estrutura filtros e estatísticas de estimativas; o resumo de SpO₂ é demonstrativo e a cobertura técnica mede disponibilidade, não acurácia. O GameToken delimita conta/grupo; autorização granular e exclusão integral são pontos de revisão do capítulo 6.

#### Módulo de Relatório Psicofisiológico da Sessão

**Parcial.** A proposta previa relatório integrado de desempenho, ajustes, motivos, recompensas, pausas, tolerância fisiológica e observações do terapeuta. A entrega apresenta séries e resumos técnicos por execução no Health InfoCharts, com filtros e histórico comparativo. Não exibe trilha integral de decisões, estado clínico ou validade fisiológica. A ausência de dado não representa normalidade.

#### Visualização e tratamento de séries no frontend

**Implementado em código.** Pitaco3ResultsPanel consulta e seleciona execução por período, sinais e qualidade; Pitaco3ComparativePanel filtra fase/nível e apresenta pico expiratório, BPM médio e SpO₂ média DEMO. Adaptadores preservam lacunas, referências educativas são opcionais e não afetam dados, redução visual de fluxo/PPG até 1.200 pontos não modifica MongoDB ou resposta HTTP. Cache de até cinco documentos por paciente reduz requisições repetidas; não resolve todo o custo de transferência ou escala. Ver capítulo 4.

#### Resumo dos componentes e alterações

| Componente | Situação | Papel na melhoria |
|---|---|---|
| Jogo / Plataforma | Legado ampliado | Controle respiratório, feedback, integração local. |
| Cadastro e Perfil | Legado | Identificação e vínculo por paciente/execução. |
| Calibração Respiratória | Legado | Setup respiratório preservado. |
| Histórico e Persistência | Parcial / branch | Quatro séries e vínculo de resultado; decisões pendentes. |
| Dashboard / Relatórios | Implementado técnico | Resultados e Comparativos. |
| IA / Ajuste Dinâmico | Legado / experimental | Modelo ONNX preservado, regras Mixer. |
| Monitoramento Psicofisiológico | Experimental | Aquisição, qualificação e estimativas. |
| DeepDDA / Observação | Legado | 16 observações; oximetria direta pendente. |
| Decisão / Ação / Recompensa | Legado / experimental | Regras e recompensas, sem validação clínica. |
| Snapshots | Planejado | Parâmetros antes/depois vinculados à decisão. |
| Controle de Estado | Parcial | Estados técnicos; política clínica pendente. |
| Registro de Decisões e Eventos | Parcial | Diagnósticos, sem registro integral. |
| Setup Terapêutico | Legado / pendente | Parâmetros respiratórios, limites individuais pendentes. |
| Relatório Psicofisiológico | Parcial | Séries e resumos técnicos, relatório ampliado pendente. |
| Aquisição e SQI | Implementado experimental | MPX5010DP, PPG, FIFO, contato e G1. |
| Comunicação e filas | Implementado | USB serial, JSONL, recepção temporal. |
| Coordenador e estimadores | Experimental | BPM e SpO₂ DEMO, qualidade e frescor. |
| Bridge | Experimental | Elegibilidade e origem do dado. |
| HUD | Experimental | Estado, medidas atuais e médias visuais. |
| Gravação local/remota | Branch Unity #14 | Execução, quatro séries, identidade e pendência. |
| Contrato / API | Implementado | Escrita, idempotência, leitura e resumos. |
| Adaptadores/gráficos | Implementado | Seleção, filtros, lacunas, decimação e cache. |

---

## 5.4 Stack Tecnológica

As escolhas preservam a compatibilidade com o ecossistema I Blue It e reduzem mudanças desnecessárias de arquitetura. A proposta histórica ESP-IDF foi substituída no firmware canônico por Arduino Core ESP32; a extensão reutiliza a infraestrutura de jogo e serviços existentes. As justificativas abaixo são técnicas, baseadas na implementação e no contexto de compatibilidade, não resultado de benchmark formal entre alternativas.

### Stack atual por camada e justificativas

| Tecnologia | Camada | Justificativa / uso |
|---|---|---|
| ESP32-C3 | Hardware | Preserva o microcontrolador do PITACO e os periféricos para aquisição e comunicação. |
| MPX5010DP | Hardware | Mantém a aquisição respiratória por pressão do legado. |
| MAX30105 / família MAX3010x | Hardware | Disponibiliza canais RED/IR necessários ao PPG. MAX30102 foi utilizado em variantes de estudo; não presumir equivalência de montagem ou calibração. |
| Arduino Core ESP32 | Firmware | Reutiliza a estrutura de sketches, bibliotecas e interfaces de periféricos da integração canônica. |
| C/C++ | Firmware | Controle de aquisição, buffers, comunicação e recursos embarcados. |
| SparkFun MAX3010x | Firmware | Abstração da leitura óptica e FIFO; driver local ajustado, licença preservada. |
| I²C | Comunicação local | Interface entre ESP32-C3 e sensor óptico. |
| USB/serial | Comunicação | Integração direta ao computador que executa o jogo e compatibilidade com o protocolo legado. |
| JSONL | Comunicação | Delimitação por linha de amostras e eventos G1, com campos explícitos e nulos. |
| BLE/GATT | Comunicação auxiliar | Preserva recursos sem fio e notificações de diagnóstico; não caminho principal Unity. |
| OTA / Update | Firmware auxiliar | Suporte de atualização do firmware existente, sem afirmar segurança ou validação integral do processo. |
| Unity 2022.3.4f1 | Jogo | Preserva o motor do I Blue It, cenas, física e interface. |
| C# | Jogo | Compatibilidade com módulos existentes e implementação de processamento e interface local. |
| ML-Agents release_21 | IA | Reutilização da infraestrutura de agentes já presente no ecossistema. |
| ONNX | IA | Preserva o formato e contrato de inferência do modelo existente; não houve novo treinamento demonstrado. |
| Newtonsoft.Json para Unity | Serialização | Dependência do projeto para representação JSON e integração aos contratos existentes. |
| JavaScript / Node.js | Backend | Preserva o runtime e os contratos dos endpoints; validação modular das séries. CI documentada em Node 22. |
| Azure Functions | Backend | Preserva o padrão Function-per-Endpoint e publicação HTTP existente. |
| HTTPS / JSON | Integração remota | Transporte do contrato de escrita/leitura via internet; TLS não implica autorização granular. |
| MongoDB Atlas | Banco | Continuidade do modelo documental, com arrays incorporados e extensão aditiva. |
| Mongoose | Banco | Modelagem de documentos, validação estrutural e consultas no ecossistema existente. |
| React 16 | Web | Reutiliza a aplicação e seus fluxos de navegação. |
| Material UI 5 | Web | Componentes de interface e padronização de seletores, formulários e acessibilidade visual. |
| Recharts 2 | Web | Gráficos temporais e comparativos, com lacunas, legendas e faixas opcionais. |
| Axios | Web/API | Consumo das rotas HTTP existentes. |
| Azure App Service | Hospedagem web | Publicação da aplicação web documentada no Marco 04. |
| 123-SGR | Referencial arquitetural | Contextualiza multimodalidade e integração do ecossistema; não é biblioteca ou runtime novo. |

ESP-IDF continua como tecnologia subjacente do Arduino Core ESP32 e como stack da PoC histórica, não ambiente autoral principal do sketch atual. TensorFlow, PyTorch, Docker e Nginx são tecnologias citadas no contexto histórico; não foram confirmadas como dependências operacionais da extensão atual. Não se presume novo treinamento da IA. As dependências de conta/serviços legados não são enumeradas exaustivamente; manifests são a fonte de versões.

### Ferramentas de engenharia e diagnóstico

| Ferramenta | Justificativa / limite |
|---|---|
| Arduino CLI | Compilar sketch ESP32-C3 e validar dependências embarcadas em CI. |
| C++ host | Testar lógica G1 independente do hardware. |
| Python | Testes, coleta e diagnóstico USB/BLE independente do jogo. |
| Cppcheck | Análise estática de firmware com escopo documentado. |
| Clang-Tidy | Análise estática da rotina G1/host, não cobertura integral de todos os arquivos Arduino. |
| Unity Test Framework | Infraestrutura de testes Unity; execução integral de cenas não verificada. |
| Node.js e mocks | Testes de contrato, endpoint e leitura sem dependência de Atlas real. |
| Jest / React Testing Library | Testes de adaptadores, referências e componentes aplicáveis. |
| SonarCloud | Análise estática backend/frontend no escopo do portfólio; resultado mais recente não verificado nesta revisão. |
| GitHub Actions | Automação de build/testes e implantação aplicável a firmware, backend e frontend. |
| Azure OIDC | Autenticação de workflows de deploy documentada, sem substituir gestão de acesso da aplicação. |

Os pipelines e logs dão suporte aos requisitos de engenharia; não comprovam cobertura integral, validação física ou aprovação clínica. Os resultados de análise estática, testes e evidências permanecem na documentação técnica e serão vinculados ao planejamento e apêndices.

### Repositórios e rastreabilidade

| Repositório | Responsabilidade |
|---|---|
| [RFC-IBlueIt-Pitaco3.0-Multimodal](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal) | RFC, decisões, evidências e documentação central. |
| [PITACO-V3.0-FRIMEWARE](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE) | Firmware, driver, ferramentas de bancada e testes. |
| [PITACO3.0-iblueit-psychophysiological-flow](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow) | Unity, processamento, HUD, Mixer/DeepDDA e integração de gravação PR #14. |
| [PITACO3.0-iblueit-server-side](https://github.com/PHV00/PITACO3.0-iblueit-server-side) | API, schemas, contratos, consultas e testes. |
| [PITACO3.0-iblueit-health-Infocharts](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts) | Aplicação web, gráficos e comparativos. |

A separação em repositórios conserva ciclos de release e responsabilidades. Contratos compartilhados e documentação central evitam acoplamento desnecessário. Para reprodução de ensaio, identificar montagem física, firmware/binário, commit Unity, payload e deploy correspondente. Não atribuir o mesmo sensor físico ou hash a todos os registros.

| Área arquitetural | Requisitos / fluxos relacionados |
|---|---|
| Firmware e qualificação | RF01–06, RF35–37, RNF02–03, RNF06–07; D02, D03, D05, D08 |
| Unity, HUD e temporalidade | RF07, RF11–12, RF20–21, RF36, RNF04, RNF10–11, RNF20, RNF25, RN23; D03, D05, D08 |
| Mixer / DeepDDA | RF25, RF27–34, RNF08–09, RN22; D06–07 |
| Persistência e contratos | RF13–16, RF23, RF26, RF37–38, RNF12–15; D04, D09 |
| Consulta e frontend | RF21–24, RF39, RNF10–11, RNF26–27; D04 |
| Engenharia | RNF16–19, RNF21–24; testes, documentação, CI/CD e observabilidade |

**Fontes da revisão:** [arquitetura central](../ARQUITETURA.md), [integrações](../INTEGRACOES.md), [evidências](../EVIDENCIAS.md), [limitações](../LIMITACOES.md), [firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/tree/main/frimeware2.4), [Unity / manifest](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/Packages/manifest.json), [backend / package.json](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/package.json), [frontend / package.json](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/package.json) e [modelo oficial do Playbook](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/documentation/RFC/modelo-de-RFC.md). Os diagramas e mapas JSON foram reconciliados com código e documentos consultados; não houve novo teste físico, consulta direta ao Atlas, verificação de todos os caminhos legados ou validação clínica nesta revisão.

---

# 6. Segurança e Privacidade

O ecossistema I Blue It manipula dados relacionados ao acompanhamento de pacientes em sessões de reabilitação respiratória. A melhoria proposta amplia esse tratamento com sinais ópticos PPG RED/IR, estimativas de BPM e SpO₂, metadados de qualidade e novas formas de consulta e persistência. A segurança dessas informações deve ser considerada em todas as camadas afetadas pela extensão.

**Delimitação de escopo:** este capítulo trata exclusivamente dos controles implementados, requisitos e dependências de segurança da melhoria PITACO 3.0. O cadastro, a autenticação geral, os perfis de acesso, a infraestrutura preexistente e as demais funcionalidades do I Blue It são reutilizados como base. A refatoração global da autenticação, das credenciais, das rotinas de cadastro ou de outras funções legadas não constitui objetivo deste Portfólio. Controles herdados são apresentados apenas como contexto ou dependência quando afetam diretamente os novos dados; não são atribuídos à melhoria como entregas próprias. A [RFC v1.5 original](RFC_v1.5_original.md#6-segurança-e-privacidade) conserva o levantamento histórico mais abrangente.

A análise a seguir distingue controles encontrados no código, integração ainda em branch e condições necessárias para uso de dados reais. A SpO₂ DEMO não constitui medição clínica validada; ainda assim, sinais e estimativas associados a um paciente devem receber proteção adequada. Não se declara conformidade integral com OWASP, LGPD ou certificação clínica com base na inspeção documental.

### 6.0.1 Autenticação, autorização e fronteiras de confiança

A extensão utiliza a infraestrutura de autenticação e o GameToken já existentes no I Blue It. A melhoria não cria novos perfis de usuário, mecanismo de login ou gestão de senhas. O GameToken é utilizado pelo jogo e pela aplicação web para acessar a API e delimitar o escopo dos registros. A verificação de token é um controle de acesso reutilizado; o isolamento por conta/grupo não equivale à autorização individualizada por paciente e profissional.

| Operação da melhoria | Controle observado | Limite ou condição |
|---|---|---|
| Receber telemetria do PITACO | Identificação do dispositivo e comunicação local USB/serial. | Identificação de protocolo não é autenticação criptográfica do sensor. |
| Enviar resultado e séries | Verificação de GameToken, validação estrutural do payload e associação por pacientId/clientRunId. | A verificação de vínculo individual do paciente com o solicitante não está demonstrada na função de escrita. A proteção depende também da autorização do ecossistema. |
| Consultar histórico | Filtro por paciente e _gameToken em GetPacientPlataformOverview. | Isolamento por token observado; permissões individuais dentro do grupo não comprovadas. |
| Consultar sinais | Filtro por identificador do documento e _gameToken em GetFlowDataDevice. | Evita a consulta de documentos de outro token no caminho analisado, sem substituir autorização por paciente. |
| Consultar resumos fisiológicos | Escopo por token nos resultados e documentos de sinais; projeção dos campos necessários. | Não constitui autorização clínica individual. |
| Reenviar execução | Identidade e escopo por token/clientRunId. | Idempotência evita duplicação indevida, não autentica o dispositivo nem comprova integridade criptográfica. |
| Exibir resultados | Interface consulta a API, não o MongoDB diretamente. | Seleção de paciente e controles da interface não substituem autorização no servidor. |

O contrato normativo de acesso continua restrito aos usuários autorizados, conforme RN09, RN10 e RNF15. A verificação granular para os novos registros, inclusive sua associação e remoção, é condição de segurança da integração e deve ser tratada com os responsáveis pelo ecossistema. Não se presume que a política de expiração, revogação ou gestão de tokens preexistente tenha sido reimplementada neste trabalho.

Fontes: [SendPlataformOverview](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/SendPlataformOverview/index.js), [GetPacientPlataformOverview](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/GetPacientPlataformOverview/index.js), [GetFlowDataDevice](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/GetFlowDataDevice/index.js), [GetPacientPlataformPhysiologySummary](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/GetPacientPlataformPhysiologySummary/index.js) e [testes de leitura](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/tests/pitaco3.read.test.js).

### 6.0.2 Comunicação, criptografia e armazenamento

A arquitetura separa aquisição, processamento local, API e armazenamento. O dispositivo não precisa de acesso direto à internet ou ao banco de dados. A Unity é o gateway de aplicação IoT; os serviços remotos são acessados por HTTPS/JSON. O caminho USB reduz a exposição direta à rede, mas não fornece por si só confidencialidade, autenticidade ou integridade criptográfica dos dados.

| Camada | Medida ou tecnologia utilizada | Limitação / cuidado aplicável à melhoria |
|---|---|---|
| Sensor → firmware | I²C para PPG; entrada analógica para pressão. | Proteger montagem física e acesso ao equipamento. |
| Firmware → Unity | USB/serial JSONL direto. | Não foi demonstrada autenticação criptográfica do dispositivo ou proteção criptográfica da telemetria local. |
| Diagnóstico auxiliar | USB ou BLE/GATT; OTA auxiliar. | Não constitui caminho principal da Unity; segurança do pareamento e atualização não verificada. |
| Unity → API | HTTPS/JSON e GameToken. | Envio das novas séries na PR #14; não houve ensaio de configuração TLS. Não registrar credenciais em logs/evidências. |
| Frontend → API | HTTPS/JSON. | Proteger credenciais e dados retornados; autorização é responsabilidade do servidor. |
| API → Atlas | Driver MongoDB/Mongoose e credencial por configuração de ambiente. | A melhoria reutiliza o serviço existente; permissões efetivas, TLS interno, criptografia em repouso, backup e localização não foram inspecionados. |
| JSON local e pendências Unity | Persistência de execução no computador, na PR #14. | Criptografia em repouso e controle de acesso não demonstrados; restringir acesso ao diretório e limitar retenção. |
| Cache do frontend | Até cinco documentos de séries em cache de aplicação por paciente. | Limpeza na troca de paciente documentada; não presumir eliminação de outras cópias, exportações ou caches externos. |

A gestão geral de identidade, segredos e infraestrutura é uma dependência institucional, não uma refatoração atribuída à extensão. Para os novos componentes, utilizar configurações de ambiente, evitar credenciais em código, artefatos, logs e capturas, e exigir proteção apropriada em ambientes que processem dados reais.

### 6.0.3 Validação, integridade e robustez

| Controle desenvolvido | Aplicação na melhoria | Limite |
|---|---|---|
| Validação do contrato | Pitaco3Contract valida tipos, estrutura, dispositivos, campos temporais e limites das séries. | Não equivale a teste abrangente de injeção ou auditoria de segurança. |
| Limite de payload | Até 9 MiB de JSON na API; limites de amostras por série conforme seção 5.2. | Não comprova limitação de taxa ou resistência a indisponibilidade deliberada. |
| Identidade de execução | clientRunId, schemaVersion e flowDataDevicesId. | Rastreabilidade por execução; não representa identidade autenticada do sensor ou do titular. |
| Idempotência | Reenvio reconhecido por token e identidade; rejeição de conflito. | Índice único parcial declarado no schema, aplicação efetiva no Atlas ainda não conferida. |
| Limpeza compensatória | Tentativa de remover séries órfãs quando falha a gravação do overview. | Não é garantia transacional nem mecanismo de eliminação solicitado pelo titular. |
| Integridade técnica do sinal | Gate 01, contato, sequência e controle temporal na Unity. | SQI não é mecanismo de segurança criptográfica e não valida a fisiologia. |
| Elegibilidade de estimativas | SpO₂ DEMO restrita a experimentação autorizada; bloqueio de uso nas regras em builds comuns; HOLD exclusivamente visual. | Não comprova segurança clínica nem política validada de pausa. |
| Falhas de envio | JSON local e preparação de pendência na PR #14. | Recuperação completa e proteção do arquivo pendente ainda não demonstradas. |
| Consulta de resumos | Projeção de BPM/SpO₂ sem transferir RAW/fluxo no endpoint de resumos. | Reduz transferência desnecessária; não constitui anonimização dos dados. |

Os testes de contrato e de leitura documentados no Marco 04 incluem cenários de token inválido, isolamento por conta, conflito de identidade e validação de dados. Os testes com mocks não comprovam a segurança de todo o ambiente publicado. Fontes: [contrato](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/shared/Pitaco3Contract.js), [testes de endpoint](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/tests/pitaco3.endpoint.test.js), [testes de leitura](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/tests/pitaco3.read.test.js) e [Marco 04 backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md).

### 6.0.4 Preocupações de segurança — OWASP Top 10

A [OWASP Top 10:2025](https://owasp.org/Top10/2025/) é utilizada como referência de classificação de riscos da integração, não como certificação ou checklist de refatoração de todo o I Blue It.

| Categoria | Controle / relação com a extensão | Limite ou requisito aplicável |
|---|---|---|
| A01 — Broken Access Control | Escopo por GameToken nas consultas e documentos. | Confirmar autorização dos novos registros por paciente/solicitante na escrita, leitura e remoção. |
| A02 — Security Misconfiguration | Integração por serviços Azure e configuração de ambiente existente. | Conferir configuração efetiva dos serviços utilizados pela melhoria; infraestrutura geral é dependência. |
| A03 — Software Supply Chain Failures | Dependências versionadas, driver local, manifests, CI e análise estática. | Não se comprovou auditoria completa de dependências, proveniência ou vulnerabilidades. |
| A04 — Cryptographic Failures | HTTPS nos caminhos remotos. | Proteção local, configuração TLS e armazenamento em repouso requerem verificação; não atribuir segurança de credenciais legadas à extensão. |
| A05 — Injection | Contrato de dados e filtros construídos no servidor. | Testes específicos de segurança dos novos endpoints são necessários para ampliar garantia. |
| A06 — Insecure Design | Separação de camadas, identidade de execução e limites explícitos. | Delimitar confiança, autorização, retenção e eliminação dos novos sinais desde o design. |
| A07 — Authentication Failures | Reutilização do GameToken e rejeição de token inválido. | Autenticação e ciclo de vida de tokens são dependências legadas; verificar sua adequação ao acesso aos novos dados sem ampliar o escopo para refatoração geral. |
| A08 — Software or Data Integrity Failures | Validação contratual, idempotência e rastreabilidade técnica. | Não equivalem a assinatura de firmware, autenticidade do sensor ou integridade criptográfica. |
| A09 — Security Logging and Alerting Failures | Logs técnicos e diagnósticos da melhoria. | Sanitizar informações e distinguir observabilidade de auditoria de segurança; alertas de segurança não demonstrados. |
| A10 — Mishandling of Exceptional Conditions | Respostas de erro, recuperação técnica e limpeza compensatória. | Testar caminhos de falha da integração, pendências e eliminação dos novos registros. |

### 6.0.5 Observabilidade com proteção de dados

A observabilidade documentada no RNF22 deve permitir acompanhar o percurso dos dados e diagnosticar falhas da extensão sem expor informações pessoais desnecessárias. Os registros técnicos não constituem trilha completa de auditoria de segurança nem comprovam quem consultou cada dado.

| Camada | Eventos técnicos pertinentes | Proteção necessária |
|---|---|---|
| PITACO | Estados PPG, contato, G1, FIFO, perdas e diagnóstico de aquisição. | Sinais RAW em logs de bancada devem usar contexto de teste ou tratamento apropriado; não vincular nomes pessoais. |
| Unity | Recepção, fila, qualidade, publicação, estado do HUD, captura, tentativa de envio e status HTTP. | Não divulgar tokens, nomes, caminhos identificáveis ou payloads de pacientes. |
| Backend | Resultado de gravação, identidade de execução, status de consulta, rejeições e falhas. | Restringir acesso aos logs; não registrar segredos ou séries sensíveis desnecessariamente; identificadores podem permitir associação. |
| Frontend | Erros de consulta, ausência de dados e estado de carregamento. | Não expor dados fisiológicos ou credenciais no console, screenshots e relatórios de falha. |

Exemplos reais para documentação técnica devem ser selecionados de ensaios com dados de teste ou devidamente desidentificados. Não incluir GameToken, credenciais, nomes, identificadores pessoais ou JSON clínico identificável em repositório público. A sanitização sistemática, política de retenção e verificação de todos os caminhos de log da melhoria não foram demonstradas. A documentação de observabilidade deve tratar os exemplos por camada separadamente da narrativa de testes, respeitando estes limites.

---

## 6.1 Privacidade e LGPD

A melhoria utiliza o cadastro e contexto terapêutico existentes para associar as novas informações fisiológicas ao paciente e à execução. Não propõe nova coleta de atributos cadastrais ou credenciais. Dados referentes à saúde, quando associados a pessoa natural, são dados pessoais sensíveis nos termos da Lei nº 13.709/2018 (LGPD). A natureza demonstrativa da SpO₂ não elimina o caráter sensível de seu tratamento.

### 6.1.1 Inventário dos dados afetados pela melhoria

| Categoria | Dados coletados/utilizados | Armazenamento / finalidade | Remoção aplicável |
|---|---|---|---|
| Identificação e contexto legado reutilizado | pacientId, escopo _gameToken, fase, nível, timestamps, resultado, pontuação, Borg e referência de execução. | PlataformOverview e FlowDataDevice; associação ao resultado existente. Não são novos atributos de cadastro. | Remover ou desassociar registros da melhoria conforme solicitação autorizada e base legal, preservando coerência das referências. |
| Fluxo respiratório | flowValue e timestamp. | flowDataDevices[].flowData; continuidade do dado respiratório associado à execução PITACO 3.0. | Abranger o documento ou o subdocumento correspondente, conforme referências e política aplicável. |
| BPM | Estimativa, timestamps, deviceTimeMs, autocorrelation, status, contato, G1 e queueLagMs. | flowDataDevices[].bpmData; monitoramento experimental, análise e consulta. | Abranger séries e cópias correspondentes. |
| SpO₂ DEMO | spo2Percent, ratioOfRatios, isDemonstration e metadados temporais/de qualidade. | flowDataDevices[].spo2Data; estudo de oximetria, sem validação clínica. | Abranger séries e cópias correspondentes. |
| PPG RAW | RED, IR, sequência, timestamps, contato, sqiReason e queueLagMs. | flowDataDevices[].ppgRawData; rastreabilidade e investigação dos sinais/estimadores. | Abranger sinais brutos e cópias, não somente os resumos. |
| Metadados da execução | clientRunId, schemaVersion, deviceName, rawSamplesOmitted e flowDataDevicesId. | Overview e documento de sinais; versionamento, associação e idempotência. | Considerar identificadores vinculáveis e integridade referencial. |
| Cópia local e pendências | JSON contendo resultado, séries e metadados. | Computador Unity, na PR #14; gravação local e diagnóstico/recuperação de envio. | Excluir ou conservar conforme política aplicável, incluindo pendências que poderiam reenviar dados removidos. |
| Resumos e apresentação | Estatísticas derivadas, médias móveis e dados gráficos. | Resumos calculados na API, HUD e cache de aplicação; não se afirma uma nova coleção de resumos. | Invalidar cópias/cache pertinentes e considerar exportações efetivamente realizadas. |
| Diagnósticos | Estados técnicos, sequência, qualidade, resultado de envio e identificadores de execução quando registrados. | Console/logs locais ou da aplicação; observabilidade. | Aplicar retenção, sanitização e remoção conforme política de logs e requisitos legais. |
| Eventos clínicos e decisões IA | Alertas, pausas, decisões, recompensas e snapshots planejados. | Persistência integral não implementada conforme capítulo 5. | Incluir no inventário e política de eliminação se implantados futuramente. |

O cadastro, contas, parâmetros legados, calibração e demais registros existentes continuam sob a governança do I Blue It. Não são apresentados como novas categorias de coleta desta melhoria. O levantamento completo histórico permanece na v1.5.

### 6.1.2 Ciclo de vida dos dados


```mermaid
flowchart TD
    F["PITACO — pressão, RED/IR, contato e G1"]
    U["Unity — processamento e HUD"]
    L[("JSON local / pendências — PR 14")]
    A["Azure Functions — validação e escrita"]
    D[("MongoDB Atlas — overview e quatro séries")]
    Q["API de consulta e resumos"]
    W["Health InfoCharts — gráficos e cache"]
    T["Usuário autorizado"]
    X["Logs técnicos"]
    B["Backups / exportações quando existentes — política a verificar"]
    F -->|"USB / JSONL"| U
    U -->|"Registro local na PR 14"| L
    U -->|"HTTPS / JSON — PR 14"| A
    A -->|"Persistência"| D
    Q -->|"Consulta por escopo"| D
    Q -->|"HTTPS / JSON"| W
    T -->|"Consulta"| W
    F -.-> X
    U -.-> X
    A -.-> X
    D -.-> B
    W -.-> B
```

A consulta web passa pela API; o profissional não acessa o banco diretamente. A figura identifica possíveis cópias relevantes, sem afirmar que backups ou exportação integral das novas séries tenham sido configurados ou demonstrados. O fluxo local encontra-se na PR #14, aberta e em rascunho na data de revisão.

O documento de integração Unity descreve caminhos locais que podem conter identificação do paciente. Para os registros da melhoria, preferir identificadores pseudonimizados, acesso restrito e retenção definida. Pseudonimização não equivale a anonimização quando é possível restabelecer o vínculo com o titular. Fonte: [documentação E2E Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/feature/pitaco3-unity-oximetry-persistence/docs/PITACO3_UNITY_END_TO_END.md).

### 6.1.3 Solicitação e eliminação dos novos registros

O Playbook solicita explicar como o usuário poderá solicitar remoção de dados. A extensão reutiliza o contexto de gestão de pacientes do I Blue It e não implementou um portal novo de direitos dos titulares. A eliminação das novas séries depende da integração com as rotinas e a governança do ecossistema.

A rotina legada de remoção do paciente contempla a exclusão de resultados, mas não inclui explicitamente os documentos FlowDataDevice referenciados. Como a melhoria utiliza essa coleção para armazenar BPM, SpO₂ DEMO e PPG RAW, a lacuna é uma **dependência diretamente relevante à privacidade da extensão**: excluir o overview não garante a eliminação das séries. Não se atribui à melhoria a refatoração da exclusão de todos os registros legados. A confirmação de remoção dos novos dados exige validação do vínculo, tratamento das referências, verificação do resultado da operação e consideração das cópias locais/pendentes. Fonte: [rotina de remoção existente](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/DeletePacient/index.js).

| Registro da extensão | Estado de eliminação |
|---|---|
| Overview da execução PITACO 3.0 | Contemplado pela rotina existente em determinadas modalidades de exclusão; conclusão e autorização devem ser confirmadas. |
| FlowDataDevice / quatro séries | Eliminação por referência não demonstrada na rotina existente. |
| JSON local e pendências Unity | Eliminação integrada não demonstrada; avaliar também prevenção de reenvio após remoção. |
| Cache da aplicação | Limpeza na troca de paciente; invalidação por solicitação de remoção não demonstrada. |
| Logs, backups e exportações | Aplicar política de retenção/eliminação definida pelos responsáveis; não afirmar exclusão imediata de todas as cópias. |

**Processo previsto para solicitar remoção:** o titular ou representante legal deverá encaminhar a solicitação pelo canal institucional designado pelo controlador do tratamento. A identidade, legitimidade, base legal e eventuais hipóteses de conservação devem ser avaliadas antes da execução. O canal específico, responsáveis e procedimento de atendimento ainda precisam ser formalizados pelos responsáveis pelo ecossistema; não se afirma a existência de uma interface de solicitação na melhoria.


```mermaid
flowchart TD
    A["Titular ou representante solicita remoção ao responsável institucional"]
    B["Verificar identidade, legitimidade e autorização"]
    C["Avaliar finalidade, base legal e hipóteses de conservação"]
    D["Localizar execução, referências, séries e cópias da extensão"]
    E["Executar eliminação ou anonimização aplicável, com integridade referencial"]
    F["Invalidar cópias e pendências conforme política aplicável"]
    G{"Resultado verificado?"}
    H["Registrar resultado e comunicar ao titular"]
    I["Registrar falha, corrigir e verificar novamente"]
    A --> B --> C --> D --> E --> F --> G
    G -->|"Sim"| H
    G -->|"Não"| I
    I --> D
```

O diagrama é um processo **proposto**, não comprovação de implementação. A execução técnica deve ser autorizada, concluída e verificada antes de confirmar o atendimento. Em caso de retenção legalmente justificada, informar a condição aplicável ao titular. A remoção de dados da extensão não implica apagar indiscriminadamente outros dados legados que possuam finalidade ou obrigação de conservação distinta. As garantias dependem de coordenação com os responsáveis pelo I Blue It.

### 6.1.4 Governança e proteção dos dados

A [Lei nº 13.709/2018 — LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) orienta o tratamento dos novos dados por finalidade, adequação, necessidade, segurança e prevenção (art. 6º), bases legais para dados sensíveis (art. 11), proteção de crianças e adolescentes (art. 14), direitos dos titulares (art. 18), conservação nas hipóteses legais (art. 16), medidas de segurança e incidentes (arts. 46 e 48). A extensão não estabelece por conta própria uma política jurídica ou institucional para todo o ecossistema.

| Tema | Condição aplicável aos novos dados |
|---|---|
| Finalidade | Monitoramento técnico, análise de sinais, investigação de oximetria e integração ao jogo; não diagnóstico automatizado. |
| Minimização | Justificar retenção de RED/IR e metadados conforme finalidade de pesquisa/rastreabilidade; utilizar resumos quando suficientes. |
| Base legal | Definir a hipótese aplicável ao tratamento de dados pessoais sensíveis e consentimento quando cabível; não inferir autorização apenas da existência do cadastro. |
| Retenção e eliminação | Definir prazos e hipóteses de conservação para séries, arquivos locais, pendências, logs e cópias; prazos não foram fornecidos. |
| Direitos dos titulares | Encaminhar solicitações ao responsável institucional; não presumir que a função legada de exclusão seja suficiente. |
| Crianças e adolescentes | Avaliar melhor interesse e condições legais aplicáveis ao público da pesquisa. |
| Responsabilidades | Identificar controlador, operador e responsáveis pela segurança e atendimento; definição institucional não demonstrada. |
| Incidentes | Encaminhar eventos que possam afetar os novos dados aos responsáveis pela resposta e comunicação conforme legislação aplicável. |
| Transferência internacional | Verificar a localização efetiva do processamento e armazenamento remotos, contratos e mecanismos aplicáveis; não inferir região do Atlas pelo endereço da aplicação. |
| Evidências públicas | Usar dados de teste ou efetivamente anonimizados; não divulgar credenciais ou registros pessoais identificáveis. |

### 6.1.5 Condições de segurança da extensão e limites do escopo

| Item | Estado / encaminhamento |
|---|---|
| Validação de contrato, isolamento por conta nas consultas, idempotência e limites de payload | Controles observados na implementação backend; testes documentados com mocks. |
| Comunicação HTTPS e separação entre dispositivo, jogo, API e banco | Arquitetura empregada; envio Unity das novas séries ainda em branch. |
| Elegibilidade técnica, SpO₂ DEMO e HOLD visual | Controles experimentais de uso das estimativas; não equivalem a segurança clínica ou cibersegurança integral. |
| Autorização dos novos registros | Confirmar associação e acesso por paciente/solicitante, em coordenação com a infraestrutura de identidade legada. |
| Eliminação das novas séries e cópias | Dependência não atendida integralmente; requer procedimento autorizado e verificação das referências e pendências. |
| Proteção local e logs da melhoria | Restringir acesso, minimizar dados identificáveis e definir retenção; garantias não demonstradas integralmente. |
| Governança e configuração efetiva dos serviços | Dependências institucionais; não constituem entrega de refatoração global do I Blue It. |

A revisão não amplia o escopo para correção de senhas, login, cadastro, papéis, exportações ou exclusão de categorias exclusivamente legadas. Entretanto, dependências de autorização, confidencialidade e eliminação que afetam diretamente os novos sinais não podem ser consideradas satisfeitas apenas porque pertencem à base existente. Devem ser registradas como condições de integração segura, especialmente antes de tratamento de dados reais.

**Rastreabilidade:** RF13, RF16, RF21–24, RF26, RF35–39, RNF03, RNF06–07, RNF12–15, RNF22–25, RN09–10, RN13–15, RN18, RN20–23; diagramas D04, D05, D07, D08 e D09; arquitetura e contratos do capítulo 5. As medidas não demonstradas não são declaradas concluídas.

**Fontes e limites:** [Playbook — modelo de RFC](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/documentation/RFC/modelo-de-RFC.md), LGPD, OWASP Top 10:2025, código e documentação dos Marcos 03/04, [PR Unity #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14) e [limitações do sistema](../LIMITACOES.md). A análise foi estática e documental; não houve teste de invasão, inspeção privada do Azure/Atlas, acesso a dados pessoais reais ou verificação de exclusão efetiva. Não se declara conformidade jurídica integral.

---

# 7. Planejamento do Projeto

**Estado em 02/12/2026 (quarta-feira): desenvolvimento da melhoria encerrado**, conforme informação do responsável. A revisão da RFC e a organização das evidências constituem consolidação documental, não novo ciclo de implementação. O encerramento não equivale ao atendimento integral das metas históricas, merge de todas as branches, validação clínica ou aceite acadêmico. O escopo permanece a melhoria PITACO 3.0, sem refatoração global do I Blue It.

### Cronograma original — linha de base v1.5

O cronograma foi organizado em marcos de desenvolvimento, priorizando primeiro a preparação do ambiente e a prova de conceito do módulo SpO2, depois a integração com o jogo, backend, banco de dados, dashboard e, por fim, a etapa de testes, ajustes e documentação.

| Marco | Descrição | Prazo originalmente previsto |
|---|---|---|
| M1 | Setup do ambiente de desenvolvimento, análise do código existente do I Blue It, definição dos pontos de integração com o PITACO, Unity, backend, banco de dados e dashboard. | 27/07/2026 (segunda-feira) a 07/08/2026 (sexta-feira) |
| M2 | Prova de conceito da leitura do sensor SpO2 integrado ao PITACO ampliado, incluindo captura inicial de saturação sanguínea, validação de contato e testes com dados simulados. | 10/08/2026 (segunda-feira) a 21/08/2026 (sexta-feira) |
| M3 | Integração inicial entre o módulo SpO2 e o jogo I Blue It, permitindo que o Unity receba dados fisiológicos em tempo de execução sem comprometer a captura respiratória já existente. | 24/08/2026 (segunda-feira) a 04/09/2026 (sexta-feira) |
| M4 | Implementação da validação, filtragem e tratamento dos sinais fisiológicos, incluindo identificação de leituras inválidas, perda de sinal, mau posicionamento do sensor e inconsistências nos dados. | 07/09/2026 (segunda-feira) a 18/09/2026 (sexta-feira) |
| M5 | Implementação das regras de monitoramento fisiológico, alertas de segurança, recomendação de pausa e interrupção automática da sessão em casos críticos de SpO2. | 21/09/2026 (segunda-feira) a 02/10/2026 (sexta-feira) |
| M6 | Atualização do backend, API e modelo de dados para registrar SpO2, eventos de alerta, pausas, interrupções e associação desses dados à sessão terapêutica. | 05/10/2026 (segunda-feira) a 16/10/2026 (sexta-feira) |
| M7 | Integração dos dados fisiológicos ao módulo DeepDDA, permitindo que a IA utilize SpO2 como parâmetro adicional no ajuste dinâmico de dificuldade e nas decisões de segurança. | 19/10/2026 (segunda-feira) a 30/10/2026 (sexta-feira) |
| M8 | Atualização do dashboard clínico Health InfoCharts para exibir dados de saturação sanguínea, eventos de pausa/interrupção, resumo fisiológico da sessão e histórico dos novos registros. | 02/11/2026 (segunda-feira) a 13/11/2026 (sexta-feira) |
| M9 | Consolidação do MVP funcional da melhoria, integrando PITACO ampliado, módulo SpO2, jogo, backend, banco de dados, dashboard e registros de eventos da sessão. | 16/11/2026 (segunda-feira) a 20/11/2026 (sexta-feira) |
| M10 | Testes funcionais, testes de integração, testes com dados simulados, verificação dos requisitos funcionais e não funcionais, correções e ajustes finais. | 23/11/2026 (segunda-feira) a 04/12/2026 (sexta-feira) |
| M11 | Finalização da documentação técnica, revisão do RFC, organização dos resultados, preparação da apresentação e entrega final da melhoria. | 07/12/2026 (segunda-feira) a 11/12/2026 (sexta-feira) |

O cronograma acima é a **linha de base histórica da v1.5**. As descrições e os períodos originais foram preservados, acrescentando-se apenas os dias da semana. O [modelo oficial de RFC do Playbook](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/documentation/RFC/modelo-de-RFC.md#7-planejamento-do-projeto) estabelece 30/11/2026 (segunda-feira) como prazo final de Portfólio. M10 e M11 ultrapassam esse limite; essa divergência histórica não constitui prorrogação autorizada.

| Calendário institucional | Prazo oficial |
|---|---|
| Portfólio — 8º período | 30/11/2026 (segunda-feira) |
| PAC Extensionista VIII | 30/11/2026 (segunda-feira) |
| PAC Extensionista VII — NP3/RFC | 04/12/2026 (sexta-feira) |
| PAC Extensionista VII — pareceres dos avaliadores | 11/12/2026 (sexta-feira) |

Os calendários são independentes. Fontes: [Portfólio](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/Portfolio.md), [PAC VII](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/PAC%20Extensionista%20VII.md), [PAC VIII](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/PAC%20Extensionista%20VIII.md) e [calendário](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/calendario.md).

## 7.1 Entregas Esperadas por Etapa

As expectativas originais são preservadas e confrontadas com o resultado da versão encerrada. Atendimento parcial ou experimental caracteriza limites da entrega, não desenvolvimento ainda em andamento.

| Etapa | Entrega esperada originalmente | Entrega efetiva | Atendimento / limite |
|---|---|---|---|
| Setup e estudo do sistema | Ambiente configurado e pontos de integração identificados | Ambiente, estudo do ecossistema e pontos de integração identificados. | Realizado; data exata não confirmada. |
| Prova de conceito do SpO2 | Leitura inicial do sensor validada com dados reais ou simulados | Aquisição RED/IR, protótipos ESP32/MAX30102 e estudo Arduino Uno. | Experimental; sem calibração fisiológica de SpO₂. |
| Integração com o jogo | Unity recebendo dados fisiológicos durante a sessão | USB/JSONL, recepção e processamento Unity. | Implementado; regressão integral de cenas não demonstrada. |
| Monitoramento fisiológico | Regras de alerta, pausa e interrupção implementadas | Contato, G1, elegibilidade, controle temporal, HUD e regras experimentais. | Parcial quanto ao objetivo clínico original. |
| Persistência dos dados | Banco de dados e backend preparados para armazenar os novos registros | Quatro séries, contratos, idempotência, API e vínculo por execução. | Backend consolidado; gravação Unity na PR #14; eventos clínicos não demonstrados. |
| Integração com DeepDDA | IA considerando SpO2 e biossinais no ajuste da sessão | Bridge/Mixer, regras e recompensas experimentais, ONNX legado. | Parcial; sem novas observações ONNX ou validação clínica. |
| Dashboard clínico | Dados de saturação sanguínea e eventos de segurança visíveis ao terapeuta | Resultados e Comparativos, filtros e quatro modalidades. | Frontend consolidado; demais mockups clínicos não demonstrados. |
| MVP funcional | Fluxo completo da melhoria operando de forma integrada | Fluxo Unity → API → Atlas demonstrado e visualização funcional relatada. | MVP experimental; PR #14 em draft, não release integrada em main. |
| Testes e ajustes | Requisitos verificados e falhas corrigidas | Testes host/API/frontend, ensaios de bancada, CI/CD e análise estática documentados. | Testes no escopo registrado; verificação integral dos requisitos não demonstrada. |
| Entrega final | Documentação, apresentação e versão final da proposta concluídas | Documentação central e revisão da RFC v1.6. | Desenvolvimento encerrado; consolidação documental em curso; aceite acadêmico não verificado. |

## 7.2 Atendimento dos marcos originalmente previstos

| Marco | Resultado da execução | Evidência temporal e limite |
|---|---|---|
| M1 | Setup, estudo e pontos de integração realizados. | Repositórios e protótipos documentados; datas exatas de início e conclusão não confirmadas. |
| M2 | Aquisição física PPG e estudos de hardware realizados. | Estudos ESP32/MAX30102 e Arduino Uno; sem data exata de conclusão ou SpO₂ calibrada demonstrada. |
| M3 | Integração USB/serial Unity consolidada. | PR Unity #4 em 09/11/2026 (segunda-feira), PR #5 em 13/11/2026 (sexta-feira). |
| M4 | G1, contato, filas e validade temporal implementados experimentalmente. | Consolidação em 22/11/2026 (domingo); G2–G4 e validação fisiológica não concluídos. |
| M5 | Monitoramento técnico, HUD e regras experimentais de adaptação/pausa. | Marco 03 em 22/11/2026 (domingo); alertas e intervenção clínica não demonstrados. |
| M6 | Backend ampliado, quatro séries e vínculo por execução. | PRs #2–3 em 23/11/2026 (segunda-feira, UTC); eventos clínicos não persistidos integralmente. |
| M7 | Bridge/Mixer e regras/recompensas experimentais. | PR Unity #13 em 22/11/2026 (domingo); ONNX preservado, sem novo treinamento demonstrado. |
| M8 | Resultados e Comparativos ampliados e publicados. | PRs frontend #4–7 em 23/11/2026 (segunda-feira); atendimento parcial dos mockups originais. |
| M9 | MVP de engenharia demonstrado, com quatro séries persistidas e visualização funcional relatada. | Registro de 23/11/2026 (segunda-feira, UTC), posterior ao prazo original de 20/11; PR #14 em draft. |
| M10 | Testes e ajustes de engenharia realizados no escopo documentado. | Ensaios Marcos 03/04, testes automatizados e análise estática; não se comprova verificação integral dos RF, RNF ou KPIs. |
| M11 | Desenvolvimento encerrado; documentação técnica produzida e revisão da RFC em curso. | PR #31 aberto em 01/12/2026 (terça-feira), após o prazo de Portfólio; apresentação e aceite acadêmico não verificados. |

Datas de merge e registro de ensaio são marcos de consolidação, não datas presumidas de início ou término de todas as tarefas. Não se calcula atraso exato sem evidência de conclusão. Registros UTC são identificados como tais: o merge do PR backend #2 ocorreu em 23/11 UTC, ainda na noite de 22/11 no horário de Brasília.

## 7.3 Marcos técnicos efetivamente executados

A numeração M1–M11 pertence à proposta acadêmica. A numeração 0–4 abaixo pertence às iterações técnicas registradas nos repositórios, sem renumerar retroativamente o planejamento.

| Marco técnico | Contribuição | Consolidação / evidência |
|---|---|---|
| Pesquisa e prototipação | Estudos PPG, ESP32, Arduino Uno, SQI hierárquico, 18 testes host e fault injection relatados na linha de estudo. | [Status SQI](../../sqi-test-before-implementatiosn/spo2-wrist-sensor/docs/IMPLEMENTATION_STATUS.md), [estudo Arduino](../../sqi-test-before-implementatiosn/spo2-wrist-sensor-arduino/README.md); datas exatas não confirmadas. |
| Marco 0 | Descoberta serial, USB, respiração e telemetria. | [Unity PR #4](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/4), 09/11/2026 (segunda-feira). |
| Marcos 0.5, 1 e 1.5 | BPM por autocorrelação IR, SpO₂ DEMO, contato, G1 e HUD inicial. | [Unity PR #5](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/5), 13/11/2026 (sexta-feira). |
| Marco 2 | Bridge, elegibilidade, Mixer e regras/recompensas experimentais. | [Consolidação Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md), 22/11/2026 (domingo). |
| Marco 3 — firmware | Aquisição PPG e consolidação experimental dos limiares RED/IR do G1. | [Marco 03 firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/marcos/MARCO_03_FECHAMENTO_PPG_SQI_2026-11-22.md), 22/11/2026 (domingo); binário físico do ensaio não identificado conclusivamente. |
| Marco 3 — Unity | Diagnósticos, fila, relógio monotônico, frescor, HUD de 60 s e proteção DEMO. | [Unity PR #13](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/13), merge em 22/11/2026 (domingo). |
| Marco 4 — backend | Quatro séries, contrato, idempotência, histórico, consultas e resumos. | [PR #2](https://github.com/PHV00/PITACO3.0-iblueit-server-side/pull/2), [PR #3](https://github.com/PHV00/PITACO3.0-iblueit-server-side/pull/3), [encerramento](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md), 23/11/2026 (segunda-feira, UTC). |
| Marco 4 — frontend | Resultados, Comparativos, filtros, referências, gráficos e desempenho. | [PR #4](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/pull/4), [PR #5](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/pull/5), [PR #6](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/pull/6), [PR #7](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/pull/7), [encerramento](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md), 23/11/2026 (segunda-feira). |
| Marco 4 — Unity | Gravação local e envio por execução, quatro séries, identidade de reenvio. | [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), aberta em 23/11/2026 (segunda-feira, UTC), ainda draft em 02/12/2026 (quarta-feira). Código em branch, não incorporado à main. |
| Consolidação documental | Arquitetura, contribuições, evidências, conformidade IoT e revisão RFC. | [Evidências](../EVIDENCIAS.md), [Contribuições](../CONTRIBUICOES.md), [PR #31](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal/pull/31), aberto em 01/12/2026 (terça-feira). |

### Linha do tempo da consolidação

```mermaid
flowchart TD
    M0["09/11/2026 — Marco 0: USB e telemetria Unity"]
    M1["13/11/2026 — Marco 1.5: PPG, G1 e HUD"]
    M23["22/11/2026 — Marcos 2 e 3: Mixer, firmware e processamento"]
    M4["23/11/2026 — Marco 4: API, web e ensaio de persistência<br/>PR Unity 14 aberta em UTC"]
    P["30/11/2026 — Prazo oficial de Portfólio"]
    R["01/12/2026 — PR de revisão documental da RFC"]
    E["02/12/2026 — Registro do encerramento do desenvolvimento"]
    M0 --> M1 --> M23 --> M4 --> P --> R --> E
```

A linha do tempo representa eventos documentados, não um novo cronograma. O registro de encerramento em 02/12 corresponde à informação prestada pelo responsável nesta revisão, não necessariamente à data do último commit funcional.

## 7.4 Consolidação da entrega e rastreabilidade

As principais entregas técnicas foram documentadas antes de 30/11/2026 (segunda-feira), enquanto a revisão da RFC ocorre em dezembro. A versão encerrada compreende aquisição PPG, qualificação inicial, processamento Unity, HUD, integração experimental de adaptação, API, persistência e visualização. Isso não comprova cumprimento de todas as exigências acadêmicas ou release integrada de todos os componentes.

| Frente | Evidência | Limite |
|---|---|---|
| Firmware e SQI | [Arquitetura](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/ARCHITECTURE.md), [Marco 03](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/marcos/MARCO_03_FECHAMENTO_PPG_SQI_2026-11-22.md) | Integridade de bancada, não calibração clínica. |
| Unity e IA | [Marco 03](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md) | Processamento e adaptação experimental, não validação integral. |
| Persistência | [Marco 04 backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md), [PR Unity #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14) | Ensaio HTTP 201 documentado, quatro séries; integração Unity em branch. |
| Visualização | [Marco 04 frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md) | Funcionamento das duas telas relatado; não teste autenticado automatizado de todas as jornadas. |
| Engenharia | [CI/CD backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/actions/runs/45204560332), [CI/CD frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/actions/runs/45227836897), [análise estática firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/STATIC_ANALYSIS.md) | Resultados históricos no escopo documentado. |
| Documentação | [Arquitetura](../ARQUITETURA.md), [Execução](../EXECUCAO.md), [Conformidade IoT](../CONFORMIDADE_IOT.md), [Evidências](../EVIDENCIAS.md) | Referências de engenharia; revisão documental na PR #31. |

Os indicadores e relatórios permanecem no capítulo 1 e nos documentos de evidência; não são repetidos nesta seção. A documentação de observabilidade apresenta o percurso real dos dados por camada, separadamente dos relatos de testes.

### Encerramento e continuidade

- **Desenvolvimento:** encerrado conforme declaração do responsável. Este capítulo não define nova etapa de implementação.
- **Consolidação documental:** revisão da RFC, organização das evidências, substituição dos wireframes provisórios por capturas reais (concluída) e revisão humana do PR (pendente).
- **Versionamento:** firmware, Unity Marco 03, backend e frontend possuem entregas consolidadas documentadas; PR Unity #14 permanece draft. Não se presume merge, release formal ou aceite institucional.
- **Limitações da entrega e continuidade eventual da pesquisa:** calibração de SpO₂, avaliação ampliada do SQI, validação clínica de alertas/pausas, evolução e rastreabilidade do DeepDDA e condições de integração segura dos novos dados. São metas não atingidas ou condições de uso futuro, registradas nos capítulos 1–6 e em [Limitações](../LIMITACOES.md), não tarefas de um cronograma de desenvolvimento reaberto. Refatorações exclusivamente legadas permanecem fora do escopo.

**Critério de fechamento:** conservar os compromissos originais, reconhecer o trabalho efetivamente entregue e explicitar os limites da versão encerrada. Não foram verificados a prova de autoria, as orientações, o aceite institucional ou a conclusão de todas as exigências acadêmicas nesta revisão.

---

# 8. Referências

## 8.1 Fundamentação histórica e repositórios de origem

- [1] SANTOS, Adam Mews dos; GRIMES, Renato Hartmann; HOUNSELL, Marcelo da Silva; NOVELETTO, Fabrício; SOARES, Antônio Vinícius; SILVA, Helton Eckermann da. I Blue It: Um Jogo Sério para auxiliar na Reabilitação Respiratória. SBGames, 2018.
- [2] DIAS, Claudinei. Flow Psicofisiológico em Jogos Digitais: Inteligência Artificial em Jogos Sérios Multimodais para Reabilitação Respiratória. Tese de Doutorado, UDESC, 2024.
- [3] GRIMES, Renato Hartmann. **Sistema Biomédico com Jogo Sério e Dispositivo Especial para Reabilitação Respiratória**. Dissertação de Mestrado, Universidade do Estado de Santa Catarina, Joinville, 2018.

- [4] DIAS, Claudinei; ROMAGNO, Amilto; HOUNSELL, Marcelo da Silva; SOMA, Rodrigo Yuji Seto; TONDORF, Diego Fellipe; LEAL, André Bittencourt; ENGLEITNER, Matheus. **Uso da Inteligência Artificial em Jogos Digitais aplicados à Reabilitação Respiratória: um mapeamento sistemático da literatura**. SBGames, 2020.

- [5] NERY, Jhonatan Thallisson Cabral; HENRIQUE, Yuri Andreas May; HOUNSELL, Marcelo da Silva. **123-SGR: Uma Arquitetura para Jogos Sérios Multimodais para Reabilitação**. SBGames, 2020.

- [6] UDESC-LARVA. **iblueit-health-InfoCharts**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/iblueit-health-InfoCharts. Acesso em: 7 jun. 2026.

- [7] UDESC-LARVA. **iblueit-multimodal**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/iblueit-multimodal. Acesso em: 7 jun. 2026.

- [8] UDESC-LARVA. **iblueit-psychophysiological-flow**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/iblueit-psychophysiological-flow. Acesso em: 7 jun. 2026.

- [9] UDESC-LARVA. **BlueApiFunctions**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/BlueApiFunctions. Acesso em: 7 jun. 2026.

- [10] UDESC-LARVA. **BlueApiFront**. GitHub, [s.d.]. Disponível em: https://github.com/UDESC-LARVA/BlueApiFront. Acesso em: 7 jun. 2026.

## 8.2 Fontes do benchmark

- [11] HCILAB. **BubbleBreather: breathing exercise games for pneumonia recovery**. GitHub.   Disponível em: https://github.com/hcilab/BubbleBreather

- [12] CAMBRIDGE JUDGE BUSINESS SCHOOL. **PlayPhysio venture profile**.   Disponível em: https://www.jbs.cam.ac.uk/ventures/playphysio/

- [13] PLAYPHYSIO. **PlayPhysio official website**.   Disponível em: https://play.physio/

- [14] ACCELERATED CARE PLUS. **ACPlus Respiratory Assessment**.   Disponível em: https://acplus.com/acplus-respiratory-assessment-lp/

- [15] ACCELERATED CARE PLUS. **OmniFlow: respiratory therapy technology**.   Disponível em: https://acplus.com/technology/omniflow/

- [16] ACCELERATED CARE PLUS. **OmniFlow in action: restoring speech, confidence and connection**.   Disponível em: https://acplus.com/blog/success-stories/omniflow-in-action-restoring-speech-confidence-and-connection/

- [17] Protótipo visual da melhoria. Figma. Disponível em: https://www.figma.com/design/38AvtwGYmDuDnZylhIduTf/Melhoria-Iblueit?m=auto&t=n2BUf4xlO5QlKDo9-1.

## 8.3 Fundamentação científica do PPG e SQI

A seleção abaixo decorre do [inventário científico e técnico do estudo SQI](../../sqi-test-before-implementatiosn/spo2-wrist-sensor/docs/REFERENCES.md). As referências relativas a G2–G4 sustentam a arquitetura investigada, não a alegação de implementação integral desses gates. Os limiares atuais dependem da montagem e da escala RAW; a literatura não valida automaticamente a estimativa DEMO.

- [18] REDDY; MANIKANDAN; MURTY. On-Device Integrated PPG Quality Assessment and Sensor Disconnection/Saturation Detection System for IoT Health Monitoring. Referência para qualificação embarcada e rejeição precoce. [Registro bibliográfico](https://www.researchgate.net/publication/339006760_On-Device_Integrated_PPG_Quality_Assessment_and_Sensor_DisconnectionSaturation_Detection_System_for_IoT_Health_Monitoring).
- [19] VADREVU, S.; MANIKANDAN, M. S. Real-Time PPG Signal Quality Assessment System for Improving Battery Life and False Alarms. IEEE Transactions on Circuits and Systems II: Express Briefs, 2019. [Registro institucional](https://www.amrita.edu/publication/real-time-ppg-signal-quality-assessment-system-for-improving-battery-life-and-false-alarms/).
- [20] FISCHER, C.; DOMER, B.; WIBMER, T.; PENZEL, T. An Algorithm for Real-Time Pulse Waveform Segmentation and Artifact Detection in Photoplethysmograms. [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/7384413/).
- [21] SUKOR, J. Abdul; REDMOND, S. J.; LOVELL, N. H. Signal quality measures for pulse oximetry through waveform morphology analysis. Physiological Measurement, 2011. DOI: [10.1088/0967-3334/32/3/008](https://doi.org/10.1088/0967-3334/32/3/008).
- [22] KARLEN, W.; KOBAYASHI, K.; ANSERMINO, J. M.; DUMONT, G. A. Photoplethysmogram signal quality estimation using repeated Gaussian filters and cross-correlation. Physiological Measurement, 2012. DOI: [10.1088/0967-3334/33/10/1617](https://doi.org/10.1088/0967-3334/33/10/1617).
- [23] ORPHANIDOU et al. Signal-quality indices for the electrocardiogram and photoplethysmogram. Referência de plausibilidade temporal e qualidade binária, conforme [inventário do SQI](../../sqi-test-before-implementatiosn/spo2-wrist-sensor/docs/REFERENCES.md).
- [24] ELGENDI, M. Optimal Signal Quality Index for Photoplethysmogram Signals. Referência de métricas estatísticas alternativas, conforme [inventário do SQI](../../sqi-test-before-implementatiosn/spo2-wrist-sensor/docs/REFERENCES.md).
- [25] [Referências técnicas e científicas do SQI](../../sqi-test-before-implementatiosn/spo2-wrist-sensor/docs/REFERENCES.md). Inventário versionado com aplicações por gate e limitações de parametrização.

## 8.4 Documentação técnica, normas e ferramentas

Referências complementares da stack descrita no capítulo 5 e das preocupações de segurança do capítulo 6. Os documentos dos repositórios e seus manifests são a fonte de verdade para as versões efetivamente utilizadas; os links de documentação dos fabricantes e ferramentas são referências de consulta, não comprovantes de uso de todas as funcionalidades.

| ID | Fonte | Aplicação |
|---|---|---|
| [26] | [Analog Devices — MAX30102](https://www.analog.com/en/products/max30102.html) e [MAX30105](https://www.analog.com/en/products/max30105.html) | Características dos sensores estudado e canônico. |
| [27] | [Espressif — Arduino Core ESP32](https://docs.espressif.com/projects/arduino-esp32/en/latest/) e [Arduino CLI](https://arduino.github.io/arduino-cli/) | Firmware e compilação. |
| [28] | [SparkFun MAX3010x Sensor Library](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library) | Driver óptico; versão local no firmware. |
| [29] | [Unity Manual](https://docs.unity3d.com/Manual/index.html), [ML-Agents](https://github.com/Unity-Technologies/ml-agents), [ONNX](https://onnx.ai/) | Jogo e inferência legada. |
| [30] | [Azure Functions](https://learn.microsoft.com/azure/azure-functions/), [Node.js](https://nodejs.org/en/docs) e [Azure App Service](https://learn.microsoft.com/azure/app-service/) | API, runtime e hospedagem. |
| [31] | [MongoDB](https://www.mongodb.com/docs/) e [Mongoose](https://mongoosejs.com/docs/) | Modelo documental e persistência. |
| [32] | [React](https://react.dev/), [Material UI](https://mui.com/material-ui/), [Recharts](https://recharts.org/) e [Axios](https://axios-http.com/docs/intro) | Aplicação web e gráficos. |
| [33] | [GitHub Actions](https://docs.github.com/actions), [Cppcheck](https://cppcheck.sourceforge.io/), [Clang-Tidy](https://clang.llvm.org/extra/clang-tidy/) e [SonarQube Cloud](https://docs.sonarsource.com/sonarqube-cloud/) | Automação e análise estática. |
| [34] | [OWASP Top 10:2025](https://owasp.org/Top10/2025/) | Referencial de segurança. |
| [35] | BRASIL. [Lei nº 13.709/2018 — LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm). | Proteção de dados pessoais e sensíveis. |
| [36] | [The Portfolio Playbook — modelo de RFC](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/documentation/RFC/modelo-de-RFC.md), [diretrizes de avaliação](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/documentation/diretrizes-avaliacao-professores.md) e [linha IoT](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/directions/portfolio-directions-iot.md). | Critérios acadêmicos. |
| [37] | [Mermaid](https://mermaid.js.org/) e [C4 Model](https://c4model.com/) | Representação editável dos diagramas. |

## 8.5 Repositórios da contribuição e evidências de implementação

| ID | Repositório | Evidência principal |
|---|---|---|
| [38] | [Documentação central](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal) | [Arquitetura](../ARQUITETURA.md), [contribuições](../CONTRIBUICOES.md), [evidências](../EVIDENCIAS.md). |
| [39] | [Firmware PITACO](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE) | [Marco 03](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/marcos/MARCO_03_FECHAMENTO_PPG_SQI_2026-11-22.md), [análise estática](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/STATIC_ANALYSIS.md). |
| [40] | [Unity / Flow Psicofisiológico](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow) | [Marco 03](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/13), [persistência PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14). |
| [41] | [Backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side) | [Marco 04](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md). |
| [42] | [Health InfoCharts](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts) | [Marco 04](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md). |

Referências [1]–[17] preservam a numeração histórica. O inventário bibliográfico do SQI complementa as fontes [18]–[25]; os metadados de [23] e [24] permanecem resumidos no inventário de origem e podem ser normalizados em revisão bibliográfica posterior. Não se afirma validação dos links históricos de terceiros ou leitura integral de todos os artigos nesta revisão.

---

# 9. Apêndices

Índice complementar de artefatos e evidências da melhoria, organizado para consulta sem reproduzir relatórios extensos. As referências originais do benchmark [11]–[16] foram consolidadas no capítulo 8; o protótipo [17] continua acessível abaixo.

## Apêndice A — Protótipo e interfaces

- [Figma — protótipo original da melhoria](https://www.figma.com/design/38AvtwGYmDuDnZylhIduTf/Melhoria-Iblueit?m=auto&t=n2BUf4xlO5QlKDo9-1) [17].
- [Mockups e interfaces — capítulo 4](#4-mockups-e-experiência-do-usuário-ux).
- Wireframes conceituais históricos: [Resultados](wireframes/resultados-conceitual.svg), [Comparativos](wireframes/comparativos-conceitual.svg) e [HUD Unity](wireframes/hud-unity-conceitual.svg).

As 14 capturas reais de interface estão publicadas nas seções 4.1, 4.2.3 e 4.2.4. Os três SVG permanecem identificados como conceituais, não evidências de execução. As cinco evidências de hardware e diagnóstico estão no capítulo 5 e nos apêndices B e F. Os registros foram autorizados pelo responsável; não se pressupõe validação clínica.

## Apêndice B — Hardware e prototipação

- [Arquitetura do firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/ARCHITECTURE.md) e [documentação de firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/tree/main/docs/firmware).
- [Estudo Arduino Uno/MAX30102](../../sqi-test-before-implementatiosn/spo2-wrist-sensor-arduino/README.md).
- [Pesquisa SQI — status de implementação](../../sqi-test-before-implementatiosn/spo2-wrist-sensor/docs/IMPLEMENTATION_STATUS.md).

A variante física e o binário efetivamente usados devem ser identificados nas evidências correspondentes; não se presume que MAX30102 e MAX30105 sejam intercambiáveis sem verificação.

### Registro fotográfico da montagem

<p align="center"><img src="capturas/hardware/pitaco-detalhe-cabeamento.webp" alt="Detalhe da fixação e do cabeamento do módulo óptico" width="420"></p>

*Figura — Detalhe da fixação do módulo e do cabeamento integrado à estrutura do PITACO.*

<p align="center"><img src="capturas/hardware/pitaco-sensor-perspectiva.webp" alt="Vista em perspectiva do pegador com placa óptica visível" width="420"></p>

*Figura — Vista em perspectiva do protótipo, com a placa do sensor visível na região de contato do pegador.*

<p align="center"><img src="capturas/hardware/pitaco-pegador-vista-oposta.webp" alt="Vista oposta do pegador acoplado à estrutura respiratória" width="420"></p>

*Figura — Vista oposta do pegador, destacando seu acoplamento à estrutura respiratória.*

Fotografias fornecidas pelo responsável e preservadas sem retoques. A [vista geral](#aquisição-respiratória-e-óptica--pitaco) consta no capítulo 5. As fotografias são evidências da montagem experimental, não substituem esquemático elétrico ou testes de desempenho físico.

## Apêndice C — Testes e resultados de engenharia

- [Matriz de evidências](../EVIDENCIAS.md).
- [Validação funcional G1](../../sqi-test-before-implementatiosn/spo2-wrist-sensor/docs/sqi/G1_VALIDATION_REPORT.md).
- [Consolidação Marco 03 Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md).
- Encerramentos Marco 04 [backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md) e [frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/MARCO_04_ENCERRAMENTO.md).

Ensaios de bancada e testes de contrato não equivalem à calibração fisiológica ou validação clínica.

## Apêndice D — Integração e arquitetura

- [Arquitetura](../ARQUITETURA.md), [integrações](../INTEGRACOES.md), [execução](../EXECUCAO.md) e [limitações](../LIMITACOES.md).
- [PR Unity #14 — gravação das séries](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14), em draft na data de revisão.
- [Contratos e modelos de dados — capítulo 5](#5-arquitetura-do-sistema).

## Apêndice E — Engenharia e conformidade IoT

- [Matriz de conformidade IoT](../CONFORMIDADE_IOT.md).
- [Análise estática firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/STATIC_ANALYSIS.md).
- Escopos Sonar [backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/SONAR_SCOPE_PORTFOLIO.md) e [frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/blob/main/docs/SONAR_SCOPE_PORTFOLIO.md).
- Deploys documentados [backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/actions/runs/45204560332) e [frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/actions/runs/45227836897).

Resultados históricos não comprovam aprovação do Quality Gate mais recente.

## Apêndice F — Observabilidade

- [Marco 03 firmware](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/docs/marcos/MARCO_03_FECHAMENTO_PPG_SQI_2026-11-22.md), [Marco 03 Unity](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md) e [Marco 04 API](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md) contêm registros técnicos.
- A documentação complementar de observabilidade deve apresentar exemplos reais do fluxo de dados por camada (PITACO, Unity, backend e aplicação web, conforme evidências disponíveis), sem reproduzir o relatório de testes e sem expor dados pessoais ou segredos. Não se presume correlação integral entre registros ainda não demonstrada.

### Monitor auxiliar de diagnóstico — evidência visual

![Monitor auxiliar Python com telemetria PPG, qualidade G1 e estimativas experimentais](capturas/diagnostico/monitor-python.webp)

*Figura — Captura real do monitor Python independente, em conexão USB, apresentando curvas RED/IR, BPM auxiliar do firmware, BPM experimental Python e SpO₂ experimental não calibrada.*

Na captura, o painel informa contato presente, G1 PASS (motivo 0), 2.907 amostras recebidas, taxa de 24,7 Hz, zero perdas de sequência, duplicações e JSON inválidos, 22 janelas G1 (19 aprovadas e 3 reprovadas) e 2.319 amostras de pressão. Os contadores representam aquele registro específico de bancada; não são métricas globais da versão entregue. A nomenclatura PITACO 2.4 é preservada na captura original e corresponde à identificação histórica da interface. O monitor é ferramenta auxiliar independente, não intermediário obrigatório do jogo.

A captura demonstra observabilidade local do dispositivo, mas não substitui os exemplos reais de logs e a rastreabilidade entre firmware, Unity, API e aplicação web.

## Apêndice G — Repositórios, autoria e histórico

- [Contribuições e limites de autoria](../CONTRIBUICOES.md).
- [Índice da documentação](../README.md) e repositórios [38]–[42].
- [RFC v1.5 original](RFC_v1.5_original.md) e [auditoria preliminar](AUDITORIA_RFC_v1.5_v1.6.md).

## Apêndice H — Evidência específica de demanda

Reservado para registro institucional do vínculo de iniciação científica e/ou confirmação da demanda específica da melhoria pelo LARVA, quando fornecido e autorizado para publicação. Não foi localizado nesta auditoria um documento formal que comprove esses fatos. A fundamentação de demanda histórica encontra-se na seção 1.2.

---

# 10. Parecer do Comitê de Avaliação

(A ser preenchido pelos três professores avaliadores)

Cada avaliador atribui **uma nota única de 0 a 10, em intervalos de 0,5**, e assina.

| Faixa | Situação |
|---|---|
| **7,0 a 10** | ✅ Aprovada |
| **6,0 a 6,5** | ⚠️ Aprovada **com correções obrigatórias** — sem elas a proposta cai abaixo de 6,0 e reprova |
| **Abaixo de 6,0** | ❌ Reprovada — exige reapresentação |

Escala completa e critérios em [Recomendações para Avaliação das Propostas de Portfólio](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook/blob/main/documentation/diretrizes-avaliacao-professores.md).

---

## Avaliador 1

| Campo | Preenchimento |
|---|---|
| **Nome** | |
| **Nota** (0 a 10, passo 0,5) | |
| **Situação** | [ ] Aprovada   [ ] Aprovada com correções   [ ] Reprovada |
| **Data** | DD/MM/AAAA |
| **Assinatura** | |

**Correções obrigatórias** (preencher se a situação exigir):

1.
2.
3.

**Comentários e recomendações:**


---

## Avaliador 2

| Campo | Preenchimento |
|---|---|
| **Nome** | |
| **Nota** (0 a 10, passo 0,5) | |
| **Situação** | [ ] Aprovada   [ ] Aprovada com correções   [ ] Reprovada |
| **Data** | DD/MM/AAAA |
| **Assinatura** | |

**Correções obrigatórias** (preencher se a situação exigir):

1.
2.
3.

**Comentários e recomendações:**


---

## Avaliador 3

| Campo | Preenchimento |
|---|---|
| **Nome** | |
| **Nota** (0 a 10, passo 0,5) | |
| **Situação** | [ ] Aprovada   [ ] Aprovada com correções   [ ] Reprovada |
| **Data** | DD/MM/AAAA |
| **Assinatura** | |

**Correções obrigatórias** (preencher se a situação exigir):

1.
2.
3.

**Comentários e recomendações:**


---

## Consolidação

| Avaliador | Nota | Situação |
|---|---|---|
| Avaliador 1 | | |
| Avaliador 2 | | |
| Avaliador 3 | | |
| **Média final** | | |

**Correções obrigatórias consolidadas** — o aluno deve endereçar todas antes da versão final entregue ao professor da disciplina:

1.
2.
3.

**Data da validação das correções:** DD/MM/AAAA  
**Professor da disciplina:** __________________________
