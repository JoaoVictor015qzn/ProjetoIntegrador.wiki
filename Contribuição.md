Esta página explica como qualquer membro da equipe pode contribuir para o projeto, garantindo organização, consistência e colaboração eficiente.

# 🔧 Pré-requisitos

**Antes de contribuir, certifique-se de ter:**

* Git instalado
* Acesso ao repositório
* Uma branch própria para trabalhar
* Ambiente de desenvolvimento configurado (React, Node, etc. conforme o projeto)

## Criação de Branch

Sempre crie uma branch nova para cada tarefa.

**Padrão de nome:**

`feature/nome-da-funcionalidade`
`fix/nome-do-bug`
`docs/nome-da-documentacao`
`issue(numero)/nome-da-issue`

## Padronização de Commits

Use mensagens de commit claras, no imperativo, explicando o que foi feito.

## Abrindo um Pull Request (PR)

Após terminar sua tarefa:

* Dê push na branch criada
* Vá até o GitHub → Pull Requests
* Clique em New Pull Request
* Selecione sua branch → (develop, main)
* Descreva o que foi feito e no final feche a issue "close #(numero da issue)"

## Revisão de Código

Todos os PRs devem ser revisados antes de serem aceitos.

O revisor deve verificar:

* Código limpo
* Funcionalidade funcionando
* Layout conforme solicitado
* Nomes claros de variáveis e funções

Após revisar, marque como:

✔ Approved
ou
❌ Request changes

## Testando Antes de Mergir

Antes de aprovar o PR:

* Rodar o projeto localmente
* Testar o fluxo completo afetado
* Garantir que nada foi quebrado em outras telas

## Boas Práticas Gerais

* Nunca commit dentro da branch main
* Sempre manter o código organizado
* Revisar antes de enviar
* Comentar partes complexas do código
