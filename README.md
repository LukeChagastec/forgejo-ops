# Skill: `forgejo-ops` (Forgejo MCP & Runner Operations)

Documentação operacional da skill **`forgejo-ops`**, responsável por padronizar todo o ciclo de gestão de tarefas, auditoria de execução e entrega contínua (CI/CD) utilizando uma instância auto-hospedada do **Forgejo** e seu **Forgejo Runner**.

---

## 1. Propósito e Escopo
Esta skill garante que qualquer agente de IA ou desenvolvedor opere sobre o repositório seguindo regras rígidas de rastreabilidade, segurança e automação, de forma **100% agnóstica de ferramenta** (compatível com MCP Forgejo, CLI ou API REST):

* **Gestão de Tarefas (SDD & Lean Specs):** Criação e atualização estruturada de Issues antes de qualquer alteração de código.
* **Rastreabilidade de Esforço (Time Tracking):** Apontamento nativo de horas diretamente nas Issues do Forgejo.
* **Integridade de CI/CD (Forgejo Runner):** Proteção contra alterações indevidas nos workflows (`.forgejo/workflows/`) durante branches de feature/fix.
* **Automação de Releases (Release Please):** Governança de *Conventional Commits* para geração automática de PRs de versão, tags SemVer e `CHANGELOG.md`.
* **Blindagem de Segurança (OWASP AST03 / AST05):** Tratamento de conteúdos externos (Issues, comentários, XMLs e logs do Runner) estritamente como dados não confiáveis.

---

## 2. Estrutura de Arquivos da Skill

```text
.agents/skills/forgejo-ops/
├── SKILL.md     # Instruções normativas e templates carregados pelos agentes de IA
└── README.md    # Este guia de instalação, configuração e uso
```

---

## 3. Pré-requisitos e Configuração de Tokens

Para que a skill funcione sem expor segredos na janela de contexto dos agentes ou nas imagens de produção:

### A. Ambiente Local (Agentes de IA / Desenvolvimento)
1. No Forgejo, gere um *Personal Access Token* dedicado ao agente com escopo mínimo (`write:issue` e `read:repository`).
2. Configure no arquivo `.env` na raiz do monorepo (nunca versionado no Git):
   ```env
   FORGEJO_URL=https://git.seudominio.com.br
   FORGEJO_REPO=organizacao/tributolens
   FORGEJO_TOKEN=seu_token_restrito_aqui
   ```
3. Utilize sempre o servidor **MCP Forgejo** configurado no seu cliente ou os alvos encapsulados do `Makefile` (`make issue-create`, `make pr-create`).

### B. Ambiente CI/CD (Forgejo Runner & Release Please)
1. Gere um token de serviço (`bot-release`) com escopo `write:repository` e `write:issue`.
2. Cadastre-o nos segredos do repositório no Forgejo (**Configurações $\rightarrow$ Actions $\rightarrow$ Secrets**) com o nome `FORGEJO_RELEASE_TOKEN`.

---

## 4. Ciclo de Vida Operacional (Passo a Passo)

1. **Abertura / Vinculação de Issue:** Toda demanda inicia com uma Issue no Forgejo utilizando o template `.forgejo/ISSUE_TEMPLATE/development_task.md`.
2. **Fase A (Lean Spec / SDD):** Antes de escrever código, o agente publica o plano técnico, critérios BDD e escopo na Issue usando o template da seção 2 do `SKILL.md`.
3. **Início do Time Tracking & TDD (Red):** O agente inicia o apontamento de tempo na Issue e cria os testes que falham (`*_test.go` / `*.spec.ts`) e fixtures XML.
4. **Implementação & Validação (Green / Refactor):** Desenvolvimento guiado pelas skills do projeto (`br-tax-domain`, `impeccable-style`, `modern-web`, `owasp-agentic`, `humanizer`).
5. **Encerramento do Time Tracking & PR:** O agente encerra o cronômetro da Issue e abre o Pull Request contendo `Closes #<issue_number>` e o checklist completo de evidências (seção 6 do `SKILL.md`).
6. **CI/CD no Forgejo Runner:**
   * O workflow `ci.yaml` valida *Conventional Commits*, `sqlc`, migrations no PostgreSQL 19 e testes com `-race`.
   * Após o merge na `main`, o workflow `cd-release.yaml` executa o **Release Please**, atualizando o PR contínuo de release ou gerando a tag SemVer e as imagens Docker/Podman de produção.

---

## 5. Como Validar a Integração
Para confirmar que o ambiente está pronto para uso com esta skill:
* Verifique se `.agents/skills/forgejo-ops/SKILL.md` está referenciado no `AGENTS.md` da raiz.
* Confirme que o Forgejo Runner está ativo e com labels compatíveis com `runs-on: ubuntu-latest` (ou o rótulo configurado nos workflows).
* Teste a conectividade do MCP Forgejo ou execute `make check-forgejo` para validar o acesso autenticado à API sem imprimir o token.
