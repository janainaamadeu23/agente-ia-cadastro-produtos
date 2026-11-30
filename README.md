# agente-ia-cadastro-produtos

Agente de IA para Cadastro de Produtos

1. Sobre o projeto

Este projeto consiste no desenvolvimento de um agente de Inteligência Artificial para gerenciamento de cadastro de produtos, utilizando n8n, Supabase e Gemini.

O objetivo é permitir que usuários realizem operações de cadastro, consulta, atualização e exclusão de produtos por meio de uma interface de chat, utilizando linguagem natural.

O agente interpreta as solicitações dos usuários e utiliza ferramentas integradas ao banco de dados para executar as operações necessárias.

2. Tecnologias utilizadas

n8n: criação e gerenciamento do workflow de automação e do agente de IA.

Supabase: banco de dados responsável pelo armazenamento das informações dos produtos.

Gemini 3.1 Flash Lite: modelo de linguagem utilizado pelo agente.

Memória Simples: recurso utilizado para manter o contexto das conversas.

3. Funcionalidades do agente

O agente disponibiliza quatro operações principais:

Criar produtos

Permite cadastrar novos produtos informando:

EAN;

Nome;

Preço;

Quantidade em estoque.

Consultar produtos

Permite pesquisar produtos cadastrados e consultar suas informações, incluindo preço e estoque.

Atualizar produtos

Permite modificar informações de produtos existentes, utilizando o ID do registro para identificar corretamente qual produto deverá ser atualizado.

O agente também verifica a existência de produtos homônimos. Quando encontra registros com nomes iguais, apresenta as opções disponíveis e solicita ao usuário que identifique qual registro deseja modificar.

Excluir produtos

Permite excluir produtos do banco de dados mediante confirmação explícita do usuário.

Antes de executar a exclusão, o agente apresenta o identificador e o nome do produto e aguarda a confirmação.

4. Regras de segurança e comportamento

O agente possui instruções específicas no System Message para garantir maior segurança e precisão nas operações.

5. Estrutura do workflow

O workflow é composto pelos seguintes elementos:

Chat Trigger: recebe as mensagens enviadas pelo usuário.

AI Agent: interpreta as solicitações e coordena as operações.

Gemini 3.1 Flash Lite: modelo de linguagem conectado ao agente.

Simple Memory: mantém o contexto da conversa.

Criar um novo cadastro: ferramenta de inserção de produtos.

Buscar produtos por nome: ferramenta de identificação de produtos homônimos.

Buscar produto por ID: ferramenta de consulta individual.

Atualizar dados do produto: ferramenta de atualização dos registros.

Delete registro: ferramenta de exclusão.

6. Como testar

O agente pode ser acessado por meio da URL pública do Chat Trigger do n8n.

Exemplos de solicitações:

Cadastre um novo produto com EAN, preço e estoque.

Consulte os produtos cadastrados.

Qual é a quantidade disponível em estoque da Coca-Cola?

Atualize o preço de um produto.

Atualize o estoque de um produto específico.

Exclua um produto cadastrado.

Nas operações de atualização, o agente deve identificar corretamente o registro. Nas operações de exclusão, deve solicitar confirmação antes de executar a ação.

7. Arquivos do projeto

workflow-n8n.json: arquivo exportado contendo a estrutura do workflow desenvolvido no n8n.

README.md: documentação do projeto.

8. Considerações finais

O projeto foi desenvolvido como atividade prática de aprofundamento em agentes de Inteligência Artificial, com foco na integração entre modelos de linguagem, automação de processos e bancos de dados.

A implementação permite compreender como agentes de IA podem interpretar solicitações em linguagem natural e executar operações estruturadas de maneira automatizada.
