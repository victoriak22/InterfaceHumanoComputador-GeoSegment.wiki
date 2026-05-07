# Framework DECIDE — GeoSegment AI
**Base teórica:** Preece et al. (2002) | Barbosa e Silva (2010)

---

## D — Determinar os objetivos da avaliação

Avaliar se analistas ambientais com diferentes níveis de experiência técnica conseguem, de forma eficiente e satisfatória, executar tarefas de segmentação semântica e comparação temporal no **GeoSegment AI**, identificando barreiras de interação e lacunas de compreensão dos modelos de IA disponíveis.

**Por que este objetivo é importante?**  
O GeoSegment AI é destinado a analistas ambientais, pesquisadores e gestores de políticas públicas que nem sempre possuem conhecimento técnico em deep learning. Uma interface que não comunica adequadamente suas funcionalidades pode comprometer a adoção da ferramenta e a qualidade das análises ambientais produzidas.

**Objetivos específicos:**

| Categoria | O que se quer descobrir |
|---|---|
| Apropriação da tecnologia | Os usuários completam o fluxo Upload → Modelo → Segmentação sem ajuda externa? |
| Problemas na interface | Quais barreiras surgem e com que frequência os usuários erram ou se perdem? |
| Alternativas de design | A terminologia técnica dos modelos é compreensível sem conhecimento prévio? |
| Conformidade com padrões | A interface segue heurísticas de usabilidade e padrões do domínio científico? |

---

## E — Explorar as perguntas a serem respondidas

Para cada objetivo definido, elaboramos perguntas específicas considerando o perfil dos usuários-alvo e suas atividades.

### Apropriação da tecnologia
- De que maneira os usuários realizam o fluxo de segmentação? Em que difere do planejado pelos designers?
- Quantos erros os usuários cometem ao selecionar o modelo? Em quanto tempo completam cada tarefa?
- O sistema é considerado útil para o trabalho de análise ambiental real dos usuários?
- O quanto os usuários são motivados a explorar novas funcionalidades da plataforma?
- Por que os usuários não incorporam o sistema no seu cotidiano profissional?

### Problemas na interação e interface
- O usuário consegue operar o sistema sem instrução prévia? Ele sabe o que fazer após cada etapa?
- Que parte da interface deixa o usuário insatisfeito ou inseguro? Onde ele abandona a tarefa?
- O usuário entende o que significa cada elemento — especialmente os modelos de IA disponíveis?
- O usuário consegue interpretar o Mapa de Detecção de Mudanças e as métricas exibidas?
- Quais barreiras dificultam ou impedem o usuário de alcançar seus objetivos?
- Com que frequência os problemas tendem a ocorrer? Qual é a gravidade desses problemas?

### Alternativas de design
- A descrição atual dos modelos (U-Net, DeepLabV3+, LULC-SegNet) é suficiente para uma escolha informada?
- O fluxo linear (Upload → Modelo → Resultado) é o mais adequado para os diferentes perfis de usuário?
- Qual alternativa de apresentação dos modelos seria mais fácil de aprender?

### Conformidade com padrões
- A interface segue os padrões de acessibilidade do W3C?
- Os termos utilizados seguem convenções estabelecidas no domínio de análise ambiental e SIG?

---

## C — Escolher os métodos de avaliação

Os métodos foram escolhidos considerando o prazo, os recursos disponíveis e o grau de conhecimento dos avaliadores.

### Método 1 — Avaliação Heurística (Inspeção)

| Item | Descrição |
|---|---|
| **Tipo** | Inspeção — sem participação de usuários |
| **Avaliadores** | 3 a 5 especialistas em IHC |
| **Referência** | 10 Heurísticas de Nielsen |
| **Quando** | Antes do teste com usuários |
| **Objetivo** | Identificar violações de heurísticas antecipadamente |

### Método 2 — Teste de Usabilidade com Usuários (Observação)

| Item | Descrição |
|---|---|
| **Tipo** | Observação com participação de usuários |
| **Participantes** | 5 a 8 usuários (analistas, pesquisadores e gestores) |
| **Modalidade** | Presencial ou remoto com screen sharing |
| **Protocolo** | Think-aloud — usuário verbaliza o que está pensando |
| **Tarefas** | 5 tarefas cobrindo os principais fluxos do sistema |

**Tarefas do teste:**
1. Fazer upload de uma imagem satelital e processar a segmentação com o modelo padrão
2. Escolher o modelo mais adequado para análise de uso do solo em área agrícola
3. Configurar e interpretar a Comparação Temporal entre Q4 2025 e Q1 2026
4. Localizar uma segmentação anterior no Histórico e identificar o modelo utilizado
5. Exportar o Mapa de Mudanças gerado na Comparação Temporal

### Método 3 — Questionário SUS (Investigação)

