# ULTRON — Continuidade operacional

> Estado de trabalho. Atualizar após cada alteração, teste, configuração ou decisão. Não inserir chaves, tokens, senhas ou outros segredos.

## Projeto e proteção

- Repositório de trabalho: https://github.com/v38118337-gif/OpenUltron
- Branch de trabalho: `work/ultron-programming-core`
- Branch padrão: `main`
- Regra: não alterar `main` nem fazer merge sem autorização explícita.
- Upstream: `codeWithNitish01/OpenUltron`; não escrever no upstream.

## Objetivo atual

Fortalecer a capacidade de programação do ULTRON, reutilizando agentes, ferramentas e o motor de inferência já configurado. Prioridade: cloud-first, sem iniciar um segundo modelo pesado ou aumentar a carga ociosa do PC.

## Auditoria do código-fonte

A árvore do repositório contém:

- Agentes: `native_react`, `native_openhands`, `claude_code`, `opencode`, `orchestrator`.
- Ferramentas: `file_read`, `file_write`, `shell_exec`, além de ferramentas Git e testes.
- `shell_exec` declara confirmação obrigatória e capacidade `code:execute`.
- `file_read` e `file_write` verificam arquivos sensíveis e diretórios permitidos.
- `claude_code` depende de Node.js/npm e do Claude Agent SDK.
- `opencode` depende do binário externo `opencode`.
- A receita existente `coding_assistant.toml` usa `native_react`, ferramentas de leitura/escrita/execução e modelo local `qwen3:8b`; não deve ser presumida adequada ao objetivo cloud-first nem substituída sem validar o runtime real.
- O brain principal usa OmniRoute/provedor configurado, mas a presença do brain não prova que o fluxo de chat tenha acesso ao conjunto de ferramentas de programação.

## Alterações feitas nesta etapa

- Criado `docs/architecture/programming-core.md`: arquitetura-alvo, política de recursos, limites de segurança e critérios de aceitação.
- Criado `ULTRON-CONTINUIDADE.md`: registro operacional inicial.
- Reforçado `self_dev._checks()`: mudanças em código Python exigem um arquivo de teste alterado; sem isso, a alteração não é considerada pronta.
- Adicionado teste de regressão para a recusa de mudanças Python sem teste correspondente.
- Aberto PR draft #1: https://github.com/v38118337-gif/OpenUltron/pull/1 (não mesclado).
- As alterações estão limitadas à branch `work/ultron-programming-core`.
- Nenhum arquivo de instalação local foi alterado.
- Nenhum segredo foi copiado para o repositório.
- Nenhuma alteração foi feita em `main`.

## Testes e validação

- Testes automatizados: ainda não executados nesta sessão. O PR draft não apresentou check runs/statuses no momento da consulta.
- Execução real no PC/Android: não verificada.
- Consumo de CPU/RAM: não medido após alterações.
- Não declarar a capacidade de programação como implementada/ativa até concluir os critérios de aceitação.

## Bloqueios e pendências

1. Verificar o carregamento de agentes e ferramentas no caminho real de execução do desktop/voz.
2. Rastrear como o brain e o chat selecionam modelo, agente e ferramentas.
3. Implementar roteamento de tarefas de programação sem criar outro processo de inferência.
4. Adicionar testes automatizados de roteamento e permissões.
5. Executar CI/testes e inspecionar o diff.
6. NEXUS: integração permanece bloqueada até existir uma cópia independente verificável de todo o projeto, além de branches de backup no mesmo repositório.

## Próximo passo exato

Rastrear o caminho de execução do desktop/voz até o brain, identificar o ponto seguro para encaminhar tarefas de programação a `native_react` ou `native_openhands`, preservando o mesmo engine e as permissões existentes.
