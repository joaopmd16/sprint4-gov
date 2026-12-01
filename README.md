# Forzy – Governança de IA e Business Analytics (Sprint 4)

FIAP · Inteligência Artificial · 2º semestre de 2026 · Challenge Forzy

| Nome | RM |
|---|---|
| Arthur Baptista dos Santos | 565346 |
| João Pedro de Moura Dutra Franco | 561738 |
| Nelson Félix Neto | 565603 |

**Documento final (documentação viva, Sprints 1 a 4):** [`Forzy_Governanca_Sprint4_Documento_Final.pdf`](Forzy_Governanca_Sprint4_Documento_Final.pdf) · editável: [`.docx`](Forzy_Governanca_Sprint4_Documento_Final.docx)

**Vídeo de defesa (YouTube, não listado):** https://youtu.be/usVReE7mgvU

## O que tem em cada sprint

| Sprint | Tema | Onde está no documento |
|---|---|---|
| 1 | RBAC (5 perfis), cadeia D-I-C-I, explicabilidade, rastreabilidade, fairness, arquitetura | Seções 2 a 8 |
| 2 | Governança da visualização e navegação do ativo | Seção 9 |
| 3 | Metric Contract, Circuit Breaker, supervisão humana e handoff | Seção 10 |
| 4 | Governança do assistente (RAG), Medallion, gates, SLOs, error budget, postmortem, observabilidade, gestão de mudanças, squad DevData | Seções 11 e 12 |
| 4 | Documentação Final e Considerações Finais | Seções 13 e 14 |

## Estrutura do repositório

| Pasta / arquivo | Conteúdo |
|---|---|
| `Forzy_Governanca_Sprint4_Documento_Final.*` | Documento final (PDF e DOCX) |
| `metric_contract/forzy_metric_contract.yaml` | Metric Contract versionado (SemVer, v1.1.0) |
| `metric_contract/CHANGELOG.md` | Histórico de versões do contrato |
| `prototipo/dashboard_governanca_forzy.html` | Protótipo do painel governado (abrir no navegador) |
| `sprints_anteriores/` | Links dos vídeos, dashboard e mockup das Sprints 1 a 3 (o conteúdo dos documentos está consolidado e revisado no documento final) |

## Documentação viva (Manifesto DataOps)

- **Princípio 12, documentação viva:** o documento, o contrato YAML e este README ficam no mesmo repositório e mudam junto com a solução. Toda mudança de regra passa pelo CHANGELOG.
- **Princípio 7, sem heroísmo:** qualquer integrante consegue entender e rodar o projeto a partir deste README e do documento, sem depender de uma pessoa específica.

## Como atualizar o Metric Contract

1. Edite `metric_contract/forzy_metric_contract.yaml`.
2. Suba a versão:
   - **MAJOR**: mudou threshold, faixa ou perfil;
   - **MINOR**: regra ou campo novo compatível;
   - **PATCH**: correção de texto.
3. Registre a mudança em `metric_contract/CHANGELOG.md`.
4. Atualize a seção 10.1 / 12.9 do documento se a regra aparecer lá.
