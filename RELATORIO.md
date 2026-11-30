# Relatório da atividade

## Integrantes

- RyanRoriz (`@RyanRoriz`, usuário do GitHub). Completar com o nome completo e incluir outros integrantes, se aplicável.

## Prompts utilizados

Os prompts abaixo são resumos dos pedidos feitos durante a atividade:

- Ler e seguir `AGENTS.md` e as Skills do projeto; implementar busca por título e filtro por status sem alterar a arquitetura.
- Antes da implementação, apresentar um plano curto e verificável para backend, frontend e testes.
- Executar a aplicação e ajudar a investigar os erros encontrados ao iniciá-la.
- Aplicar tema escuro à interface.
- Traduzir os rótulos dos status exibidos ao usuário para português, mantendo os valores da API.
- Criar este relatório com base em `RELATORIO_TEMPLATE.md`.

## Plano proposto pelo Copilot

1. Adicionar métodos de consulta ao `TaskRepository` para busca por título, status e ambos.
2. Aplicar os filtros no `TaskService`, mantendo as regras de negócio fora do Controller.
3. Aceitar os parâmetros opcionais `title` e `status` no `TaskController`.
4. Adicionar campos de filtro no frontend e enviar os parâmetros à API com `Fetch API`.
5. Criar testes para busca por título sem diferenciar maiúsculas/minúsculas, status e combinação dos filtros.
6. Executar os testes e conferir o resultado.

## Alterações aceitas e rejeitadas

### Aceitas

- Busca por parte do título, sem diferenciar maiúsculas de minúsculas.
- Filtro por status e combinação dos dois filtros em `GET /api/tasks`.
- Controles de filtro e botão para limpar os filtros no frontend.
- Resposta HTTP 400 em JSON quando o parâmetro de status não corresponde a um valor válido.
- Tema escuro na interface.
- Exibição de `PENDING`, `IN_PROGRESS` e `DONE` como “Pendente”, “Em andamento” e “Concluída”. Os valores enviados à API continuam sendo os enums definidos pelo contrato.

### Rejeitadas

- Nenhuma alteração proposta foi rejeitada.
- Nenhuma dependência foi adicionada.

## Evidências de testes

- `mvn test`: **BUILD SUCCESS**; 7 testes executados, 0 falhas e 0 erros.
- `mvn process-resources`: **BUILD SUCCESS** após as alterações de frontend.
- A interface foi conferida no navegador. Os status aparecem em português e mantêm os valores internos `PENDING`, `IN_PROGRESS` e `DONE`.
- `git diff --check` foi executado sem erros de whitespace.

## Erro investigado e causa raiz

- Inicialmente, `mvn` não era reconhecido porque o Maven não estava disponível no `PATH` do terminal. A execução funcionou usando `C:\Tools\apache-maven-3.9.9\bin\mvn.cmd`.
- Uma tentativa de iniciar outra instância falhou porque a porta 8080 já estava ocupada por um processo Java. Uma requisição à porta retornou HTTP 200 com a página do Task Manager, confirmando que a aplicação já estava rodando.
- O endereço `http://localhost:8080` foi digitado como comando no PowerShell; ele deve ser aberto no navegador.

## Resultado do code review

Não foi feita uma revisão formal usando a Skill `code-review`. O diff foi conferido durante a implementação e `git diff --check` não reportou problemas de whitespace. Uma revisão formal ainda pode ser feita antes da entrega final.

## Aprendizados

- Manter o fluxo Controller -> Service -> Repository evita que o Controller acesse a persistência diretamente.
- Filtros opcionais podem ser combinados no serviço e implementados com consultas derivadas do Spring Data JPA.
- O texto mostrado na interface pode ser localizado sem alterar os valores do contrato da API.
- Verificar a porta e a resposta HTTP ajuda a distinguir uma falha de inicialização de uma aplicação que já está rodando.
- Os testes e a revisão do diff devem ser feitos antes de publicar mudanças.

## Repositório e estado da entrega

- Repositório: https://github.com/RyanRoriz/Task-menager-copilot-java
- Os filtros, o tema escuro e os rótulos de status em português estão publicados no GitHub na branch `main`.
- O repositório contém o código-fonte; a aplicação não está implantada em um serviço de hospedagem pública. `http://localhost:8080` funciona somente na máquina onde o servidor está rodando.