| Item | Descrição |
|---|---|
| **Tipo** | Investigação quantitativa |
| **Instrumento** | System Usability Scale — 10 itens em escala Likert 1–5 |
| **Quando** | Imediatamente após cada sessão de teste |
| **Resultado** | Pontuação de 0 a 100 comparável a benchmarks |

---

## I — Identificar e administrar as questões práticas

### Recrutamento de participantes

| Perfil | Quantidade | Critério |
|---|---|---|
| Analistas ambientais iniciantes | 3 | Experiência em análise de imagens, sem conhecimento de ML |
| Pesquisadores experientes em SIG | 3 | Usuários de ferramentas como QGIS ou ArcGIS |
| Gestores de políticas públicas | 2 | Consumidores de relatórios ambientais |

### Equipamentos e recursos necessários
- Computador com acesso ao GeoSegment AI
- Software de gravação de tela (ex: OBS ou Loom)
- Imagens satelitais de teste pré-selecionadas
- Formulários impressos ou digitais: TCLE, pré-teste, pós-teste (SUS)
- Roteiro de observação para o avaliador

### Cronograma

| Etapa | Atividade |
|---|---|
| Preparação | Elaborar roteiros, TCLE e materiais de apoio |
| Piloto | Realizar teste-piloto com 1 participante para ajustar o protocolo |
| Coleta | Sessões individuais de 45 a 60 minutos por participante |
| Análise | Interpretação, consolidação e relato dos resultados |

### Prazos e mão de obra
- Avaliação heurística: 2 avaliadores, 1 sessão de 2h + consolidação
- Testes com usuários: 1 avaliador condutor + 1 observador por sessão
- Orçamento: sem custo de software (ferramentas gratuitas); custo principal é tempo dos avaliadores

---

## D — Decidir como lidar com as questões éticas

Conforme Barbosa e Silva (2010), sempre que usuários são envolvidos numa avaliação, o avaliador deve tomar os cuidados éticos necessários. Os participantes devem ser **respeitados** e **não podem ser prejudicados** direta ou indiretamente — nem durante os experimentos, nem após a divulgação dos resultados.

### Cuidados a serem tomados

| Princípio | O que fazer |
|---|---|
| **Termo de consentimento (TCLE)** | Entregar e obter assinatura antes do início. Explicar objetivos, procedimentos e direito de desistir sem consequências |
| **Anonimato e privacidade** | Não vincular dados ao nome do participante nos relatórios. Gravações apenas com consentimento explícito |
| **Bem-estar durante o teste** | Deixar claro que o **sistema** está sendo avaliado, não o participante. Permitir pausas e desistência |
| **Uso dos dados** | Informar como os resultados serão utilizados. Dados usados apenas para fins acadêmicos |
| **Recrutamento ético** | Não pressionar participantes. Não oferecer recompensas que criem obrigação |
| **Proteção pós-avaliação** | Garantir que nenhum resultado identifique individualmente os participantes |

### Conteúdo mínimo do TCLE
- Identificação da pesquisa e dos responsáveis
- Objetivos do estudo
- Procedimentos que serão realizados
- Riscos e benefícios
- Garantia de sigilo e anonimato
- Direito de retirada a qualquer momento sem consequências

---

## E — Avaliar (Evaluate), interpretar e apresentar os dados

O avaliador deve estar atento a aspectos da avaliação antes de tirar conclusões e divulgar resultados.

### Aspectos a considerar

**Confiabilidade dos dados**  
Verificar se os resultados obtidos são consistentes — ou seja, se ao repetir o mesmo método nas mesmas circunstâncias, resultados semelhantes seriam obtidos. No GeoSegment AI, isso implica usar o mesmo conjunto de tarefas e o mesmo roteiro com todos os participantes.

**Validade interna**  
Verificar se o método de avaliação mede o que deveria medir, com rigor, evitando que os dados sejam distorcidos. Por exemplo: garantir que as tarefas do teste realmente representam o uso real do sistema, e não situações artificiais.

**Validade externa**  
Verificar até que ponto os resultados podem ser generalizados ou transferidos a um outro contexto semelhante. Os resultados obtidos com analistas ambientais de São Paulo são representativos de outros estados ou regiões?

**Validade ecológica**  
Verificar o quanto os materiais, métodos e ambiente de estudo se assemelham à situação real investigada. O teste em laboratório reflete o uso real do GeoSegment AI no ambiente de trabalho do analista?

### O relato dos resultados deve incluir
- Objetivos e escopo da avaliação
- Método de avaliação empregado
- Número e perfil dos participantes e avaliadores
- Sumário dos dados coletados (tabelas e gráficos)
- Relato da interpretação e análise dos dados
- Lista dos problemas encontrados com nível de severidade
- Planejamento para o reprojeto do sistema

---

## Referências

- BARBOSA, S. D. J.; SILVA, B. S. **Interação Humano-Computador**. Rio de Janeiro: Elsevier, 2010.
- PREECE, J.; ROGERS, Y.; SHARP, H. **Interaction Design: Beyond Human-Computer Interaction**. 2002.
