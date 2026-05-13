# Heurística 1 — Visibilidade do Status do Sistema

> **Definição:** O sistema deve sempre manter os usuários informados sobre o que está acontecendo, através de feedback apropriado em um tempo razoável.

---

## Tela: Home

**Status:** Parcialmente Atendida

**Justificativa:**  
A página inicial apresenta informações relevantes sobre análises recentes, porém não existe atualização automática ou indicação temporal de última sincronização dos dados exibidos.

**Boa prática sugerida:**  
Adicionar informação de “última atualização” ou atualização dinâmica dos cards.

---

## Tela: Upload de Imagem

**Status:** Atendida

**Justificativa:**  
A tela apresenta claramente o estado inicial do sistema e mantém a área de upload destacada visualmente. A disposição dos elementos permite ao usuário compreender rapidamente a ação esperada.

---

## Tela: Seleção de Modelo

**Status:** Atendida

**Justificativa:**  
O sistema fornece feedback imediato quando um modelo é selecionado, utilizando mudança de borda, contraste e atualização textual no botão principal.

---

## Tela: Comparação Temporal

**Status:** Parcialmente Atendida

**Justificativa:**  
Apesar dos resultados finais serem apresentados de forma clara, durante o processamento das comparações não há indicação do tempo restante ou do estágio atual da análise.

**Boa prática sugerida:**  
Exibir etapas do processamento, como “Comparando imagens”, “Gerando métricas” e “Finalizando análise”.

---

## Tela: Histórico

**Status:** Atendida

**Justificativa:**  
Os registros anteriores apresentam miniaturas, datas e identificação dos modelos utilizados, oferecendo clareza sobre as análises realizadas anteriormente.

---

## Tela: Sobre

**Status:** Parcialmente Atendida

**Justificativa:**  
Embora a página possua conteúdo organizado, a navegação longa pode dificultar a percepção do posicionamento do usuário dentro da tela.

**Boa prática sugerida:**  
Adicionar menu interno fixo ou indicador de seção ativa durante a rolagem.