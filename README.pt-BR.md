# Estudos de Caso em Administração de Bancos de Dados

[English](README.md) | [Português (BR)](README.pt-BR.md)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927)
![Otimização de desempenho](https://img.shields.io/badge/Performance-Tuning-blue)
![Confiabilidade de bancos de dados](https://img.shields.io/badge/Database-Reliability-green)

## Visão geral

Portfólio técnico de estudos de caso em administração de bancos de dados, inspirado em cenários reais de ambientes de produção.

Este repositório tem como foco a investigação técnica, a análise de causa raiz, a otimização de desempenho, a migração de bancos de dados, a confiabilidade operacional e a tomada de decisões baseada em evidências.

## Áreas de atuação

- Administração de bancos de dados
- Otimização de desempenho
- Backup e recuperação
- Migrações e atualizações de bancos de dados
- Monitoramento e diagnóstico de problemas
- Manutenção de bancos de dados
- Gestão de capacidade
- Análise de causa raiz

## Estudos de caso em PostgreSQL

| Estudo de caso | Inglês | Português |
|---|---|---|
| Atualização de versão principal: 14 para 18 | [EN](postgresql/postgresql-14-to-18-pg-upgrade-successful-migration.md) | [PT-BR](postgresql/postgresql-14-para-18-migracao-pg-upgrade-bem-sucedida.md) |
| Otimização do autovacuum | [EN](postgresql/autovacuum-tuning-multi-database-case-study.md) | [PT-BR](postgresql/postgresql-ajuste-autovacuum-multiplos-bancos.md) |
| Análise de gargalo de CPU | [EN](postgresql/postgresql-cpu-bottleneck-update-query-tuning.md) | [PT-BR](postgresql/postgresql-gargalo-cpu-update-ajuste-consulta.md) |
| Diagnóstico e resolução de problemas com FDW | [EN](postgresql/postgresql-fdw-server-misrouting-troubleshooting.md) | [PT-BR](postgresql/postgresql-fdw-correcao-direcionamento-servidor.md) |
| Monitoramento do risco de wraparound de XIDs | [EN](postgresql/postgresql-freeze-age-wraparound-risk-monitoring.md) | [PT-BR](postgresql/postgresql-monitoramento-freeze-age-risco-wraparound.md) |

## Estudos de caso em SQL Server

| Estudo de caso | Inglês | Português |
|---|---|---|
| Otimização de backup FULL | [EN](sql-server/sqlserver-full-backup-multiple-files-optimization.md) | [PT-BR](sql-server/sqlserver-otimizacao-backup-full-multiplos-arquivos.md) |
| Crescimento do log de transações | [EN](sql-server/sqlserver-transaction-log-growth-index-maintenance.md) | [PT-BR](sql-server/sqlserver-crescimento-log-transacoes-manutencao-indices.md) |
| Análise de regressão de desempenho com Query Store | [EN](sql-server/sqlserver-query-store-regression-analysis.md) | [PT-BR](sql-server/sqlserver-query-store-analise-regressao.md) |

## Metodologia

Cada estudo de caso documenta, quando aplicável:

- Contexto técnico e impacto no negócio
- Metodologia de investigação e diagnóstico
- Análise de causa raiz
- Solução proposta ou implementada
- Avaliação de riscos e estratégia de rollback
- Validação e resultados mensuráveis
- Lições aprendidas

## Segurança e confidencialidade

Os estudos de caso são adaptados e anonimizados para proteger informações confidenciais dos ambientes de produção.

Credenciais, identificadores de infraestrutura interna e dados sensíveis do negócio não devem ser divulgados.

## Autor

**Fellipe Ventura**

Administrador de Bancos de Dados | PostgreSQL e SQL Server

[Perfil no GitHub](https://github.com/fellipeventura)

