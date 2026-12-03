# ViaSentinela — Centro Inteligente de Monitoramento de Ativos

**Challenge 2026 — Motiva + FIAP | Sprint 01: pesquisa, análise e proposta**

| Identificação | Dados |
|---|---|
| Equipe | ViaSentinela |
| Integrante | Rafael Recalcatti Queiroz |
| RM | rm575953 |
| E-mail institucional | rm575953@fiap.com.br |
| Curso | Ciência da Computação — FIAP |
| Versão do documento | 1.0 — 03/12/2026 |

> **Escopo:** proposta acadêmica de um CMA, sem conexão com ativos reais. Todos os ativos, locais, medições, limites e resultados dos exemplos são simulados. A Sprint 01 entrega documentação; a implementação funcional está planejada para a Sprint 02. A solução não é um produto oficial da Motiva.

## Resumo da proposta

O ViaSentinela reúne cadastro, telemetria, testes funcionais, alarmes e histórico de manutenção para responder: **qual ativo precisa de atendimento primeiro, por qual motivo e com quais evidências?** A resposta combina um índice de saúde de 0 a 100, qualidade dos dados, criticidade operacional e sinais de degradação. Cada recomendação registra as entradas, a versão das regras e a decisão humana posterior.

A opção inicial é por regras transparentes e uma regressão simples para tendências. Um grande número de alarmes não será interpretado automaticamente como grande risco: episódios repetidos são consolidados, falhas funcionais têm precedência e a consequência operacional é avaliada separadamente. O sistema recomenda; o gestor autoriza a intervenção.

### Aprofundamentos escolhidos

| Frente | Opções escolhidas | Evidência neste documento |
|---|---|---|
| 1 — contexto e problema | A: análise de equipamentos; C: cenários operacionais | Cinco tipos de ativos e cinco cenários, incluindo normal, atenção e crítico. |
| 2 — base técnica e dados | A: estruturação; B: fluxograma; C: índice de saúde | Modelo de registros, exemplos JSON, fluxograma e cálculos para quatro ativos válidos. |
| 3 — arquitetura e decisão | A: diagnóstico/priorização; B: tendência; C: arquitetura | Regras ordenadas, regressão ilustrativa e diagrama de componentes. |

