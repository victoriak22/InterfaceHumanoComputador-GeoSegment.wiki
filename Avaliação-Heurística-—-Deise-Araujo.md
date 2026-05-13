# Heurística 1 — Visibilidade do Status do Sistema

> **Definição:** O sistema deve sempre manter os usuários informados sobre o que está acontecendo, através de feedback apropriado em um tempo razoável.
>
> **Verificação:** Os usuários são mantidos informados sobre o progresso do sistema com apropriado feedback em um tempo razoável?

---

## Tela: Home

**Status:** Atendida

**Justificativa:**  
O menu lateral destaca em verde a seção ativa, mantendo o usuário sempre orientado sobre onde está no sistema. Os cards de segmentações recentes exibem nome do projeto, data e badge com o modelo utilizado, fornecendo visibilidade imediata do estado das análises disponíveis.

**Exemplo da aplicação:** menu lateral com item "Home" destacado em verde e cards com informações de status visíveis. 

<img width="1488" height="665" alt="image" src="https://github.com/user-attachments/assets/5169d6ee-62c5-45c2-9e1d-6779956d0071" /> 

---

## Tela: Upload de Imagem

**Status:** Parcialmente Atendida

**Justificativa:**  
O painel lateral exibe o status "Aguardando upload", informando o estado atual do sistema. No entanto, durante o carregamento do arquivo não há barra de progresso ou indicador visual contínuo, deixando o usuário sem feedback enquanto a imagem é enviada.

**Boa prática sugerida:**  
Adicionar barra de progresso visível na área de upload durante o carregamento do arquivo, com percentual ou animação indicando que o sistema está processando.

**Exemplo da aplicação:** painel direito com status "Aguardando upload" sem indicador de progresso durante o envio.

<img width="1433" height="632" alt="image" src="https://github.com/user-attachments/assets/dc8bf6ba-87bc-4534-9e5d-12a064554849" />

---

## Tela: Seleção de Modelo

**Status:** Atendida

**Justificativa:**  
O modelo selecionado é destacado visualmente com borda verde, deixando claro ao usuário qual opção está ativa. O botão de processamento atualiza seu rótulo dinamicamente para refletir o modelo escolhido (ex: "Processar com DeepLabV3+"), reforçando o feedback de estado de forma clara e imediata.

**Exemplo da aplicação:** card do modelo DeepLabV3+ com borda verde de seleção ativa e botão "Processar com DeepLabV3+" refletindo a escolha.

<img width="1386" height="751" alt="image" src="https://github.com/user-attachments/assets/1bc90aeb-3c79-465a-84ab-45d00780cf91" />

---

## Tela: Comparação Temporal

**Status:** Atendida

**Justificativa:**  
Os resultados são apresentados com indicadores visuais claros: cards coloridos com percentuais de mudança (+12,4% Expansão Urbana, -7,6% Desmatamento), período de tempo analisado, área total e área alterada. O usuário tem visibilidade completa do que foi processado e dos resultados gerados.

**Exemplo da aplicação:** cards de "Mudanças Detectadas" com percentuais, indicadores coloridos e métricas de área e período.

<img width="1387" height="806" alt="image" src="https://github.com/user-attachments/assets/0d38944c-5b1c-4c44-8850-0ad9b1a04708" />
<img width="1423" height="823" alt="image" src="https://github.com/user-attachments/assets/6083fdc3-c0ec-4e5a-8d8a-20b52f1be943" />
<img width="1412" height="855" alt="image" src="https://github.com/user-attachments/assets/a4f525bf-0e5f-44ee-8da6-b838f0b5e48a" />

---

## Tela: Histórico

**Status:** Atendida

**Justificativa:**  
Os cards exibem claramente as informações de cada análise: miniatura da imagem, nome do projeto, data de criação e badge com o modelo utilizado. O menu lateral destaca "Histórico" como seção ativa, orientando o usuário sobre onde está no sistema.

**Exemplo da aplicação:** grid de cards com miniaturas, nomes, datas e badges de modelo; menu lateral com "Histórico" em verde.

<img width="1473" height="722" alt="image" src="https://github.com/user-attachments/assets/01ed724d-d362-4d52-9d14-78e9165793c0" />

