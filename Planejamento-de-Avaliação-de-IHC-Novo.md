# Planejamento de Avaliação de IHC — GeoSegment AI
Este documento apresenta o planejamento da avaliação de Interação Humano-Computador (IHC) do GeoSegment AI utilizando o framework DECIDE, proposto por Preece et al. (2002), juntamente com os princípios apresentados por Barbosa e Silva (2010).

## Introdução

O GeoSegment AI é uma plataforma web desenvolvida para realizar segmentação semântica de imagens aéreas e de satélite voltadas ao monitoramento e análise do uso do solo.<br> O sistema permite que o usuário envie imagens nos formatos JPG, PNG e TIF, escolha modelos de inteligência artificial para processamento, compare resultados ao longo do tempo e acompanhe históricos de análises já realizadas.<br>
Entre as principais funcionalidades do sistema estão:

- Upload de imagens;<br>
- Seleção de modelos de redes neurais;<br>
- Comparação temporal de áreas segmentadas;<br>
- Visualização de métricas e dashboards;<br>
- Histórico de processamentos anteriores.<br>

A avaliação será aplicada às principais telas do protótipo desenvolvido no Figma.<br>
O planejamento considera as personas e cenários de uso definidos anteriormente no projeto.

---

# D — Determinar os objetivos da avaliação

A avaliação do GeoSegment AI possui como objetivo principal analisar a usabilidade, a interação e a compreensão das funcionalidades do sistema pelos diferentes perfis de usuários envolvidos. Para isso, a avaliação busca:

- identificar problemas de usabilidade nas principais telas do sistema que possam prejudicar a experiência do usuário durante o processo de segmentação e análise de imagens;
- verificar se os usuários conseguem utilizar as funcionalidades do sistema de forma eficiente, sem dificuldades ou necessidade excessiva de suporte;
analisar se as informações apresentadas na interface, como métricas técnicas, resultados e mensagens do sistema, são claras, compreensíveis e comunicáveis;
- verificar se o fluxo de navegação e execução das tarefas é intuitivo, especialmente nas etapas de seleção de modelo, processamento da imagem e visualização dos resultados;
- avaliar se os usuários compreendem as diferenças entre os modelos de IA disponíveis e conseguem escolher a opção mais adequada para cada necessidade;
- identificar elementos da interface que possam gerar erros, dúvidas ou confusão durante o uso;
- analisar a apropriação da tecnologia pelos diferentes perfis de usuários, considerando o contexto de consultoria ambiental, pesquisa acadêmica e apoio à gestão pública;
- verificar a conformidade da interface com heurísticas de usabilidade propostas por Jakob Nielsen, principalmente em relação à visibilidade do estado do sistema, controle do usuário e clareza na comunicação dos resultados;
- comparar alternativas de design presentes no protótipo, com foco no fluxo de seleção de modelos de IA e na apresentação das métricas técnicas exibidas ao usuário.
---

# E — Explorar as perguntas da avaliação

As perguntas abaixo serão utilizadas para orientar a avaliação.

## Perguntas sobre interação e usabilidade

- O usuário consegue fazer upload da imagem sem ajuda?
- O sistema informa claramente quando a imagem está sendo processada?
- O usuário entende qual modelo de IA deve escolher?
- O botão de processamento é fácil de localizar?
- O usuário consegue interpretar o resultado da segmentação?
- As informações da tela são organizadas de forma compreensível?
- O usuário consegue acessar o histórico facilmente?
- A funcionalidade de comparação temporal é fácil de utilizar?

## Perguntas sobre experiência do usuário

- O sistema transmite confiança?
- A interface parece organizada?
- O usuário sente dificuldade durante a navegação?
- O sistema reduz o trabalho manual do usuário?
- Os usuários consideram o sistema útil para suas atividades?

---

# C — Escolher os métodos de avaliação

Serão utilizados dois métodos de avaliação.

---

