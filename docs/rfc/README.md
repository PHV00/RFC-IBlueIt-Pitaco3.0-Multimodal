# RFC e documentação histórica

[Portal do sistema](../../README.md) · [Índice técnico](../README.md)

Esta pasta mantém a proposta acadêmica, sua revisão controlada e o registro preliminar de auditoria, sem alterar retroativamente a especificação original.

- [RFC original preservada — v1.5](RFC_v1.5_original.md): linha de base histórica, de 28/06/2026, preservada integralmente.
- [RFC v1.6 — candidata integral em revisão](RFC_v1.6_revisao_implementacao.md): cópia integral da v1.5 com ajustes pontuais por capítulo. Mantém o título, a temática e a estrutura acadêmica.
- [Auditoria preliminar da implementação](AUDITORIA_RFC_v1.5_v1.6.md): registro separado de 01/12/2026, utilizado como subsídio para comparar proposta e código; não substitui a RFC.

## Estado da revisão v1.6

| Parte | Situação |
|---|---|
| Identificação e estado auditado | Versão/data atualizadas; estado atual resumido e histórico preservado na v1.5 |
| Capítulo 1 — Visão do Produto e Impacto | Revisado; contexto, demanda, benchmark, objetivos específicos e KPIs reconciliados com os registros de implementação |
| Capítulo 2 — Engenharia de Requisitos | Revisado; 17 casos de uso, 39 RF, 27 RNF e 23 regras, com identificadores originais preservados e atendimento separado da especificação |
| Capítulo 3 — Fluxos e Comportamento do Sistema | Revisado; nove diagramas de sequência Mermaid, três etapas preservadas, fluxos alternativos e rastreabilidade com os requisitos; seis diagramas históricos preservados na v1.5 |
| Capítulo 4 — Mockups e Experiência do Usuário | Revisado; 18 imagens históricas preservadas, três fluxos Mermaid, 14 capturas reais de Unity e web; três wireframes conceituais preservados no Apêndice A |
| Capítulo 5 — Arquitetura do Sistema | Revisado; C4 em três níveis (seis diagramas), dois diagramas de dados, oito schemas atuais, quatro modelos históricos planejados, contratos, componentes, stack justificada e fotografia da montagem física |
| Capítulo 6 — Segurança e Privacidade | Revisado exclusivamente no escopo da melhoria; controles de acesso e integridade, OWASP, inventário e eliminação dos novos dados, dois diagramas e dependências institucionais delimitadas |
| Capítulo 7 — Planejamento do Projeto | Revisado; 11 marcos e 10 expectativas originais preservados, prazos oficiais diferenciados, execução técnica rastreada e desenvolvimento encerrado conforme informação do responsável; consolidação documental em curso |
| Capítulo 8 — Referências | Revisado; referências históricas [1]–[17] preservadas e consolidadas, fontes científicas/técnicas e repositórios da contribuição acrescentados |
| Capítulo 9 — Apêndices | Revisado; índice de artefatos A–H, 19 evidências visuais incorporadas nas seções correspondentes; evidência específica da demanda a complementar |
| Capítulo 10 — Parecer do Comitê | Campos de três avaliadores, notas, assinaturas e consolidação em formato conciso, seguindo o estilo da v1.5 |

Os 24 diagramas permanecem disponíveis: 21 blocos Mermaid nos capítulos 2 a 5 e três [SVGs com fontes Mermaid](diagramas/README.md) nos capítulos 6 e 7. O capítulo 5 utiliza a sintaxe de fluxogramas e DER em Mermaid; a exibição no GitHub requer conferência visual.

A candidata permanece no [PR #31](https://github.com/PHV00/RFC-IBlueIt-Pitaco3.0-Multimodal/pull/31), em rascunho. As alterações documentais não redefinem a temática, não apagam metas originais não atingidas e não comprovam validação clínica. Os dez capítulos foram revisados documentalmente. Todos os quatro lotes de evidências visuais publicados (19 de 19 imagens). A candidata aguarda conferência visual dos diagramas e capturas, eventual evidência institucional da demanda e revisão humana. A linha IoT é adotada na documentação; confirmar o registro administrativo.

A documentação consolidada da main continua sendo a referência operacional até a conclusão da revisão e aprovação do PR.

[Contribuições](../CONTRIBUICOES.md) · [Evidências](../EVIDENCIAS.md) · [Limitações](../LIMITACOES.md)
