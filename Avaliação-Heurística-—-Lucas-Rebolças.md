# Heurística 1 — Visibilidade do Status do Sistema

> **Definição:** O sistema deve sempre manter os usuários informados sobre o que está acontecendo, através de feedback apropriado em um tempo razoável.
>
> **Verificação:** Os usuários são mantidos informados sobre o progresso do sistema com apropriado feedback em um tempo razoável?
---

## Tela: Home

**Status:** Parcialmente Atendida

**Justificativa:**  
A página inicial apresenta informações relevantes sobre análises recentes, porém não existe atualização automática ou indicação temporal de última sincronização dos dados exibidos.

**Boa prática sugerida:**  
Adicionar informação de “última atualização” ou atualização dinâmica dos cards.

<img width="1488" height="665" alt="image" src="https://github.com/user-attachments/assets/5169d6ee-62c5-45c2-9e1d-6779956d0071" />

---

## Tela: Upload de Imagem

**Status:** Atendida

**Justificativa:**  
A tela apresenta claramente o estado inicial do sistema e mantém a área de upload destacada visualmente. A disposição dos elementos permite ao usuário compreender rapidamente a ação esperada.

**Exemplo da aplicação:** área centralizada de upload com indicação textual do estado atual.

<img width="1433" height="632" alt="image" src="https://github.com/user-attachments/assets/dc8bf6ba-87bc-4534-9e5d-12a064554849" />

---

## Tela: Seleção de Modelo

**Status:** Atendida

**Justificativa:**  
O sistema fornece feedback imediato quando um modelo é selecionado, utilizando mudança de borda, contraste e atualização textual no botão principal.

**Exemplo da aplicação:** alteração visual instantânea após selecionar um modelo de segmentação.

<img width="1386" height="751" alt="image" src="https://github.com/user-attachments/assets/1bc90aeb-3c79-465a-84ab-45d00780cf91" />

---

## Tela: Comparação Temporal

**Status:** Parcialmente Atendida

**Justificativa:**  
Apesar dos resultados finais serem apresentados de forma clara, durante o processamento das comparações não há indicação do tempo restante ou do estágio atual da análise.

**Boa prática sugerida:**  
Exibir etapas do processamento, como “Comparando imagens”, “Gerando métricas” e “Finalizando análise”.

<img width="1387" height="806" alt="image" src="https://github.com/user-attachments/assets/0d38944c-5b1c-4c44-8850-0ad9b1a04708" />
<img width="1423" height="823" alt="image" src="https://github.com/user-attachments/assets/6083fdc3-c0ec-4e5a-8d8a-20b52f1be943" />
<img width="1412" height="855" alt="image" src="https://github.com/user-attachments/assets/a4f525bf-0e5f-44ee-8da6-b838f0b5e48a" />
<img width="1348" height="868" alt="image" src="https://github.com/user-attachments/assets/306f20c0-e479-40a7-8e61-d50c07ca2496" />
<img width="1408" height="867" alt="image" src="https://github.com/user-attachments/assets/24a29cd9-d9a2-44e0-bf53-299bd8e2ed80" />

---

## Tela: Histórico

**Status:** Atendida

**Justificativa:**  
Os registros anteriores apresentam miniaturas, datas e identificação dos modelos utilizados, oferecendo clareza sobre as análises realizadas anteriormente.

**Exemplo da aplicação:** cards organizados contendo resumo visual das análises salvas.

<img width="1473" height="722" alt="image" src="https://github.com/user-attachments/assets/01ed724d-d362-4d52-9d14-78e9165793c0" />

---

## Tela: Sobre

**Status:** Parcialmente Atendida

**Justificativa:**  
Embora a página possua conteúdo organizado, a navegação longa pode dificultar a percepção do posicionamento do usuário dentro da tela.

**Boa prática sugerida:**  
Adicionar menu interno fixo ou indicador de seção ativa durante a rolagem.

<img width="1300" height="802" alt="image" src="https://github.com/user-attachments/assets/e337c93c-6184-424a-ba70-87ad590d556a" />

---

# Heurística 2: Correspondência entre o Sistema e o Mundo Real

> **Definição:** O sistema deve falar a linguagem do usuário, utilizando palavras, conceitos e convenções familiares, seguindo a lógica do mundo real.
>
> **Verificação:** Os termos, ícones e fluxos utilizados são compreensíveis e próximos da realidade do usuário?

---

## Tela: Home

**Status:** Parcialmente Atendida

**Justificativa:**  
Embora a organização visual seja familiar, alguns termos utilizados podem não ser imediatamente compreendidos por usuários sem experiência em análise geoespacial.

**Boa prática sugerida:**  
Adicionar explicações rápidas ou glossário para termos mais específicos.

<img width="1488" height="665" alt="image" src="https://github.com/user-attachments/assets/5169d6ee-62c5-45c2-9e1d-6779956d0071" />

---

## Tela: Upload de Imagem

**Status:** Atendida

**Justificativa:**  
A interação de upload segue convenções conhecidas em aplicações web modernas, facilitando a adaptação do usuário ao sistema.

**Exemplo da aplicação:** área de drag and drop centralizada e intuitiva.

<img width="1433" height="632" alt="image" src="https://github.com/user-attachments/assets/dc8bf6ba-87bc-4534-9e5d-12a064554849" />

---

## Tela: Seleção de Modelo

**Status:** Parcialmente Atendida

**Justificativa:**  
Os nomes dos modelos são excessivamente técnicos e não explicam de forma prática qual resultado cada modelo entrega.

**Boa prática sugerida:**  
Apresentar exemplos de uso ou breve descrição funcional abaixo de cada modelo.

