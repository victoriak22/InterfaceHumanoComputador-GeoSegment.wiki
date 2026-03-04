# Modelo GOMS – Analisar uso do solo a partir de imagem aérea

---

## GOAL 0: analisar uso do solo a partir de imagem aérea

---

## GOAL 1: carregar imagem da área de interesse

### METHOD 1.A: carregar imagem local  
*(SEL. RULE: usuário possui a imagem salva no computador)*

- **OP. 1.A.1:** deslocar o cursor do mouse até o botão “Selecionar imagem”  
- **OP. 1.A.2:** clicar com o botão esquerdo do mouse  
- **OP. 1.A.3:** navegar até o diretório da imagem  
- **OP. 1.A.4:** selecionar arquivo no formato `.tiff` ou `.png`  
- **OP. 1.A.5:** confirmar seleção do arquivo  
- **OP. 1.A.6:** verificar pré-visualização da imagem carregada  

### METHOD 1.B: substituir imagem carregada  
*(SEL. RULE: usuário identifica erro ou deseja trocar a imagem)*

- **OP. 1.B.1:** clicar no botão “Cancelar/Substituir imagem”  
- **OP. 1.B.2:** retornar ao seletor de arquivos  
- **OP. 1.B.3:** repetir operações do METHOD 1.A  

---

## GOAL 2: configurar segmentação automática

### METHOD 2.A: configurar usando parâmetros padrão  
*(SEL. RULE: usuário não especialista ou deseja análise rápida)*

- **OP. 2.A.1:** examinar descrição resumida dos modelos disponíveis  
- **OP. 2.A.2:** selecionar modelo padrão (ex.: V0)  
- **OP. 2.A.3:** manter parâmetros de execução sugeridos pelo sistema  

### METHOD 2.B: configurar usando parâmetros personalizados  
*(SEL. RULE: usuário especialista ou deseja maior precisão)*

- **OP. 2.B.1:** selecionar modelo avançado (V1 ou V2)  
- **OP. 2.B.2:** ajustar parâmetros de execução  
- **OP. 2.B.3:** confirmar configurações escolhidas  

---

## GOAL 3: executar segmentação automática

### METHOD 3.A: executar processamento  
*(SEL. RULE: imagem carregada e configuração definida)*

- **OP. 3.A.1:** deslocar o cursor até o botão “Executar segmentação”  
- **OP. 3.A.2:** clicar com o botão esquerdo do mouse  
- **OP. 3.A.3:** acompanhar barra de progresso  
- **OP. 3.A.4:** examinar mensagem de conclusão do processamento  

---

## GOAL 4: visualizar resultados da segmentação

### METHOD 4.A: visualizar mapas lado a lado  
*(SEL. RULE: foco na interpretação espacial dos resultados)*

- **OP. 4.A.1:** abrir painel de visualização de mapas  
- **OP. 4.A.2:** ativar visualização lado a lado  
- **OP. 4.A.3:** aplicar zoom no mapa  
- **OP. 4.A.4:** alternar camadas de visualização  
- **OP. 4.A.5:** verificar coerência espacial da segmentação  

### METHOD 4.B: analisar estatísticas por classe  
*(SEL. RULE: foco em análise quantitativa do uso do solo)*

- **OP. 4.B.1:** acessar painel de estatísticas  
- **OP. 4.B.2:** examinar percentuais por classe  
- **OP. 4.B.3:** comparar distribuição das classes  
- **OP. 4.B.4:** interpretar resultados numéricos  

### GOAL 4.C: analisar estatísticas por histórico  
*(SEL. RULE: dados de múltiplas execuções ou períodos disponíveis)*

- **OP. 4.C.1:** selecionar período ou execução anterior  
- **OP. 4.C.2:** comparar variações nas classes de uso do solo  
- **OP. 4.C.3:** identificar tendências ou mudanças temporais  

---