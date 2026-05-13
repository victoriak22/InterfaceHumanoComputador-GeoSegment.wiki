# Heurística 1 — Visibilidade do Status do Sistema

> **Definição:** O sistema deve sempre manter os usuários informados sobre o que está acontecendo, através de feedback apropriado em um tempo razoável.

---

## Tela: Home

**Status:** Atendida

**Justificativa:**  
A dashboard inicial apresenta informações organizadas em cards, permitindo que o usuário identifique rapidamente os projetos recentes e os modelos utilizados. O destaque visual da navegação lateral facilita a identificação da página atual dentro do sistema.

**Exemplo da aplicação:** menu lateral destacando a seção ativa e cards com informações resumidas das análises.

---

## Tela: Upload de Imagem

**Status:** Parcialmente Atendida

**Justificativa:**  
A interface informa ao usuário que nenhuma imagem foi enviada através do texto “Aguardando upload”. Entretanto, após selecionar o arquivo, o sistema não apresenta confirmação imediata do andamento do envio ou do processamento da imagem.

**Boa prática sugerida:**  
Adicionar feedback visual contínuo durante o upload, como spinner, barra de progresso ou mensagem dinâmica indicando o processamento do arquivo.

---

## Tela: Seleção de Modelo

**Status:** Atendida

**Justificativa:**  
Os modelos disponíveis possuem diferenciação visual clara quando selecionados. O sistema também atualiza automaticamente o botão principal conforme a escolha realizada, reforçando a percepção de estado atual.

**Exemplo da aplicação:** destaque verde no modelo selecionado e alteração do botão para refletir o modelo ativo.

---

## Tela: Comparação Temporal

**Status:** Atendida

**Justificativa:**  
Os resultados das análises são exibidos de maneira objetiva através de métricas, percentuais e indicadores visuais coloridos. O usuário consegue compreender rapidamente quais alterações foram detectadas pelo sistema.

**Exemplo da aplicação:** exibição de percentuais positivos e negativos relacionados às mudanças identificadas entre períodos analisados.

---

## Tela: Histórico

**Status:** Parcialmente Atendida

**Justificativa:**  
Embora os registros anteriores sejam apresentados em cards organizados com informações importantes, não existe indicação de carregamento ou atualização caso o histórico demore para ser exibido.

**Boa prática sugerida:**  
Adicionar skeleton loading ou mensagem de carregamento enquanto os registros históricos são recuperados.

---

## Tela: Sobre

**Status:** Atendida

**Justificativa:**  
A estrutura da página organiza o conteúdo em seções bem definidas, permitindo leitura contínua e entendimento do propósito do sistema. O menu lateral também auxilia na localização da seção atual.