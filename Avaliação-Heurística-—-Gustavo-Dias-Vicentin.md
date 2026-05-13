# Heurística 1 — Visibilidade do Status do Sistema

> **Definição:** O sistema deve sempre manter os usuários informados sobre o que está acontecendo, através de feedback apropriado em um tempo razoável.

---

## Tela: Home

**Status:** Atendida

**Justificativa:**  
A dashboard inicial apresenta informações organizadas em cards, permitindo que o usuário identifique rapidamente os projetos recentes e os modelos utilizados. O destaque visual da navegação lateral facilita a identificação da página atual dentro do sistema.

**Exemplo da aplicação:** menu lateral destacando a seção ativa e cards com informações resumidas das análises.

<img width="1488" height="665" alt="image" src="https://github.com/user-attachments/assets/5169d6ee-62c5-45c2-9e1d-6779956d0071" />

---

## Tela: Upload de Imagem

**Status:** Parcialmente Atendida

**Justificativa:**  
A interface informa ao usuário que nenhuma imagem foi enviada através do texto “Aguardando upload”. Entretanto, após selecionar o arquivo, o sistema não apresenta confirmação imediata do andamento do envio ou do processamento da imagem.

**Boa prática sugerida:**  
Adicionar feedback visual contínuo durante o upload, como spinner, barra de progresso ou mensagem dinâmica indicando o processamento do arquivo.

**Exemplo da aplicação:** área de upload com status inicial exibido, porém sem progresso visível durante o carregamento.

<img width="1433" height="632" alt="image" src="https://github.com/user-attachments/assets/dc8bf6ba-87bc-4534-9e5d-12a064554849" />

---

## Tela: Seleção de Modelo

**Status:** Atendida

**Justificativa:**  
Os modelos disponíveis possuem diferenciação visual clara quando selecionados. O sistema também atualiza automaticamente o botão principal conforme a escolha realizada, reforçando a percepção de estado atual.

**Exemplo da aplicação:** destaque verde no modelo selecionado e alteração do botão para refletir o modelo ativo.

<img width="1386" height="751" alt="image" src="https://github.com/user-attachments/assets/1bc90aeb-3c79-465a-84ab-45d00780cf91" />

---

## Tela: Comparação Temporal

**Status:** Atendida

**Justificativa:**  
Os resultados das análises são exibidos de maneira objetiva através de métricas, percentuais e indicadores visuais coloridos. O usuário consegue compreender rapidamente quais alterações foram detectadas pelo sistema.

**Exemplo da aplicação:** exibição de percentuais positivos e negativos relacionados às mudanças identificadas entre períodos analisados.

<img width="1387" height="806" alt="image" src="https://github.com/user-attachments/assets/0d38944c-5b1c-4c44-8850-0ad9b1a04708" />
<img width="1423" height="823" alt="image" src="https://github.com/user-attachments/assets/6083fdc3-c0ec-4e5a-8d8a-20b52f1be943" />

---

## Tela: Histórico

**Status:** Parcialmente Atendida

**Justificativa:**  
Embora os registros anteriores sejam apresentados em cards organizados com informações importantes, não existe indicação de carregamento ou atualização caso o histórico demore para ser exibido.

**Boa prática sugerida:**  
Adicionar skeleton loading ou mensagem de carregamento enquanto os registros históricos são recuperados.

**Exemplo da aplicação:** listagem de análises anteriores sem indicador de atualização da página.

<img width="1473" height="722" alt="image" src="https://github.com/user-attachments/assets/01ed724d-d362-4d52-9d14-78e9165793c0" />

---

## Tela: Sobre

**Status:** Atendida

**Justificativa:**  
A estrutura da página organiza o conteúdo em seções bem definidas, permitindo leitura contínua e entendimento do propósito do sistema. O menu lateral também auxilia na localização da seção atual.

**Exemplo da aplicação:** separação clara entre propósito, funcionalidades e tecnologias utilizadas.

<img width="1300" height="802" alt="image" src="https://github.com/user-attachments/assets/e337c93c-6184-424a-ba70-87ad590d556a" />