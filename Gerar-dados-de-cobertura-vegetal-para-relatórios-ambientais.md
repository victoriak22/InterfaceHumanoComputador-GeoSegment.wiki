## Modelo GOMS – Gerar dados de cobertura vegetal para relatórios ambientais

### GOAL 0: gerar dados de cobertura vegetal para relatórios ambientais

---

### GOAL 1: acessar o sistema

#### METHOD 1.A: acessar usando credenciais
*(SEL. RULE: usuário possui login e senha cadastrados)*

OP. 1.A.1: deslocar o cursor até o campo de login  
OP. 1.A.2: digitar nome de usuário ou e-mail  
OP. 1.A.3: deslocar o cursor até o campo de senha  
OP. 1.A.4: digitar senha de acesso  
OP. 1.A.5: clicar no botão “Entrar”  
OP. 1.A.6: verificar carregamento do dashboard do sistema  

#### METHOD 1.B: acessar histórico de análises
*(SEL. RULE: usuário deseja reutilizar ou revisar processamento anterior)*

OP. 1.B.1: acessar painel de histórico  
OP. 1.B.2: examinar lista de análises anteriores  
OP. 1.B.3: selecionar análise desejada  

---

### GOAL 2: carregar imagens da área de interesse

#### METHOD 2.A: carregar imagem local
*(SEL. RULE: imagem está armazenada no computador do usuário)*

OP. 2.A.1: deslocar cursor até botão “Selecionar imagem”  
OP. 2.A.2: clicar no botão esquerdo do mouse  
OP. 2.A.3: navegar até o diretório da imagem  
OP. 2.A.4: selecionar arquivo de imagem (ex.: ortofoto ou recorte de satélite)  
OP. 2.A.5: confirmar seleção do arquivo  
OP. 2.A.6: verificar pré-visualização da imagem carregada  

#### METHOD 2.B: substituir imagem enviada
*(SEL. RULE: usuário percebe erro ou deseja analisar outra área)*

OP. 2.B.1: clicar no botão “Substituir imagem”  
OP. 2.B.2: retornar ao seletor de arquivos  
OP. 2.B.3: repetir operações do METHOD 2.A  

---

### GOAL 3: executar segmentação automática

OP. 3.A.1: deslocar cursor até botão “Executar segmentação”  
OP. 3.A.2: clicar com botão esquerdo do mouse  
OP. 3.A.3: acompanhar barra de progresso do processamento  
OP. 3.A.4: examinar mensagem de conclusão da segmentação  

---

### GOAL 4: obter resultados da segmentação

OP. 4.A.1: abrir painel de resultados  
OP. 4.A.2: visualizar mapa segmentado  
OP. 4.A.3: aplicar zoom em regiões específicas da imagem  
OP. 4.A.4: verificar coerência das classes identificadas  

---

### GOAL 4.1: analisar estatísticas

#### METHOD 4.1.A: examinar estatísticas por classe
*(SEL. RULE: usuário precisa avaliar proporção das classes detectadas)*

OP. 4.1.A.1: acessar painel de estatísticas  
OP. 4.1.A.2: examinar percentuais de cada classe  
OP. 4.1.A.3: interpretar distribuição das classes de uso do solo  

#### METHOD 4.1.B: copiar dados para relatório
*(SEL. RULE: usuário precisa incluir dados em relatório técnico)*

OP. 4.1.B.1: selecionar tabela de estatísticas  
OP. 4.1.B.2: copiar valores exibidos  
OP. 4.1.B.3: inserir dados em planilha ou documento técnico  

---

### GOAL 5: exportar resultados

#### METHOD 5.A: exportar mapa segmentado
*(SEL. RULE: usuário precisa do mapa para relatório ambiental)*

OP. 5.A.1: clicar no botão “Exportar mapa”  
OP. 5.A.2: selecionar formato de saída (PNG ou GeoTIFF)  
OP. 5.A.3: confirmar download do arquivo  

#### METHOD 5.B: exportar estatísticas
*(SEL. RULE: usuário precisa dos dados para análise quantitativa)*

OP. 5.B.1: clicar no botão “Exportar estatísticas”  
OP. 5.B.2: selecionar formato de saída (CSV ou planilha)  
OP. 5.B.3: confirmar download do arquivo