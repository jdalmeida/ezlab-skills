# Repositorio de Agents e Skills

Este repositorio centraliza agentes e regras de apoio para fluxos de desenvolvimento assistido por IA.

## Estrutura

```text
.
|-- agents/
|   |-- ui-ux-rethinker.md
|   |-- security-auditor.md
|   `-- performance-auditor.md
`-- rules/
    |-- code-quality.mdc
    `-- post-implementation-workflow.mdc
```

## Agents

### `ui-ux-rethinker`
- Especialista em repensar UI/UX do zero.
- Entrada esperada: objetivo + dados disponiveis.
- Saida: especificacao de layout reimaginado para implementacao por outro agente.

### `security-auditor`
- Especialista em auditoria de seguranca.
- Foco: autenticacao/autorizacao, validacao de entrada, exposicao de dados sensiveis, riscos web/API e upload.
- Saida: relatorio com achados classificados por criticidade.

### `performance-auditor`
- Especialista em auditoria de performance.
- Foco: re-renderizacao desnecessaria, N+1 queries, over-fetching, bundles pesados e gargalos de dados.
- Saida: relatorio com achados classificados por criticidade.

## Rules

### `rules/code-quality.mdc`
- Define revisao de qualidade com uso dos auditores (code/performance/security) em implementacoes maiores.
- Recomenda dividir trabalho em lotes nao sobrepostos.
- Indica atualizar documentacao em mudancas importantes.

### `rules/post-implementation-workflow.mdc`
- Define padrao de commit (`feat`, `fix`, `refac`, `chore`) com bullets descritivos.
- Define fluxo de PR apos implementacao:
  - Verificar se ja existe PR da branch.
  - Criar PR se nao existir.
  - Informar URL existente se ja houver PR.

## Como usar

1. Adicione novos agentes em `agents/` com frontmatter e instrucoes claras.
2. Adicione novas regras em `rules/` para padronizar processos.
3. Mantenha os agentes especializados por dominio (UX, seguranca, performance, etc.).
4. Revise periodicamente as regras para refletir o fluxo real do time.

## Convencoes recomendadas

- Nomes de arquivo descritivos e em minusculas.
- Escopo claro por agente: cada um com responsabilidade objetiva.
- Saidas estruturadas (relatorios/especificacoes) para facilitar handoff.
- Regras curtas, acionaveis e com criterios de quando aplicar.