---

## Tela: Sobre

**Status:** Parcialmente Atendida

**Justificativa:**  
O menu lateral destaca "Sobre" como seção ativa. No entanto, para uma página com múltiplas seções (Propósito, Funcionalidades, Tecnologia), não há indicador de progresso de scroll ou âncora ativa que oriente o usuário sobre em qual parte do conteúdo está posicionado.

**Boa prática sugerida:**  
Adicionar navegação interna com âncoras destacadas e indicador da seção ativa conforme o usuário rola a página, similar a um sumário lateral fixo.

**Exemplo da aplicação:** menu lateral com "Sobre" destacado, sem indicador de seção ativa dentro da própria página.

<img width="1300" height="802" alt="image" src="https://github.com/user-attachments/assets/e337c93c-6184-424a-ba70-87ad590d556a" />

---
# Heurística 2 — Correspondência entre o Sistema e o Mundo Real

> **Definição:** O sistema deve falar a linguagem do usuário, utilizando palavras, conceitos e convenções familiares, seguindo a lógica do mundo real.
>
> **Verificação:** Os termos, ícones e fluxos utilizados são compreensíveis e próximos da realidade do usuário?

---

## Tela: Home

**Status:** Atendida

**Justificativa:**  
Os elementos apresentados utilizam linguagem clara e familiar ao contexto de sensoriamento remoto e análise ambiental, como “Segmentações Recentes”, “Projetos” e “Modelos”. Os cards organizam as informações de forma semelhante a painéis de monitoramento conhecidos pelos usuários.

**Exemplo da aplicação:** utilização de termos compreensíveis e organização visual semelhante a dashboards reais.

<img width="1488" height="665" alt="image" src="https://github.com/user-attachments/assets/5169d6ee-62c5-45c2-9e1d-6779956d0071" />

---

## Tela: Upload de Imagem

**Status:** Atendida

**Justificativa:**  
A área de upload utiliza metáforas visuais já conhecidas, como arrastar arquivos para envio (“drag and drop”), além de mensagens simples e diretas como “Selecione uma imagem”.

**Exemplo da aplicação:** área de upload com comportamento semelhante a serviços populares de armazenamento em nuvem.

<img width="1433" height="632" alt="image" src="https://github.com/user-attachments/assets/dc8bf6ba-87bc-4534-9e5d-12a064554849" />

---

## Tela: Seleção de Modelo

**Status:** Parcialmente Atendida

**Justificativa:**  
Embora os modelos estejam organizados visualmente, nomes técnicos como “DeepLabV3+” e “U-Net” podem não ser claros para usuários sem conhecimento em inteligência artificial.

**Boa prática sugerida:**  
Adicionar descrições simplificadas ou tooltips explicando a finalidade e diferença entre os modelos.

**Exemplo da aplicação:** nomes técnicos exibidos sem explicação complementar.

<img width="1386" height="751" alt="image" src="https://github.com/user-attachments/assets/1bc90aeb-3c79-465a-84ab-45d00780cf91" />

---

## Tela: Comparação Temporal

**Status:** Atendida

**Justificativa:**  
A apresentação dos resultados utiliza conceitos próximos da realidade do usuário, como porcentagens de alteração, períodos comparativos e indicadores de crescimento ou redução.

**Exemplo da aplicação:** exibição de métricas como “Expansão Urbana” e “Desmatamento” em formato visual intuitivo.

<img width="1387" height="806" alt="image" src="https://github.com/user-attachments/assets/0d38944c-5b1c-4c44-8850-0ad9b1a04708" />
<img width="1423" height="823" alt="image" src="https://github.com/user-attachments/assets/6083fdc3-c0ec-4e5a-8d8a-20b52f1be943" />
<img width="1412" height="855" alt="image" src="https://github.com/user-attachments/assets/a4f525bf-0e5f-44ee-8da6-b838f0b5e48a" />

---

## Tela: Histórico

**Status:** Atendida

**Justificativa:**  
A organização cronológica das análises segue uma lógica natural e familiar, semelhante a históricos encontrados em plataformas de arquivos e sistemas de monitoramento.