<img width="1386" height="751" alt="image" src="https://github.com/user-attachments/assets/1bc90aeb-3c79-465a-84ab-45d00780cf91" />

---

## Tela: Comparação Temporal

**Status:** Atendida

**Justificativa:**  
Os gráficos e indicadores seguem padrões próximos de relatórios ambientais profissionais, tornando os resultados compreensíveis visualmente.

**Exemplo da aplicação:** utilização de indicadores percentuais e comparação temporal entre períodos.

<img width="1387" height="806" alt="image" src="https://github.com/user-attachments/assets/0d38944c-5b1c-4c44-8850-0ad9b1a04708" />
<img width="1423" height="823" alt="image" src="https://github.com/user-attachments/assets/6083fdc3-c0ec-4e5a-8d8a-20b52f1be943" />
<img width="1412" height="855" alt="image" src="https://github.com/user-attachments/assets/a4f525bf-0e5f-44ee-8da6-b838f0b5e48a" />
<img width="1348" height="868" alt="image" src="https://github.com/user-attachments/assets/306f20c0-e479-40a7-8e61-d50c07ca2496" />
<img width="1408" height="867" alt="image" src="https://github.com/user-attachments/assets/24a29cd9-d9a2-44e0-bf53-299bd8e2ed80" />


---

## Tela: Histórico

**Status:** Parcialmente Atendida

**Justificativa:**  
Embora o histórico siga uma lógica cronológica familiar, a ausência de categorias ou filtros pode dificultar o entendimento em grandes volumes de análises.

**Boa prática sugerida:**  
Adicionar agrupamentos por data, projeto ou modelo utilizado.

<img width="1473" height="722" alt="image" src="https://github.com/user-attachments/assets/01ed724d-d362-4d52-9d14-78e9165793c0" />

---

## Tela: Sobre

**Status:** Parcialmente Atendida

**Justificativa:**  
Algumas descrições utilizam termos técnicos relacionados a inteligência artificial e sensoriamento remoto sem contextualização simplificada.

**Boa prática sugerida:**  
Adicionar explicações mais acessíveis para usuários sem conhecimento técnico.

<img width="1300" height="802" alt="image" src="https://github.com/user-attachments/assets/e337c93c-6184-424a-ba70-87ad590d556a" />

---

# Heurística 3: Controle e Liberdade do Usuário

> **Definição:** Os usuários devem ter liberdade para desfazer ações, cancelar operações e navegar sem dificuldades.
>
> **Verificação:** O sistema oferece formas claras de retornar, cancelar ou corrigir ações?
---

## Tela: Home

**Status:** Atendida

**Justificativa:**  
A presença do menu lateral fixo facilita a troca rápida entre páginas, permitindo que o usuário navegue livremente sem necessidade de retornar manualmente para a tela inicial.

**Exemplo da aplicação:** navegação contínua entre Home, Histórico e Upload.

<img width="1488" height="665" alt="image" src="https://github.com/user-attachments/assets/5169d6ee-62c5-45c2-9e1d-6779956d0071" />

---

## Tela: Upload de Imagem

**Status:** Parcialmente Atendida

**Justificativa:**  
O sistema permite substituir facilmente uma imagem enviada, porém não apresenta opção clara para cancelar o envio durante o processo.

**Boa prática sugerida:**  
Adicionar botão “Cancelar Upload” visível durante o envio da imagem.

<img width="1433" height="632" alt="image" src="https://github.com/user-attachments/assets/dc8bf6ba-87bc-4534-9e5d-12a064554849" />

---

## Tela: Seleção de Modelo

**Status:** Atendida

**Justificativa:**  
Os modelos podem ser alterados livremente antes da execução, garantindo flexibilidade ao usuário na tomada de decisão.

**Exemplo da aplicação:** troca instantânea entre modelos sem bloqueios.

<img width="1386" height="751" alt="image" src="https://github.com/user-attachments/assets/1bc90aeb-3c79-465a-84ab-45d00780cf91" />

---

## Tela: Comparação Temporal

**Status:** Parcialmente Atendida

**Justificativa:**  
Após visualizar os resultados, não existe ação rápida para iniciar uma nova comparação ou editar os parâmetros utilizados anteriormente.

**Boa prática sugerida:**  
Adicionar botão “Refazer Comparação” ou “Editar Análise”.

<img width="1387" height="806" alt="image" src="https://github.com/user-attachments/assets/0d38944c-5b1c-4c44-8850-0ad9b1a04708" />
<img width="1423" height="823" alt="image" src="https://github.com/user-attachments/assets/6083fdc3-c0ec-4e5a-8d8a-20b52f1be943" />
<img width="1412" height="855" alt="image" src="https://github.com/user-attachments/assets/a4f525bf-0e5f-44ee-8da6-b838f0b5e48a" />
---

## Tela: Histórico

**Status:** Atendida

**Justificativa:**  
O usuário pode acessar análises anteriores livremente, retornando entre registros sem restrições.

**Exemplo da aplicação:** histórico navegável com múltiplos cards acessíveis.

<img width="1473" height="722" alt="image" src="https://github.com/user-attachments/assets/01ed724d-d362-4d52-9d14-78e9165793c0" />

---

## Tela: Sobre

**Status:** Atendida

**Justificativa:**  
A navegação permanece acessível durante toda a leitura, permitindo saída imediata da página sem perda de contexto.

**Exemplo da aplicação:** menu lateral fixo durante navegação.

<img width="1300" height="802" alt="image" src="https://github.com/user-attachments/assets/e337c93c-6184-424a-ba70-87ad590d556a" />

---

