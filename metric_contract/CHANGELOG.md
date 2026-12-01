# Changelog - Metric Contract Forzy

Formato: [Semantic Versioning](https://semver.org/lang/pt-BR/). MAJOR muda threshold, faixa de severidade ou perfil de acesso; MINOR acrescenta regra ou campo compatível; PATCH corrige texto sem mudar regra.

## [1.1.0] - 2026-12-01 (Sprint 4)
### Adicionado
- Regra de valor congelado/zero por mais de 10 minutos (quarentena + Circuit Breaker Nível 1), saída do postmortem do sensor TMP-042 (seção 12.5).
- Regra de coerência entre sensores (vibração > 0,1 mm/s com temperatura 0 °C).
- Bloco `assistant`: similaridade mínima de fonte (0,75) e bloqueio de recomendação com Circuit Breaker Nível 1 ou 2 (seção 11.4).
### Sem mudança
- Thresholds de severidade, baseline e metas (por isso é MINOR, não MAJOR).

## [1.0.0] - 2026-08-26 (Sprint 3)
### Adicionado
- Contrato inicial: vibração radial RMS, temperatura de carcaça e aceleração de impacto, com baseline, meta, faixas Normal/Atenção/Crítico/Emergência (Tabelas 15, 16 e 18).
- Métricas de qualidade do dado e gatilhos do Circuit Breaker (Tabelas 17, 19 e 20).