**Navegação:** [Frente 1](#1-frente-1--contexto-e-problema) · [Frente 2](#2-frente-2--base-técnica-e-organização-dos-dados) · [Frente 3](#3-frente-3--arquitetura-e-inteligência-de-decisão) · [Sprint 02](#5-plano-da-sprint-02) · [Referências](#8-referências)

## 1. Frente 1 — contexto e problema

### 1.1 Evidências e interpretação

O enunciado descreve informações espalhadas entre sistemas e planilhas, o que dificulta reconhecer degradação e organizar atendimentos [S1]. A presença desses equipamentos em operações reais é corroborada por publicação da Motiva Autoban de novembro de 2026: ela descreve monitoramento contínuo pelo CCO usando câmeras, analisadores de tráfego, estações meteorológicas e painéis [S2]. A Motiva Sorocabana explica que os PMVs recebem informações do CCO para comunicar condições de tráfego, ocorrências e obras [S3].

**Análise da proposta:** monitorar se o equipamento responde à rede é necessário, mas insuficiente. Uma câmera pode responder e fornecer imagem sem utilidade; um painel pode estar conectado e ter falha de exibição. O CMA precisa observar a função entregue, além da conectividade. Outra distinção essencial é entre falta de dado e falha confirmada: ausência de telemetria deve gerar investigação, nunca uma falsa indicação de saúde.

O objetivo não é substituir o CCO ou um sistema de ordens de serviço. É criar uma camada de apoio que associe condição técnica, contexto do trecho e evidências, tornando a fila de manutenção explicável.

### 1.2 Equipamentos, falhas, dados e impactos — opção A

As funções gerais abaixo partem do enunciado e das fontes S2/S3. Os modos de falha, sinais e consequências são **hipóteses de engenharia para esta proposta**, a validar com manuais dos modelos instalados e especialistas de manutenção. O exemplo de degradação visual de câmeras encontra suporte no manual do fabricante Axis [S4]. Não se pressupõe que todos os dispositivos disponibilizem todos os sensores.

| Ativo | Função na rodovia | Falhas possíveis | Dados a monitorar | Consequência da falha |
|---|---|---|---|---|
| CFTV — câmera | Apoiar observação do tráfego e verificação de ocorrências. | Perda de vídeo, lente suja, imagem desfocada, falha de alimentação ou movimentação PTZ. | Heartbeat, disponibilidade do fluxo, teste de imagem útil, temperatura quando disponível e alarmes de obstrução. | Redução da capacidade de verificar um incidente e orientar a resposta, sobretudo sem câmera alternativa. |
| PMV — painel de mensagens variáveis | Comunicar alertas e orientações enviadas pelo CCO. | Módulos de LED defeituosos, mensagem incorreta, falha de comunicação ou da fonte. | Confirmação de mensagem, autoteste dos módulos, comunicação, tensão e temperatura quando disponíveis. | Perda ou ambiguidade da orientação; maior impacto antes de um desvio ou ponto de decisão. |
| SAT — sistema de análise de tráfego | Medir fluxo e apoiar análise da circulação. | Sensor desalinhado, perda de contagens, dados congelados ou interrupção da comunicação. | Contagens por intervalo, velocidade, completude, repetição anormal de valores e comparação com referências. | Estimativas de tráfego menos confiáveis e pior identificação de mudanças operacionais. |
| SCA — estação meteorológica, conforme nomenclatura do enunciado | Apoiar conhecimento das condições ambientais do trecho. | Sensor descalibrado, obstrução, alimentação instável ou leitura travada. | Chuva, vento, temperatura, limites físicos por sensor, consistência temporal e data da calibração. | Menor confiabilidade dos alertas ambientais; especialmente relevante em trecho exposto a neblina ou chuva. |
| Callbox — comunicação de emergência | Permitir ao usuário solicitar assistência ao centro de atendimento. | Falha de áudio, botão, alimentação ou enlace. | Autoteste de áudio/circuito, integridade do botão, alimentação e teste controlado de chamada. | Dificuldade de pedir ajuda, especialmente quando há poucas alternativas de comunicação. |

O manual Axis documenta detecção de imagem obstruída, redirecionada, desfocada e subexposta. Também descreve limitações de cena e movimentação PTZ [S4]. **Decisão:** alertas visuais devem vir acompanhados do contexto de captura; uma câmera em movimento não deve ser tratada como defeituosa apenas porque a análise da imagem foi suspensa.

### 1.3 Estratégias de manutenção

| Estratégia | Gatilho | Exemplo proposto | Vantagem e limite |
|---|---|---|---|
| Corretiva | Defeito identificado; pode ser planejada ou emergencial. | Reparar a fonte de um PMV após diagnóstico. | Restaura a função, mas não antecipa o defeito já ocorrido. |
| Preventiva | Calendário ou uso definido. | Limpar lentes e verificar conexões em inspeções periódicas. | Organiza recursos; pode intervir cedo demais ou não captar degradação entre visitas. |
| Baseada em condição | Evidência atual de alteração. | Inspecionar câmera com perda persistente de qualidade. | Direciona inspeção ao estado observado; ainda não prevê o futuro. |
| Preditiva | Tendência ou modelo que estima comportamento futuro. | Antecipar inspeção diante de queda consistente do índice de saúde. | Pode gerar antecedência, mas depende de histórico confiável e validação. |

Base conceitual: IBM [S5, S6]. Neste trabalho, um limiar isolado é **diagnóstico por condição**, não prova de manutenção preditiva. A análise temporal é a primeira hipótese preditiva. Acompanhar continuamente permite perceber recorrência, separar evento transitório de degradação e verificar se a manutenção realmente restabeleceu a função.

### 1.4 Cenários operacionais — opção C

Os locais são fictícios, identificados como rodovia `SIM-001`. Os resultados completos aparecem nas seções 2.4 e 3.2.

| Cenário | Evidência simulada em 24 horas | Risco/impacto | Recomendação |
|---|---|---|---|
| Normal — CFTV-01, km 12 | 6 minutos de indisponibilidade histórica, 100/100 testes funcionais aprovados e 2 episódios de alarme; função atual normal. | Cobertura alternativa disponível, criticidade 2. | Monitorar e manter a preventiva; H = 93 e P4. |
| Atenção — PMV-01, km 20 | 24 minutos indisponíveis, 80/100 testes aprovados e 4 episódios; sem falha atual confirmada. | Orientação em acesso relevante, criticidade 4. | Programar diagnóstico de módulos/fonte; H = 75 e P3. |
| Crítico — CBX-01, km 28 | 96 minutos indisponíveis, 40/100 testes aprovados e 8 episódios; falha de áudio confirmada atualmente. | Comunicação de emergência sem alternativa próxima no cenário, criticidade 5. | Priorizar atendimento e avaliar contingência operacional com o CCO; H = 27 e P1. |
| Degradação antecipada — CFTV-02, km 35 | H atual = 84; histórico diário 96, 93, 90, 87, 84. | Sem cobertura alternativa em ponto crítico, criticidade 5. | Inspecionar no turno: ainda normal por H, mas P2 pela tendência. |
| Informação insuficiente — SAT-01, km 42 | Apenas 100 de 288 coletas válidas; último dado há 30 minutos. | Criticidade 3; não é possível concluir se o ativo está saudável. | Investigar aquisição/enlace; H não calculado, P3 pela regra de qualidade. |

**Conclusão da frente:** a mesma quantidade de alarmes pode ter significados diferentes conforme a função, redundância e evolução temporal. A manutenção deve proteger o serviço prestado, e não apenas reduzir uma contagem de eventos.

## 2. Frente 2 — base técnica e organização dos dados

### 2.1 Modelo de informação — opção A

O cadastro descreve o ativo; medições, ocorrências e manutenções descrevem acontecimentos ao longo do tempo. Separá-los evita sobrescrever o histórico a cada atualização.

| Entidade | Campos principais | Regra de organização |
|---|---|---|
| Ativo | `ativo_id`, tipo, fabricante/modelo, rodovia, km, sentido, latitude/longitude opcionais, instalação, horas de funcionamento, criticidade, justificativa, redundância e responsável. | ID único e estável. Coordenadas reais só após validação; exemplos usam `null`. |
| Medição | `medicao_id`, `ativo_id`, instante de origem UTC, instante de recebimento, métrica, valor, unidade, origem e qualidade. | Acrescentar registros; mesma métrica deve manter unidade consistente. |
| Ocorrência | ID, ativo, código, abertura/fechamento, severidade, status, evidência e `incidente_pai_id`. | Relacionar alarmes do mesmo evento e guardar a quantidade bruta para auditoria. |
| Inspeção/manutenção | ID, ativo, tipo, diagnóstico, ação, início/fim, responsável, peças e teste de retorno. | Histórico rastreável; não apagar eventos anteriores ao reparo. |
| Avaliação | ID, ativo, janela, Q, entradas agregadas, H, condição, C, L, R, prioridade, justificativa, versão de regras e data. | Guardar um retrato das entradas usadas, permitindo reproduzir a recomendação. |
| Decisão humana | ID da avaliação, responsável, aceite/recusa, justificativa, horário e referência à ordem de serviço. | Separar sugestão automática da autorização de atendimento. |

**Domínios e unidades:** tipo pertence a CFTV/PMV/SAT/SCA/CALLBOX; km é não negativo; criticidade é inteira de 1 a 5; percentual pertence a 0–100; indisponibilidade em minutos pertence a 0–1440 na janela de 24 horas; aprovados ≤ executados. Horários são armazenados em UTC e apresentados em `America/Sao_Paulo`. Localização deve incluir sentido, porque dois ativos podem ocupar o mesmo km em pistas distintas.

Os arquivos [ativos_simulados.json](dados/ativos_simulados.json), [avaliacoes_simuladas.json](dados/avaliacoes_simuladas.json) e [historico_cftv02.json](dados/historico_cftv02.json) materializam os exemplos. São dados de demonstração, não uma base fornecida pela Motiva.

Exemplo reduzido de cadastro:

```json
{
  "ativo_id": "PMV-01",
  "tipo": "PMV",
  "localizacao": {"rodovia": "SIM-001", "km": 20, "sentido": "Norte"},
  "criticidade": 4,
  "justificativa": "Orientação em acesso relevante; alternativa operacional limitada",
  "origem": "simulado"
}
```

### 2.2 Estruturas, busca, ordenação e atualização

No protótipo, o cadastro pode ser um dicionário indexado por `ativo_id`, enquanto históricos são listas de registros. Dicionários Python associam chaves únicas a valores [S7]. A hierarquia de navegação será **concessão → rodovia → trecho → ativo**; ela é uma organização conceitual e não exige construir uma árvore balanceada nesta Sprint.

| Operação | Proposta | Justificativa/limite |
|---|---|---|
| Buscar por ID | Consulta no dicionário. | Acesso médio O(1); não garante custo constante no pior caso. |
| Filtrar por tipo, rodovia ou condição | Busca linear na lista de avaliações atuais. | O(n), adequada a uma demonstração pequena. |
| Buscar por intervalo de tempo | Lista previamente ordenada ou índice `(ativo_id, instante)` no banco. | Busca binária é útil sobre dados ordenados; ordenar tem custo e não deve ser repetido sem necessidade. |
| Ordenar fila | Prioridade P1→P4; depois C decrescente; depois ocorrência mais antiga; por fim ID. | Critérios de desempate determinísticos e explicáveis. |
| Consultar histórico | SQL filtrado por ativo e período na Sprint 02. | Evita carregar toda a base; SQLite é suficiente para um protótipo local [S9]. |

`sorted()` cria uma lista ordenada, e `list.sort()` modifica a própria lista; a documentação Python também apresenta ordenação por múltiplas chaves [S8]. Na proposta, usa-se uma nova lista para preservar a coleção original. Não se promete escalabilidade de produção com a arquitetura mínima.

**Atualizações:** alterações cadastrais geram revisão com responsável/data. As medições são acrescentadas, com deduplicação por origem e ID do evento. Dado atrasado mantém seu instante de origem; uma reavaliação gera nova versão, sem reescrever silenciosamente a decisão antiga. Registros inválidos vão para uma fila de correção e não entram no cálculo.

### 2.3 Qualidade dos dados antes de inferir saúde

Hipótese do piloto: coleta a cada 5 minutos, portanto 288 oportunidades por ativo em 24 horas. Uma coleta válida pode registrar tanto funcionamento quanto falha; uma ausência de resposta sem confirmação é informação desconhecida.

`Q = 100 × coletas válidas / coletas esperadas`.

Para calcular H, exigem-se Q ≥ 90%, última coleta com idade ≤ 10 minutos, atributos obrigatórios presentes, valores dentro dos domínios e pelo menos um teste funcional na janela. Ativos com menos de 24 horas de cadastro ficam em estado de histórico insuficiente no piloto. Falha funcional **confirmada e ainda aberta** mantém sua precedência mesmo se a telemetria posterior for perdida.

Se a qualidade falhar e não existir falha confirmada aberta, a condição é **indeterminada** e H = `null`, nunca zero ou cem. A última avaliação válida pode ser exibida como histórica, com data, sem substituir o estado atual.

**Alarmes:** mensagens idênticas do mesmo ativo/código são agrupadas até um restabelecimento confirmado ou, sem esse registro, até 10 minutos de silêncio. Um novo episódio começa após esse intervalo. Causas comuns de rede são agrupadas no incidente pai. O total de mensagens brutas permanece disponível; o índice usa episódios relevantes consolidados, sem multiplicar retransmissões.

### 2.4 Índice de saúde — opção C

Propõe-se uma escala **H = 100 para melhor condição observada; H = 0 para pior condição**. Todos os fatores são penalidades de 0 a 100 na mesma janela móvel de 24 horas:

```text
D = 100 × min(minutos_indisponiveis_confirmados / 120, 1)
F = 100 × (1 - testes_funcionais_aprovados / testes_funcionais_executados)
A = 100 × min(episodios_de_alarme_relevantes / 10, 1)

H = max(0, min(100, 100 - (0,40×D + 0,35×F + 0,25×A)))
```

O componente D é uma penalidade saturada, **não o percentual de indisponibilidade do dia**. O teto de 120 minutos torna duas horas de interrupção expressivas no índice do piloto. O teste funcional verifica o serviço: imagem utilizável no CFTV, exibição/autoteste no PMV e áudio/circuito no Callbox. Testes de laboratório simulados podem ser frequentes; em operação, a cadência deverá ser acordada para não gerar chamadas indevidas ou interromper serviços.

**Justificativa dos pesos:** disponibilidade e função somam 75%, pois o serviço útil importa mais que o volume de alarmes. Os limites de 120 minutos, dez episódios e os pesos são hipóteses acadêmicas, não padrões da Motiva ou exigências contratuais. D e F podem estar correlacionados; antes de uso real, verificar dupla penalização e ajustar pesos por família de equipamento. O mesmo índice não demonstra igual risco físico em tecnologias diferentes.

| Ativo | Min. indisponíveis | Testes aprov./exec. | Episódios | D | F | A | Penalidade | H |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| CFTV-01 | 6 | 100/100 | 2 | 5 | 0 | 20 | 2 + 0 + 5 = 7 | **93** |
| PMV-01 | 24 | 80/100 | 4 | 20 | 20 | 40 | 8 + 7 + 10 = 25 | **75** |
| CBX-01 | 96 | 40/100 | 8 | 80 | 60 | 80 | 32 + 21 + 20 = 73 | **27** |
| CFTV-02 | 12 | 80/100 | 2 | 10 | 20 | 20 | 4 + 7 + 5 = 16 | **84** |
| SAT-01 | Desconhecido | Sem teste válido | Desconhecido | — | — | — | Qualidade insuficiente | **Não calculado** |

Classificação pelo valor não arredondado: **normal se H ≥ 80; atenção se 50 ≤ H < 80; crítica se H < 50**. O painel arredonda apenas para exibição. Uma falha funcional confirmada força condição crítica, independentemente do índice.

Indicadores complementares propostos:

| Indicador | Definição e interpretação |
|---|---|
| Disponibilidade observada | `100 × minutos confirmados em operação / minutos com estado conhecido`. Exibir junto da cobertura temporal; intervalos desconhecidos não são considerados disponíveis. |
| Cobertura temporal | `100 × minutos com estado conhecido / 1440`. Difere de Q, que mede completude das coletas. |
| MTTR | Soma das durações de reparos concluídos / número de reparos concluídos no período. Sem reparos, resultado não aplicável. |
| Recorrência | Número de episódios do mesmo código por ativo em 7 dias, depois da deduplicação. |
| Tendência | Variação estimada de H em pontos por dia, com período e qualidade dos dados. |
| Efetividade das recomendações | Proporção das recomendações verificadas em campo que confirmaram problema relevante. Requer validação humana; ainda não medida. |

### 2.5 Processamento, funções e fluxograma — opção B

![Fluxograma de classificação, com precedência da falha confirmada e controle de qualidade](imagens/fluxograma.png)

*Figura 1 — Fluxo proposto, elaborado para este trabalho. Os limiares são hipóteses do piloto.*

Pseudocódigo para orientar a próxima Sprint:

```text
para cada ativo cadastrado:
    registros = consultar_janela(ativo, ultimas_24_horas)
    qualidade = validar_e_consolidar(registros)
    falha_aberta = consultar_falha_confirmada(ativo)
    H = calcular_saude(registros) se qualidade.apta, senao NULO

    se falha_aberta:
        condicao = CRITICA
        prioridade = P1 se criticidade >= 4, senao P2
    senao se qualidade nao apta:
        condicao = INDETERMINADA
        prioridade = P2 se criticidade >= 4, senao P3
    senao:
        condicao = classificar(H)
        tendencia = analisar_historico_valido(ativo)
        L = definir_nivel_de_evidencia(condicao, tendencia)
        R = L * criticidade
        prioridade = classificar_risco(R)
    registrar_avaliacao_e_motivos()
ordenar_fila_por_prioridade_criticidade_antiguidade_id()
```

Funções isolam validação, indicadores, tendência e decisão. Condicionais tornam a precedência explícita; repetições processam os registros; a decomposição permite testar os limites 50/80, a qualidade e os casos de exceção. O pseudocódigo é uma especificação, não uma alegação de sistema implementado.

## 3. Frente 3 — arquitetura e inteligência de decisão

### 3.1 Arquitetura e fluxo de informações — opção C

![Arquitetura do CMA, da aquisição à decisão humana e ao retorno da manutenção](imagens/arquitetura.png)

*Figura 2 — Arquitetura proposta. Integrações com dispositivos reais são futuras e dependem de autorização e documentação técnica.*

| Camada | Responsabilidade | Entrada → saída |
|---|---|---|
| Aquisição | Receber JSON/CSV simulado; futuramente adaptar APIs/telemetria dos fabricantes. | Dados da origem → eventos identificados e datados. |
| Qualidade e normalização | Validar unidade, horário, duplicação e completude; consolidar alarmes. | Eventos → registros válidos ou fila de correção. |
| Persistência | Manter cadastro, observações, ocorrências e manutenções sem perder histórico. | Registros → base consultável e auditável. |
| Análise | Calcular H, qualidade, disponibilidade e tendências. | Janelas de dados → indicadores com contexto. |
| Decisão | Aplicar exceções, condição, criticidade e matriz ordinal. | Indicadores + contexto → prioridade e justificativa. |
| Apresentação | Exibir fila, comparações, localização, série temporal e detalhes da decisão. | Recomendações → painel do gestor. |
| Retorno operacional | Registrar aceite, inspeção, diagnóstico real e teste de retorno. | Ação humana → histórico e avaliação da regra. |

**Escolha técnica:** Python, JSON e SQLite para protótipo local; Streamlit para o painel. SQLite dispensa um servidor separado e permite uma evolução futura de armazenamento [S9]. Streamlit oferece recursos de mapa com latitude/longitude [S10]. Ingestão em tempo real, integração com ordens de serviço e infraestrutura distribuída ficam fora do MVP, pois primeiro é necessário demonstrar consistência do diagnóstico.

O protótipo começa com importação manual e processamento sob demanda. A cada nova execução, recalcula a janela de 24 horas e mantém avaliações anteriores. A cadência operacional de cinco minutos é uma premissa de modelagem, não um coletor já implantado.

### 3.2 Condição, criticidade e prioridade — opção A

**Condição** responde “como o ativo está?”. **Criticidade C** responde “qual seria a consequência da perda de sua função neste contexto?”. A criticidade é aprovada pelo responsável operacional, com justificativa e revisão quando houver mudança de redundância, tráfego ou função do trecho.

| C | Referência para classificação contextual |
|---:|---|
| 1 | Função auxiliar, com alternativa disponível e baixo impacto imediato. |
| 2 | Monitoramento local com cobertura alternativa efetiva. |
| 3 | Impacto operacional relevante, com contingência viável. |
| 4 | Função importante de orientação ou observação, com alternativa limitada. |
| 5 | Função essencial à resposta ou à percepção do risco, sem alternativa eficaz no cenário. |

Um Callbox não recebe C = 5 automaticamente, nem toda câmera recebe C = 2. O local e a existência de alternativas justificam os exemplos. Não se utilizam os números como estimativa monetária de consequências.

**Nível de evidência L**, usado como aproximação ordinal de propensão à degradação:

- L = 3: condição crítica pelo índice.
- L = 2: condição de atenção **ou** tendência de degradação válida, mesmo com H normal.
- L = 1: H normal, sem tendência adversa válida identificada.

`R = L × C`, de 1 a 15. **R não é probabilidade de falha e L não é um modelo probabilístico calibrado.** É uma matriz de triagem. Uma probabilidade futura exige falhas rotuladas, horizonte definido e validação em dados não usados no ajuste.

| Regra, na ordem aplicada | Prioridade e ação recomendada |
|---|---|
| Falha funcional confirmada e aberta | P1 se C ≥ 4; P2 se C ≤ 3. Restaurar função e avaliar contingência. |
| Sem falha confirmada, mas qualidade insuficiente | P2 se C ≥ 4; P3 se C ≤ 3. Investigar observabilidade; condição indeterminada. |
| R ≥ 12 | P1 — triagem imediata pelo gestor e priorização do atendimento. |
| 9 ≤ R < 12 | P2 — inspeção prioritária no turno. |
| 4 ≤ R < 9 | P3 — programar diagnóstico/manutenção na próxima janela adequada. |
| R < 4 | P4 — acompanhar e manter a rotina preventiva. |

Os tempos são **propostas de organização do piloto**, não SLAs contratuais nem garantia de deslocamento. A execução depende de segurança de acesso, equipe, peças e decisão do CCO. Nenhuma regra envia mensagens a PMVs, desliga dispositivos ou aciona equipes automaticamente.

| Ativo | Q | H/condição | C | L | R | Resultado e motivo |
|---|---:|---|---:|---:|---:|---|
| CFTV-01 | 100% | 93 / normal | 2 | 1 | 2 | P4: boa condição e alternativa de cobertura. |
| PMV-01 | 100% | 75 / atenção | 4 | 2 | 8 | P3: sinais de degradação, sem falha atual confirmada. |
| CBX-01 | 100% | 27 / crítica | 5 | 3 | 15 | P1: regra de falha confirmada; R também seria 15. |
| CFTV-02 | 100% | 84 / normal | 5 | 2 | 10 | P2: tendência adversa válida em função essencial. |
| SAT-01 | 34,72% | Indeterminada | 3 | — | — | P3: investigar falta de dados; R não calculado. |

**Exemplo de rastreabilidade:** a avaliação `AV-CFTV02-001` associa H = 84, série de cinco dias, inclinação -3, previsão de 78 em dois dias, C = 5, regra `TEND-01`, versão `1.0` e resultado P2. O gestor consegue entender a recomendação sem acessar o código. A confirmação ou recusa deve incluir motivo; o campo fica “pendente” nos exemplos.

Para reduzir alternância, um diagnóstico de falha só é encerrado após teste de retorno registrado. Mudanças de H podem ser apresentadas a cada avaliação, mas notificações repetidas do mesmo incidente são consolidadas; não se gera uma nova ordem a cada coleta.

### 3.3 Tendência e regressão simples — opção B

A regressão de mínimos quadrados ajusta os parâmetros para reduzir a soma dos erros ao quadrado [S11]. Aqui, x é o número de dias desde o início da série e y é o H diário, calculado com a mesma regra e uma janela de 24 horas por ponto.

```text
a = soma((x - media_x) × (y - media_y)) / soma((x - media_x)²)
b = media_y - a × media_x
H_estimado(x) = a × x + b
```

Para CFTV-02: x = [0, 1, 2, 3, 4] e H = [96, 93, 90, 87, 84]. As médias são 2 e 90; o numerador é -30 e o denominador é 10. Portanto, **a = -3 pontos/dia e b = 96**. Em x = 6, dois dias após a última observação, H estimado = 78. A reta alcançaria H = 80 em x ≈ 5,33, mas isso indica cruzamento do limite de atenção, **não data prevista de falha física**.

![Histórico simulado de saúde e extrapolação de dois dias](imagens/tendencia.png)

*Figura 3 — Série sintética, sem ruído, criada para conferir o cálculo; não representa desempenho preditivo comprovado.*

Regra `TEND-01`: no mínimo cinco pontos diários válidos e consecutivos, mesmo modelo do índice e nenhuma manutenção entre eles; inclinação ≤ -2 pontos/dia **e** H projetado em dois dias < 80. Nessas condições, L é pelo menos 2. Se houver poucos pontos, lacuna ou mudança de regra, a tendência fica indisponível e o painel explica o motivo. Ausência de tendência calculável não prova estabilidade.

O exemplo tem R² = 1 porque foi construído como reta; isso não valida previsão real. Na Sprint 02, comparar previsões com os dias seguintes, sem misturar futuro ao treino, e usar como referência a persistência do último valor. Após manutenção, iniciar um novo segmento. Limitar a projeção ao horizonte de dois dias e marcar qualquer extrapolação. Ainda não há dados para estimar ganho financeiro, antecedência real ou redução de falhas.

### 3.4 Painel operacional proposto

![Esboço do painel com fila priorizada, comparação de saúde e localização esquemática](imagens/painel.png)

*Figura 4 — Mockup estático da proposta, não captura de um sistema funcional. A localização é um corredor fictício e não um mapa real.*

| Visualização | Conteúdo e decisão apoiada |
|---|---|
| Resumo | Total de ativos, P1/P2 e quantidade sem informação confiável; valores sempre acompanhados do instante da avaliação. |
| Fila de manutenção | Prioridade, ativo, condição, C, H, qualidade, motivo e tempo do incidente. Permite decidir o próximo atendimento. |
| Comparação de saúde | Barras de H por ativo; indeterminados aparecem em cinza com “sem dado”, nunca como barra de zero. |
| Tendência | Linha histórica e projeção tracejada, mostrando janela, inclinação e limites da extrapolação. |
| Localização | Na versão futura, mapa de coordenadas validadas; quando ausentes, lista por rodovia/km/sentido. O protótipo usa somente a localização simulada. |
| Detalhe rastreável | Dados de origem, episódios agrupados, histórico de manutenção, versão da regra e decisão humana. |

Filtros: rodovia, tipo, prioridade, criticidade e período. Cores vêm acompanhadas de texto/ícones para não depender só da percepção de cor. O usuário pode exportar a fila, registrar a análise e abrir o histórico; uma ordem de serviço exigirá confirmação explícita do responsável na futura integração.

## 4. Papel da análise computacional e da IA

A análise computacional transforma registros dispersos em comparações consistentes, indicadores e recomendações reproduzíveis. Na primeira versão, as regras são determinísticas e a regressão é um modelo estatístico simples. **Não há um modelo de IA treinado, integração com sensores ou painel funcional entregue nesta Sprint.**

Evoluções possíveis: detecção de padrões de degradação com histórico rotulado; classificação de imagens em equipamentos compatíveis; resumo de ocorrências em linguagem natural. A última opção deve citar os registros usados e não alterar prioridade, inventar causas ou determinar ações por conta própria. Modelos mais complexos só serão considerados se superarem uma referência simples em validação temporal.

**Uso de IA na elaboração:** este material foi preparado com assistência de IA para pesquisa, organização, formulação inicial e revisão. As fontes públicas utilizadas estão identificadas; os cenários e critérios são propostas acadêmicas, não resultados de entrevistas ou validação com a Motiva. Cabe ao integrante revisar as decisões e estar apto a explicar o cálculo e os limites da solução, conforme orientação do Challenge.

### Segurança, limites e validação de campo

- Não publicar credenciais, endereços internos, vídeos de usuários nem localização real de ativos restritos. Os exemplos contêm apenas dados sintéticos.
- Em uma implantação real, separar permissões de leitura, cadastro e aprovação; manter registro das alterações e cópias de segurança.
- Acesso a dispositivos deve ser autorizado e inicialmente apenas de leitura. APIs e sensores disponíveis variam entre fabricantes.
- Validar criticidade, limites e testes funcionais com operação/manutenção antes do piloto. Não atribuir exigências regulatórias às regras propostas.
- Uma indisponibilidade compartilhada de enlace pode gerar muitos alertas; registrar a causa comum antes de sugerir a substituição de vários equipamentos.

## 5. Plano da Sprint 02

**Objetivo:** entregar um protótipo local que importe a base simulada, calcule indicadores, explique a fila e apresente um painel. A sequência abaixo é um plano de trabalho, não um cronograma aprovado pela FIAP ou pela Motiva.

| Ordem | Entrega planejada | Tecnologia | Critério de aceite |
|---:|---|---|---|
| 1 | Cadastro e importação dos cinco cenários. | Python, JSON, SQLite. | Rejeitar ID repetido, datas inválidas e valores fora dos domínios; manter origem e horário. |
| 2 | Validação, consolidação de alarmes e cálculo de Q/H. | Funções Python e biblioteca padrão. | Reproduzir H = 93, 75, 27, 84 e H nulo no caso de informação insuficiente. |
| 3 | Classificação e prioridade rastreável. | Condicionais, listas e dicionários. | Reproduzir P4, P3, P1, P2, P3; falha confirmada deve prevalecer mesmo com H alto. |
| 4 | Tendência de H e projeção curta. | Cálculo explícito de mínimos quadrados. | Obter a = -3, b = 96 e previsão 78; não prever com dados insuficientes ou após manutenção sem novo segmento. |
| 5 | Painel, filtros e histórico. | Streamlit; gráficos simples; mapa somente com coordenadas validadas. | Visualizar os cinco ativos, falta de dados, comparação, tendência e justificativa individual. |
| 6 | Testes, demonstração e revisão da documentação. | unittest, Git e GitHub. | Testes de limites/exceções aprovados e execução reproduzível a partir do README. |

**Fora do MVP:** controle remoto de equipamentos, abertura automática de ordens, integração corporativa, classificação de vídeo e aprendizado supervisionado. A evolução para múltiplos usuários/produção exigirá rever armazenamento, disponibilidade, autenticação e integração.

### Plano mínimo de verificação

| Caso | Resultado esperado |
|---|---|
| H = 80 e H = 50 | Normal e atenção, respectivamente. |
| H = 49,99 | Crítica; o arredondamento visual não muda a regra. |
| Q = 90% e dado com idade 10 min | Aptos, se todos os demais requisitos forem satisfeitos. |
| Q abaixo de 90%, dado acima de 10 min ou zero testes | H nulo; condição indeterminada, salvo falha confirmada aberta. |
| H = 95, C = 5 e falha confirmada | Crítica/P1 pela exceção, mesmo com índice alto. |
| H nulo, C = 5 e falha confirmada | Crítica/P1; falta de telemetria não apaga a falha aberta. |
| Cem mensagens de um mesmo episódio | Um episódio no fator A; cem mensagens brutas na auditoria. |
| Dois ativos empatados em prioridade e C | Ordenar pela ocorrência mais antiga; persistindo empate, pelo ID. |
| Apenas quatro pontos ou manutenção no meio da série | Não produzir sinal de tendência válido. |

Metas de validação futura: medir falsos alertas, problemas confirmados, tempo de triagem e completude. Comparar o piloto a uma fila baseada apenas em quantidade de alarmes, usando o mesmo conjunto de casos revisados. Não há melhoria percentual demonstrada nesta entrega.

## 6. Decisões justificadas e questões abertas

| Decisão | Motivo | O que precisa ser validado |
|---|---|---|
| Índice simples e explicável | Permite conferir cada contribuição e discutir os critérios. | Pesos, saturação e diferenças entre famílias de ativos. |
| Qualidade separada de saúde | Evita que ausência de telemetria aparente bom funcionamento. | Cadência de coleta e tolerância a atrasos por dispositivo. |
| Criticidade contextual | Representa a consequência operacional, além da avaria técnica. | Redundância e alternativas reais em cada trecho. |
| Falha confirmada com precedência | Impede que uma média diária oculte um defeito atual relevante. | Evidências e autoridade necessárias para confirmar/encerrar falhas. |
| Regressão antes de IA complexa | Cria uma referência simples e auditável. | Quantidade de histórico, estabilidade e erro fora da amostra. |

Perguntas para a Motiva em uma próxima interação: quais APIs e alarmes estão disponíveis? Como são registrados início/fim de indisponibilidade? Quais critérios de severidade e atendimento já existem? Como validar uma alternativa de cobertura? Quais testes podem ser executados sem interferir na operação? A apresentação oficial citada no enunciado não foi disponibilizada; não se afirma ter consultado esse material.

## 7. Organização e entrega

```text
README.md                       Documento central da Sprint 01
imagens/arquitetura.png          Componentes e fluxos do CMA
imagens/fluxograma.png           Classificação e exceções
imagens/tendencia.png            Exemplo de regressão
imagens/painel.png               Mockup estático do painel
dados/ativos_simulados.json      Cadastro fictício dos ativos
dados/avaliacoes_simuladas.json  Entradas e resultados esperados
dados/historico_cftv02.json       Série diária sintética
```

Para avaliar esta Sprint, basta ler este README e consultar suas imagens e exemplos. Nenhuma instalação é necessária. Os arquivos JSON representam o contrato inicial dos dados; não substituem a documentação.

**Entregável no portal da FIAP:** arquivo `.txt` contendo o link deste repositório. O README e as imagens ficam no GitHub. Nesta atividade, o documento solicitado para anexar não é um PDF.

## 8. Referências

Fontes consultadas em **03/12/2026**. Os links abaixo apontam para fontes primárias: empresa operadora, fabricante e documentação técnica. As fórmulas de H, a matriz de prioridade e os cenários são propostas deste projeto; não foram apresentados como padrões das fontes.

- **[S1] FIAP / Motiva.** *Challenge 2026 — Motiva + FIAP: enunciado da Sprint 01.* Texto fornecido pelo estudante. Fonte dos requisitos; sem URL pública fornecida.
- **[S2] Motiva Autoban.** *Feriado da Consciência Negra: mais de 2,1 milhões de veículos devem circular pelas rodovias da Motiva Autoban*. 16 nov. 2026. Evidência do uso de CFTV, SAT, estações meteorológicas e PMVs na operação. [Consultar publicação](https://rodovias.motiva.com.br/autoban/noticias/2026/novembro/feriado-da-consciencia-negra--mais-de-2-1-milhoes-de-veiculos-de/).
- **[S3] Motiva Sorocabana.** *Motiva Sorocabana implanta novos painéis de mensagens variáveis em rodovias do interior paulista*. 29 abr. 2026. Função dos PMVs e integração com o CCO. [Consultar publicação](https://rodovias.motiva.com.br/sorocabana/noticias/2026/abril/motiva-sorocabana-implanta-novos-paineis-de-mensagens-variaveis-/).
- **[S4] Axis Communications.** *AXIS Image Health Analytics — User manual*. Tipos de degradação visual e limitações da análise. [Consultar manual](https://help.axis.com/en-us/axis-image-health-analytics).
- **[S5] IBM.** *Preventive maintenance vs. predictive maintenance*. Diferenças entre abordagens de manutenção. [Consultar artigo](https://www.ibm.com/think/topics/predictive-vs-preventive-maintenance).
- **[S6] IBM.** *What is corrective maintenance?* 22 abr. 2026. Correção de defeitos identificados. [Consultar artigo](https://www.ibm.com/think/topics/corrective-maintenance).
- **[S7] Python Software Foundation.** *Data Structures — Dictionaries*. Estruturas chave-valor. [Consultar documentação](https://docs.python.org/3/tutorial/datastructures.html#dictionaries).
- **[S8] Python Software Foundation.** *Sorting Techniques*. Ordenação e chaves compostas. [Consultar documentação](https://docs.python.org/3/howto/sorting.html).
- **[S9] Python Software Foundation.** *sqlite3 — DB-API 2.0 interface for SQLite databases*. Persistência local proposta para a próxima Sprint. [Consultar documentação](https://docs.python.org/3/library/sqlite3.html).
- **[S10] Streamlit.** *st.map*. Visualização geográfica proposta para coordenadas validadas. [Consultar documentação](https://docs.streamlit.io/develop/api-reference/charts/st.map).
- **[S11] NIST/SEMATECH.** *e-Handbook of Statistical Methods, 4.1.4.1 — Linear Least Squares Regression*. Princípio do ajuste por mínimos quadrados. [Consultar referência](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd141.htm).
