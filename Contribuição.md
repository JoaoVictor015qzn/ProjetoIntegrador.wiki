Esta página explica como qualquer membro da equipe pode contribuir para o projeto, garantindo organização, consistência e colaboração eficiente.

# 🔧 Pré-requisitos

**Antes de contribuir, certifique-se de ter:**

* Git instalado
* Docker instalado
* Asp.net instalado
* Acesso ao repositório
* Uma branch própria para trabalhar
* Ambiente de desenvolvimento configurado (React, Node, etc. conforme o projeto)

## 🚀 Como Clonar o Repositório e rodar

Abra o terminal e execute:

`git clone https://github.com/JoaoVictor015qzn/ProjetoIntegrador.git`

Depois entre na pasta do projeto:

`cd ProjetoIntegrador/frontend/walk-app/`

### **Instalando Dependências**

Se o projeto usa Node.js (React, Vite, etc):

`npm install`
` docker-compose up`
`dotnet run`

### **Rodando o Projeto**

Execute:

`npm run dev`



O sistema ficará disponível no navegador, geralmente em:

`http://localhost:5173/`
ou
`http://localhost:3000/`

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
