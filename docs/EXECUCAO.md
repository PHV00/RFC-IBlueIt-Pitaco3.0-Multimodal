# Executar, demonstrar e verificar o sistema

[Portal](../README.md) · [Integrações](INTEGRACOES.md) · [Limitações](../README.md#6-limites-da-entrega-e-próximos-passos)

**Nota:** há um **frontend em Azure** documentado e aprovado em CI/CD. O jogo Unity e o PITACO dependem da estação e do hardware local; não são representados como jogo executado dentro do navegador. A visualização de dados de pacientes pode exigir uma conta/autorização.

## 1. Demonstração web publicada

- [Resultados](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/resultados)
- [Comparativos](https://iblueit-health-infocharts-cqcfckepc9cma7fq.switzerlandnorth-01.azurewebsites.net/plataforma/comparativo)

**Roteiro de verificação com acesso autorizado:**
1. Acessar o site hospedado na Azure e realizar login usando conta de demonstração apropriada, sem inserir credenciais no repositório.
2. Abrir Resultados e selecionar paciente/execução com dados PITACO 3.0 disponíveis.
3. Conferir os gráficos de fluxo, BPM, SpO₂ **DEMO** e PPG RED/IR, observando lacunas e filtros.
4. Abrir Comparativos e conferir as séries/resumos por execução.
5. Registrar data, URL, conta de teste não identificável e resultado. Não capturar dados pessoais em prints públicos.

O responsável confirmou funcionamento e publicação em 03/12/2026; disponibilidade contínua não medida independentemente.

## 2. Firmware PITACO canônico

Fonte: [PITACO_ESP32 / README](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/blob/main/README.md) (repositório público em 03/12/2026).

Pré-requisitos: ambiente de compilação ESP32-C3, bibliotecas/vendor do projeto e montagem conforme a documentação técnica.

~~~bash
arduino-cli compile --fqbn esp32:esp32:esp32c3 frimeware2.4
~~~

O comando verifica compilação, **não grava a placa**. É indispensável registrar porta utilizada, versão/hash do firmware efetivamente gravado, modelo de sensor e montagem para atribuir resultados físicos ao código.

Testes host do firmware:

~~~bash
python -m unittest discover -s test -p "test_*.py" -v
g++ -std=c++11 -Wall -Wextra -Werror test/test_sqi_gate1.cpp -o /tmp/pitaco_g1
/tmp/pitaco_g1
~~~

Os comandos devem ser executados na raiz do repositório PITACO; o exemplo C++ pressupõe ambiente Linux com g++.

## 3. Unity

Fonte: [Unity / README](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/README.md) e [consolidação PITACO 2.4](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/blob/main/docs/marcos/CONSOLIDACAO_PITACO24_UNITY_PPG_DEEPDDA_HUD_2026-11-22.md).

**Procedimento mínimo a preparar com o operador:**
1. Instalar a versão de Unity compatível com o projeto (consultar repositório Unity).
2. Conectar a Unity **diretamente** à porta USB/serial do PITACO; o middleware Python **não precisa ser executado** para usar o jogo.
3. Identificar COM, versão efetiva do firmware e dispositivos conectados; caso o utilitário Python esteja aberto, fechar sua conexão serial antes de iniciar a Unity na mesma COM.
4. Executar a cena de teste e observar contato/G1, janela PPG, BPM, SpO₂ DEMO e HUD.
5. Encerrar aquisição e confirmar limpeza/expiração dos valores.
6. Quando exercitar as regras experimentais de Mixer, usar somente ambiente Editor/Development e registrar que **não é validação de segurança clínica**.

A rota de gravação de sessões PITACO 3.0 em Unity foi desenvolvida em [PR #14](https://github.com/PHV00/PITACO3.0-iblueit-psychophysiological-flow/pull/14); a PR está fechada sem merge. Os logs da main são independentes dessa rota experimental.

## 4. Backend e frontend — verificações de desenvolvimento

No repositório [backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side), o script de testes definido em package.json executa contratos, endpoints e consultas:

~~~bash
npm ci
npm test
~~~

No repositório [frontend](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts), existem os scripts de React test/build; em ambiente CI adequado:

~~~bash
npm ci
CI=true npm test -- --watch=false
npm run build
~~~

Executar conforme as versões de Node e as instruções atuais das respectivas **GitHub Actions**; estes comandos são uma referência para reprodução local, **não** afirmam que o teste foi repetido durante a escrita deste portal.

## 5. Evidência de ponta a ponta

O responsável confirmou o funcionamento da demonstração ponta a ponta. O Marco 04 registra uma sessão de engenharia com resposta HTTP 201 e quatro séries conferidas no Atlas. Para localizar e interpretar os registros de uma etapa, consulte o módulo de observabilidade. [Marco 04 do backend](https://github.com/PHV00/PITACO3.0-iblueit-server-side/blob/main/docs/MARCO_04_ENCERRAMENTO.md) · [Observabilidade](OBSERVABILIDADE.md)

Ao documentar uma captura da demonstração, registre os dados disponíveis.

- identificação de sensor, placa e firmware realmente gravado;
- hash/branch Unity, backend e frontend;
- período e condições da sessão;
- correlação de seq/timestamps e identificador de execução sem dados pessoais;
- status HTTP, identificador interno anonimizado e confirmação de leitura de API;
- captura autorizada do resultado gráfico;
- falhas, perdas e limitação do experimento.

Não publicar raw com identificadores pessoais, segredos ou credenciais.

## 6. Evidência de CI/CD

- [Backend — pipeline com deploy aprovado](https://github.com/PHV00/PITACO3.0-iblueit-server-side/actions/runs/45204560332)
- [Frontend — pipeline com deploy aprovado](https://github.com/PHV00/PITACO3.0-iblueit-health-Infocharts/actions/runs/45227836897)
- [Firmware — workflows PITACO](https://github.com/PHV00/PITACO-V3.0-FRIMEWARE/tree/main/.github/workflows) (repositório público)

Resultados históricos de pipeline são evidência da execução apontada, não garantia de disponibilidade contínua.

[Ver matriz de evidências →](EVIDENCIAS.md)
