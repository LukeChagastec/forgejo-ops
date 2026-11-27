---
name: Tarefa de Desenvolvimento (SDD + TDD + Kaizen)
about: Template padrão para novas funcionalidades, melhorias ou correções de bugs fiscais
title: "[FEAT/FIX]: Resumo objetivo da entrega"
labels: ["triage"]
---

## 1. Contexto e Objetivo de Negócio (SDD)
<!-- Descreva qual problema fiscal, de auditoria, simulação ou arquitetura esta tarefa resolve. -->


## 2. Critérios de Aceite
- [ ] Critério 1 (ex: Regra `ERR_CCLASSTRIB_MISMATCH` detecta alíquota zero indevida no Grupo UB)
- [ ] Critério 2 (ex: Evento `fiscal.audit.completed` publicado via Transactional Outbox)
- [ ] Critério 3 (ex: Isolamento estrito por `organization_id` validado)

## 3. Plano de Testes TDD & Regressão (Obrigatório Antes do Código)
- **Testes Unitários:** Quais funções puras serão testadas primeiro?
- **Fixtures XML de Regressão:** Quais cenários XML (válidos e inválidos) serão adicionados em `apps/backend/testdata/regressions/`?
- **Oráculo Fiscal:** Validado contra qual Nota Técnica / LC 214/2025 / Calculadora RTC?

## 4. Skills Aplicáveis
- [ ] `bmad-method` (Story/Arquitetura atualizada em `docs/bmad/`)
- [ ] `br-tax-domain` (Regras IBS/CBS e precisão `shopspring/decimal`)
- [ ] `owasp-agentic` (Sanitização XML e isolamento Multi-Tenant)
- [ ] `postgres-performance` (Partition pruning e `sqlc`)
- [ ] `humanizer` (Textos de diagnóstico claros e sem tom robótico)

## 5. Registro Kaizen (Preencher ao Concluir)
<!-- Qual melhoria incremental de processo, teste, performance ou documentação foi deixada no repositório após esta entrega? -->
