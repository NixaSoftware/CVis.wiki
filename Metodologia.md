Para o projeto, o grupo decidiu usar o SCRUM, uma metodologia ágil. 

## Product Backlog
O Product Backlog é responsável por resumir as tarefas que serão desenvolvidas durante todo o semestre. Os itens destacados na tabela abaixo, já foram realizados, porém estão suscetíveis à mudanças mínimas.

| Tarefa | Descrição |
| --- | --- |
| **Documentação do sistema** | **Documentar as formas de uso do sistema** |
| **Front-end básico**| **Oferecer algumas funcionalidades principais em conjunto com Sobre, Como Usar, Contato e Restrições da Fapesp** |
| **Preparo do servidor**| **Deixar o servidor configurado para o recebimento do sistema** |
| **Documentação do servidor** | **Documentar os modos de configuração para o funcionamento do servidor** |
| **Upload de dataset** | **Upload de dataset com escolha dos algoritmos básicos e Mocle ou básicos ou Mocle** |
|**Particionamento de dataset**| **A partir do upload do dataset, processar os dados com os algoritmos escolhidos pelo usuário** |
| **Upload de partições** | **Upload de partições para visualização** |
| **Verificar arquivos** | **Verificar se arquivos de upload são arquivos texto e estão no formato correto para rodar nos algoritmos** |
| **Tratar entrada de algoritmos** | **Verificar os parâmetros de cada algoritmo para que este receba os dados requisitados para um funcionamento correto** |
| **Combinação de algoritmos** | **Código de integração de todos os algoritmos pré-desenvolvidos para que as combinações sejam feitas de acordo com as escolhas do usuário** |
| **Integrar JavaScript com Python** | **Fazer integração de códigos de carregamento de arquivos e visualização final** |
| **Gerar a visualização** | **Gerar a visualização em outra página e gerar informações necessárias a respeito** |
| **Filtrar visualização** | **Oferecer um filtro para que a visualização seja apresentada dinamicamente** |
| **Download da visualização** | **Permitir que o usuário faça o download em arquivo .png, .jpeg ou .pdf** |

## Sprint Backlog
Nosso Sprint Backlog será feito no modelo de Quadro de Tarefas de Kanban, tal qual será descrito e atualizado neste [link](https://github.com/NixaSoftware/CVis/projects/1).


## Weekly Scrum
As reuniões serão semanais para o acompanhamento do andamento do projeto, de forma que todo o grupo saiba o que ocorre e dos possíveis erros e dificuldades no decorrer do projeto.

### Reuniões
| Data | Discussão |
| --- | --- |
| 05/09/2017 | Estabelecimento do tema do projeto |
| 15/09/2017 | Definição do MVP com mediação do cliente e extração de requisitos |
| 22/09/2017 | Esclarecimentos de dúvidas com a cliente e retirada de chave SSH de acesso ao servidor |
| 25/09/2017 | Instalação de bibliotecas e integração entre JavaScript e Python |
| 29/09/2017 | Acesso aos diretórios de algoritmos |
| 09/10/2017 | Esclarecimento de dúvidas sobre a execução dos algoritmos, comentários sobre design do front-end e estabelecimento de organização dos diretórios |
| 10/10/2017 | "Maratona" de Desenvolvimento |
| 16/10/2017 | Entrega do MVP 1 |
| 24/10/2017 | Feedback do Cliente e estabelecimento das tarefas do MVP2 |
| 27/10/2017 | Confirmação do caminho de dados |
| 06/11/2017 | Fim e feedback da Sprint 1 do MVP 2 |
| 24/11/2017 | Esclarecimento sobre erros de funcionamento dos algoritmos base |
| 30/11/2017 | Amostra do estado atual do sistema para a cliente com esclarecimentos requisitos finais |

## Requisitos
O grupo optou por não utilizar o método tradicional de User Stories e Casos de Aceitação. Para representar as necessidades do sistema a ser desenvolvido, criaremos uma relação de requisitos: Funcionais e Não-funcionais.

### Requisitos Funcionais
1. O sistema deve permitir o upload de data sets em combinação com algoritmos pré-desenvolvidos
2. O sistema deve permitir o upload de partições prontas
3. O sistema deve apresentar a visualização de resultados dos algoritmos
4. O sistema deve permitir o download das visualizações geradas
5. O sistema deve permitir o encadeamento dos algoritmos pré-desenvolvidos
6. O sistema deverá conferir se os arquivos de entrada seguem um padrão pré-definido

### Requisitos Não-Funcionais
1. O sistema deve ter desenvolvimento em interface Web
2. O sistema deve ter compatibilidade com as versões mais recentes dos navegadores Google Chrome e Mozilla Firefox
3. As funcionalidades do sistema devem ser todas apresentadas em apenas uma página
4. O sistema deve permitir o download dos resultados em formato .JPG, .PNG e .PDF

## Referências
Mais detalhes sobre a metodologia podem ser encontrados em 
- [SCRUM](http://www.desenvolvimentoagil.com.br/scrum/)