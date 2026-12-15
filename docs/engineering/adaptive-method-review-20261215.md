# Adaptive engineering and evaluation review — lfam-automation

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: README and available quality guidance, open PR metadata, not full source/runtime audit.

## Observed baseline
README: automação acadêmica com PLC virtual CODESYS, ladder, SCADA e OPC UA; sem máquina física comprovada.

## Method selection and rationale
Engenharia de sistemas, V&V orientada a risco, state-model e contratos para PLC/SCADA; simulação virtual e HIL como níveis distintos. BDD para fluxo de operador e propriedades para invariantes.

## Candidate qualification scenarios
SCADA envia pedido, confirmação exige estado/ACK do PLC. Testar estado inválido, perda de conexão, intertravamento e recuperação em simulação autorizada; interface verde não prova execução física.

## Boundaries and next evidence
Não operar PLC/máquina real, alterar intertravamentos ou declarar segurança certificada. Revisar normas e requisitos vigentes se houver aplicação industrial, com especialista responsável.

## Adaptive lifecycle decision
Before material changes inspect actual code, requirements, tests, decisions and risk. Compare current approach, alternatives (including new ones), hybrid and simplification/no change. Research current primary sources when material; record date/version, evidence, fit, cost and limits. No fixed registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit capability versus essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test benign and negative controls, distinguish actual evidence from mock, qualify the grader. Reassess when evidence changes. Use smallest sufficient process; no new dependencies or universal gate. All scenarios NOT_RUN.

## Research leads (recheck at adoption)
- https://standards.ieee.org/ieee/29119-4/7500/
- https://csrc.nist.gov/Projects/ssdf

## Worked controls and integration qualification (NOT_RUN)

Locate actual CODESYS project, I/O map, PLC state logic and HMI confirmation contract before deciding on changes. For a synthetic isolated test, issue a permitted command and independently observe commanded state versus PLC feedback; simulate a missing acknowledgement and communication loss without energizing equipment. A displayed confirmation must not be taken as physical movement; verify that existing documented interlocks and safe-state requirements are preserved. Alternate ladder structure may pass if timing/state and interlocks remain equivalent. Separate static review, PLC simulation, authorized HIL and actual machine commissioning; none substitutes for a safety validation. Record project/runtime version, I/O fixture, state trace, expected versus observed result and limitations. Do not alter real PLC, bypass interlocks or certify machine safety. [NASA V&V](https://www.nasa.gov/reference/5-0-product-realization/).

### Auditoria de oráculos de segurança e fitness de PLC (2026-12-15)

Baseline `1502d3d56e2fed92a44d4f420166b95f8bd7dd8c`, 156 blobs. [tests/test_ladder_logic.py](https://github.com/Soturine/lfam-automation/blob/1502d3d56e2fed92a44d4f420166b95f8bd7dd8c/tests/test_ladder_logic.py) verifica causas latched, reset bloqueado enquanto causa ativa, prioridade set/reset, cold start seguro, permissivos e perda de permissivo, histerese, parada/prioridade e registro de primeira causa; XML LD e single writer por output. São invariantes e restrições arquiteturais reais se sustentados pelo contrato; não enfraquecer em nome de flexibilidade.

Plano: mapear regra de segurança e dono de cada assert; len(causes)==10 pode proteger inventário congelado ou tornar expansão autorizada inválida, confirmar especificação e migration antes de modificar. Para transições, testar sequências de scan e estado final, causalidade de interlock e reset, não exigir trajetória incidental; preserve single writer se exigido. Comparar testes de simulador, integração do gerador XML, OPC UA e SCADA por comportamento, sem equiparar simulação a PLC/hardware. Teste de importação em ambiente autorizado e HIL somente com engenheiro responsável e proteção física; nenhum ajuste de controle real, interlock, parâmetro ou ação de máquina nesta auditoria. Documentar limitações, rastreabilidade e evidência; pesquisar normas/ferramentas atuais conforme decisão, sem declarar certificação. Não executar serviços, hardware ou testes. NOT_RUN.
