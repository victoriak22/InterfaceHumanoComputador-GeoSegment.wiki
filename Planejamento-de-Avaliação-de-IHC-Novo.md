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

## Justificativa e Importância

A realização da avaliação é importante para garantir que o GeoSegment AI ofereça uma experiência de uso eficiente, compreensível e adequada aos diferentes perfis de usuários do sistema. Como a plataforma envolve processos técnicos relacionados à inteligência artificial e análise ambiental, é necessário verificar se os usuários conseguem compreender as funcionalidades e interpretar corretamente os resultados apresentados.

Além disso, a avaliação permite identificar problemas de interação e usabilidade antes da implementação final do sistema, reduzindo dificuldades de uso, erros operacionais e possíveis interpretações incorretas das informações geradas pela IA. Também possibilita verificar se o fluxo do sistema é intuitivo e se a interface auxilia o usuário na tomada de decisão durante a escolha dos modelos de segmentação.

Outro ponto relevante é avaliar se as métricas técnicas e os resultados apresentados são comunicados de forma clara, facilitando tanto o uso por especialistas quanto por usuários com menor conhecimento técnico. Dessa forma, a avaliação contribui para melhorar a eficiência do sistema, aumentar a confiabilidade das análises realizadas e tornar a ferramenta mais acessível e adequada ao contexto de aplicação ambiental e acadêmica.

---

# E — Explorar as perguntas da avaliação

Para cada objetivo estabelecido, são definidas perguntas específicas que auxiliam na condução da avaliação e na análise dos resultados obtidos. Essas perguntas levam em consideração os perfis das personas e as atividades realizadas por cada tipo de usuário.

## Perguntas sobre Problemas na Interação e Interface

- O usuário consegue realizar o envio de imagens nos formatos (.tif, .png e .jpg) sem necessidade de orientação prévia? Quantos erros ou tentativas incorretas ocorrem durante essa tarefa?
- O feedback apresentado pelo sistema durante o processo de upload, como “aguardando”, “processando” e “concluído”, é suficientemente visível e compreensível para o analista ambiental?
- O usuário consegue identificar e selecionar o modelo de IA mais adequado (DeepLabV3+ ou V2) a partir das informações exibidas na tela de Seleção de Modelo?
- As métricas apresentadas pelo sistema, como precisão e velocidade de processamento, são compreendidas por usuários com menor conhecimento técnico, como o consultor ambiental privado e a gestora de políticas públicas?
- O recurso de Comparação Temporal pode ser ativado corretamente sem gerar ambiguidades? O usuário compreende quais informações ou imagens estão sendo comparadas?
- O histórico de processamentos disponível na tela Home permite que o usuário localize e retome atividades anteriores de maneira simples e eficiente?
- Quais elementos da interface provocam dúvidas, hesitação ou induzem o usuário a cometer erros durante a navegação e execução das tarefas?- 
- O usuário consegue compreender claramente qual deve ser a próxima ação a ser realizada em cada etapa do sistema?

## Perguntas sobre Apropriação de Tecnologia

- O consultor ambiental privado consegue realizar a exportação dos dados de cobertura vegetal de forma autônoma para utilização em laudos técnicos?
- A gestora de políticas públicas consegue compreender os gráficos e o resumo textual gerados pelo sistema para apoiar apresentações e discussões em reuniões?
- O sistema é percebido pelos usuários como uma solução mais eficiente ou vantajosa em relação às ferramentas utilizadas atualmente, como QGIS, ArcGIS e planilhas?
- O uso do sistema contribui para tornar as atividades dos usuários mais simples e menos cansativas mentalmente quando comparado ao fluxo de trabalho atual?

## Perguntas sobre Conformidade com Heurísticas

- O sistema fornece informações claras e contínuas sobre o andamento do processamento, permitindo que o usuário acompanhe o estado atual das operações realizadas?
- Os termos, mensagens e nomenclaturas utilizados na interface são compatíveis com o vocabulário e o contexto dos usuários da área ambiental?
- O usuário possui liberdade para cancelar, corrigir ou desfazer ações realizadas incorretamente, como alterar o modelo selecionado antes da conclusão do processamento?
- A interface mantém padronização visual e terminológica entre as diferentes telas e funcionalidades do sistema?
- O sistema adota mecanismos de prevenção de erros, como validação do formato de arquivos antes do envio das imagens?

## Perguntas sobre Comparação de Alternativas de Design

- Qual formato de apresentação das métricas técnicas, texto, tabela ou gráfico facilita mais a compreensão das informações pelos pesquisadores e demais usuários do sistema?
- A indicação visual de “Recomendado” no modelo DeepLabV3+ influencia a escolha do usuário durante a seleção do modelo de IA?
- Qual organização das informações na tela de Seleção de Modelo torna o processo de escolha mais rápido e intuitivo para os usuários?
- Os usuários demonstram maior confiança ao selecionar um modelo quando há explicações adicionais sobre precisão e velocidade?
- Qual alternativa de design reduz mais dúvidas e hesitações durante o fluxo de seleção e processamento das imagens?
- A forma como os resultados são exibidos permite identificar rapidamente as diferenças entre os modelos disponíveis?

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