**Exemplo da aplicação:** cards exibindo data, imagem e modelo utilizado.

<img width="1473" height="722" alt="image" src="https://github.com/user-attachments/assets/01ed724d-d362-4d52-9d14-78e9165793c0" />

---

## Tela: Sobre

**Status:** Atendida

**Justificativa:**  
As informações institucionais e descrições de funcionalidades utilizam linguagem clara, explicando o propósito do sistema de forma acessível.

**Exemplo da aplicação:** seções organizadas em tópicos como “Propósito” e “Tecnologias”.

<img width="1300" height="802" alt="image" src="https://github.com/user-attachments/assets/e337c93c-6184-424a-ba70-87ad590d556a" />

---

# Heurística 3 — Controle e Liberdade do Usuário

> **Definição:** Os usuários devem ter liberdade para desfazer ações, cancelar operações e navegar sem dificuldades.
>
> **Verificação:** O sistema oferece formas claras de retornar, cancelar ou corrigir ações?

---

## Tela: Home

**Status:** Atendida

**Justificativa:**  
O menu lateral permite navegação rápida entre seções, oferecendo liberdade para alternar entre funcionalidades sem perder contexto.

**Exemplo da aplicação:** menu lateral fixo acessível durante toda a navegação.

<img width="1488" height="665" alt="image" src="https://github.com/user-attachments/assets/5169d6ee-62c5-45c2-9e1d-6779956d0071" />

---

## Tela: Upload de Imagem

**Status:** Parcialmente Atendida

**Justificativa:**  
O usuário pode selecionar novos arquivos facilmente, porém não há botão explícito para cancelar uploads em andamento.

**Boa prática sugerida:**  
Adicionar opção de cancelar envio e remover arquivo selecionado antes do processamento.

**Exemplo da aplicação:** ausência de botão de cancelamento durante upload.

<img width="1433" height="632" alt="image" src="https://github.com/user-attachments/assets/dc8bf6ba-87bc-4534-9e5d-12a064554849" />

---

## Tela: Seleção de Modelo

**Status:** Atendida

**Justificativa:**  
Os modelos podem ser alterados livremente antes do processamento, permitindo que o usuário revise sua escolha.

**Exemplo da aplicação:** troca de seleção entre modelos sem restrições.

<img width="1386" height="751" alt="image" src="https://github.com/user-attachments/assets/1bc90aeb-3c79-465a-84ab-45d00780cf91" />

---

## Tela: Comparação Temporal

**Status:** Parcialmente Atendida

**Justificativa:**  
Os resultados são apresentados corretamente, porém não há ação clara para desfazer comparações ou retornar rapidamente para nova análise.

**Boa prática sugerida:**  
Adicionar botão “Nova Comparação” ou “Voltar” visível na interface.

**Exemplo da aplicação:** ausência de atalhos diretos após visualização dos resultados.

<img width="1387" height="806" alt="image" src="https://github.com/user-attachments/assets/0d38944c-5b1c-4c44-8850-0ad9b1a04708" />
<img width="1423" height="823" alt="image" src="https://github.com/user-attachments/assets/6083fdc3-c0ec-4e5a-8d8a-20b52f1be943" />
<img width="1412" height="855" alt="image" src="https://github.com/user-attachments/assets/a4f525bf-0e5f-44ee-8da6-b838f0b5e48a" />

---

## Tela: Histórico

**Status:** Atendida

**Justificativa:**  
O usuário pode acessar análises anteriores e navegar livremente entre registros.

**Exemplo da aplicação:** histórico navegável com múltiplos projetos disponíveis.

<img width="1473" height="722" alt="image" src="https://github.com/user-attachments/assets/01ed724d-d362-4d52-9d14-78e9165793c0" />

---

## Tela: Sobre

**Status:** Atendida

**Justificativa:**  
A navegação pode ser interrompida ou alterada facilmente pelo menu lateral.

**Exemplo da aplicação:** possibilidade de sair da página a qualquer momento.

<img width="1300" height="802" alt="image" src="https://github.com/user-attachments/assets/e337c93c-6184-424a-ba70-87ad590d556a" />