## 1. Avaliação Heurística

A avaliação heurística será realizada por integrantes da equipe com conhecimento básico em IHC.

Os avaliadores irão analisar as telas do sistema utilizando as heurísticas de Nielsen, observando problemas relacionados a:

- visibilidade do estado do sistema;
- prevenção de erros;
- consistência;
- feedback;
- clareza da interface;
- controle do usuário;
- navegação.

### Telas avaliadas

- Home
- Upload de imagem
- Seleção de modelo
- Comparação temporal
- Histórico
- Sobre

### Dados coletados

- lista de problemas encontrados;
- heurística violada;
- nível de severidade do problema;
- descrição do problema.

---

## 2. Teste de Usabilidade

O teste de usabilidade será realizado com usuários representando os perfis definidos nas personas do projeto.

Durante o teste, os participantes deverão executar tarefas específicas enquanto os avaliadores observam suas ações.

O método utilizado será observação direta com protocolo think-aloud, permitindo que os participantes verbalizem suas dificuldades e pensamentos durante o uso.

### Dados coletados

- tempo para concluir tarefas;
- quantidade de erros;
- dúvidas;
- dificuldades;
- comentários dos participantes;
- taxa de conclusão das tarefas.

---

# I — Identificar as questões práticas

## Participantes

| Perfil | Quantidade |
|---|---|
| Analista ambiental | 2 |
| Pesquisador | 1 |
| Consultor ambiental | 1 ou 2 |
| Avaliadores heurísticos | 3 |

---

## Equipamentos necessários

- computador ou notebook;
- acesso à internet;
- navegador atualizado;
- ferramenta de gravação de tela;
- protótipo do sistema no Figma.

---

## Ambiente da avaliação

A avaliação será realizada em laboratório ou sala silenciosa com poucos ruídos e iluminação adequada.

---

## Tarefas do teste de usabilidade

### Tarefa 1
Fazer upload de uma imagem aérea para iniciar uma segmentação.

### Tarefa 2
Selecionar o modelo considerado mais adequado para a análise.

### Tarefa 3
Processar a imagem utilizando o modelo selecionado.

### Tarefa 4
Visualizar e interpretar os resultados da segmentação.

### Tarefa 5
Utilizar a funcionalidade de comparação temporal.

### Tarefa 6
Localizar um processamento anterior no histórico.

---

# D — Decidir sobre as questões éticas

Durante a avaliação serão adotados alguns cuidados éticos:

- participação voluntária;
- direito de desistir a qualquer momento;
- anonimato dos participantes;
- uso acadêmico das gravações;
- apresentação do termo de consentimento;
- esclarecimento dos objetivos da pesquisa antes do início da sessão.

---

# E — Avaliar e apresentar os resultados

Após a realização da avaliação, os dados serão analisados para identificar:

- problemas recorrentes;
- dificuldades comuns entre usuários;
- falhas de navegação;
- problemas de compreensão da interface;
- erros frequentes.

Os problemas encontrados serão classificados de acordo com sua gravidade.

---

# Relatório final

O relatório da avaliação deverá conter:

- objetivos da avaliação;
- métodos utilizados;
- perfil dos participantes;
- tarefas executadas;
- problemas encontrados;
- análise dos resultados;
- sugestões de melhoria;
- recomendações de reprojeto.

---

# Cronograma

| Etapa | Período |
|---|---|
| Preparação dos materiais | Semana 1 |
| Avaliação heurística | Semana 2 |
| Testes com usuários | Semana 3 |
| Análise dos resultados | Semana 4 |
| Relatório final | Semana 5 |

---

# Considerações finais

A avaliação de IHC do GeoSegment AI tem como objetivo identificar problemas de usabilidade e melhorar a experiência dos usuários antes da implementação final do sistema.

Os métodos escolhidos permitem analisar tanto problemas potenciais da interface quanto dificuldades reais encontradas pelos usuários durante o uso do sistema.