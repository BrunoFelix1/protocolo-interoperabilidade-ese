# Protocolo do estudo de casos múltiplos

**Versão:** 1.0 (preliminar), dezembro de 2026
**Autor:** Bruno Felix Pinto (PPGEC/UPE)
**Orientador:** Jackson Raniel Florencio da Silva

A estrutura segue os elementos de protocolo de estudo de caso recomendados por Runeson e Höst (2009) e a lógica de replicação de Yin (2018).

## 1. Contexto

Silva (2024) propôs uma teoria sociotécnica de interoperabilidade fundamentada em dados. Segundo ela, a interoperabilidade é uma qualidade observável de um conjunto de sistemas (**entes**) que sustenta uma atividade institucional ou produtiva. Os entes trocam **símbolos** (estrutura, unidade de informação e meio), e isso só acontece quando **condições** organizacionais, humanas e técnicas são satisfeitas. O conjunto é regido por um **controle social** (imposição, liderança, regulação ou comensalismo), e a amplitude do diálogo entre as partes varia com esse tipo. A tese avaliou a teoria apenas internamente. Este estudo a confronta com sistemas em operação.

## 2. Objetivos e questões de pesquisa

**Objetivo geral:** avaliar em que medida a teoria de Silva (2024) descreve e explica a interoperabilidade em sistemas de software reais, identificando suas lacunas.

**Questões de pesquisa:**

- **QP1:** em que medida as categorias e relações da teoria descrevem a interoperabilidade observada em sistemas de software reais?
- **QP2:** que fatores observados nos casos não são contemplados, ou são contrariados, pela teoria?
- **QP3:** a amplitude do diálogo varia com o tipo de controle social do conjunto, como previsto pela teoria?

## 3. Proposições

Cada proposição está ligada ao trecho da tese que a origina. Elas serão validadas com o orientador antes do caso piloto.

| ID | Proposição | Origem na tese | Responde a |
|---|---|---|---|
| P1 | **Cobertura.** O conteúdo de cada caso é descrito pelas categorias da teoria. O que ficar sem categoria é registrado como lacuna. | Seção 5.3 | QP1 |
| P2 | **Condições.** Toda interoperação observada ocorre com condições organizacionais, humanas e técnicas satisfeitas, e todo obstáculo relatado corresponde a uma asserção de condição da tese. O que não corresponder vira lacuna. | Seções 5.3.7 e 5.5 | QP1 |
| P3 | **Controle e diálogo.** O tipo de controle social se associa à amplitude do diálogo: amplo em regulação e liderança, restrito em imposição, restrito ou inexistente em comensalismo. | Seção 5.4.4 e Tabela 10 | QP3 |
| P4 | **Temporalidade.** Há períodos em que entes do conjunto operam sem trocar símbolos, e a interoperação é disparada por pedidos ou eventos. | Seção 5.4.2 | QP1 |

A QP2 é respondida pelos códigos abertos (o que a teoria não prevê) e pelas proposições classificadas como não sustentadas.

## 4. Desenho do estudo

- **Tipo:** estudo de casos múltiplos, primário, holístico, com lógica de replicação (Yin, 2018). Os casos são conduzidos pelo autor, com coleta feita para esta pesquisa. Não é uma reanálise de estudos de caso publicados.
- **Unidade de análise:** o **conjunto** no sentido da teoria, ou seja, um grupo de sistemas que trocam informação para sustentar uma mesma atividade. Um caso é um conjunto, não um sistema isolado.
- **Lógica de replicação:** para P1, P2 e P4 esperam-se resultados semelhantes em todos os casos (replicação literal). Para P3 esperam-se resultados contrastantes entre os casos de controle por regulação ou liderança e o caso de imposição (replicação teórica).

## 5. Seleção dos casos

### 5.1 Critérios

Um conjunto entra no estudo se atender a todos os critérios abaixo:

1. Reúne dois ou mais sistemas de organizações ou equipes diferentes que trocam informação para sustentar uma mesma atividade.
2. Tem evidências públicas suficientes, como especificações, documentação técnica, repositórios abertos, normas ou comunicados, para cobrir ao menos três tipos de fonte.
3. Tem um tipo de controle social identificável a partir dessas fontes.
4. Teve atividade relevante dentro de uma janela de até três anos que possa ser delimitada.

Os três casos, juntos, devem cobrir ao menos um controle que a teoria associa a diálogo amplo e um associado a diálogo restrito.

### 5.2 Casos candidatos

A classificação do controle social é provisória e será confirmada no caso piloto.

| Caso | Conjunto | Controle social previsto | Diálogo previsto | Fontes principais |
|---|---|---|---|---|
| C1 | **Open Finance Brasil:** instituições financeiras que trocam dados e serviços por interfaces padronizadas | Regulação: regras do Banco Central e do CMN (Resolução Conjunta nº 1/2020), que incluem a interoperabilidade entre os princípios | Amplo | Resolução Conjunta nº 1/2020 e alterações, especificações das APIs, documentação da estrutura de governança, consultas públicas |
| C2 | **OpenTelemetry:** padrão aberto de telemetria e as ferramentas de vários fornecedores que o implementam | Liderança: comitês de governança e técnico no âmbito da CNCF | Amplo | Repositório da especificação, *issues* e *pull requests*, carta do comitê técnico, atas e propostas de mudança |
| C3 | **Interface de dados (API) do Reddit** e os aplicativos de terceiros que a consumiam | Imposição: nova política de preços definida pela plataforma em 2023 | Restrito | Comunicados oficiais da plataforma, documentação e termos da API, relatos públicos de desenvolvedores, cobertura da imprensa |

**Caso piloto:** um recorte do C1 (por exemplo, uma única fase de implantação), escolhido por ter as fontes mais estruturadas. O piloto testa o roteiro de coleta, o livro de códigos e as regras de classificação. Os ajustes geram a versão 1.1 do protocolo.

**Janela de observação:**
- **C1:** da publicação da Resolução Conjunta nº 1/2020 até três anos depois.
- **C2:** os três anos anteriores à coleta.
- **C3:** de 2022 a 2024, com a mudança de 2023 no centro.

A janela exata de cada caso é registrada antes da coleta.

## 6. Coleta de dados

### 6.1 Fontes

| Tipo de fonte | Exemplos | O que se procura |
|---|---|---|
| Normas e termos | Resoluções, termos de uso da API, políticas | Quem define as regras do conjunto, obrigações, condições de participação |
| Especificações e documentação técnica | Especificações de API, guias de implementação | Estrutura, unidade de informação e meio dos símbolos trocados; condições técnicas |
| Repositórios | *Issues*, *pull requests*, histórico de mudanças de interface | Obstáculos, decisões técnicas, quem participa delas |
| Registros de governança | Atas, consultas públicas, propostas de mudança, fóruns | Amplitude do diálogo: quem é ouvido e como as decisões são tomadas |
| Comunicados e relatos | Anúncios oficiais, posts de desenvolvedores, imprensa | Eventos que disparam ou interrompem a interoperação; reação das partes |

Entrevistas não fazem parte do escopo inicial. Só serão incluídas se a coleta documental deixar lacunas e houver aprovação do comitê de ética.

### 6.2 Procedimento

1. Listar as fontes do caso dentro da janela de observação e registrar a lista antes de ler.
2. Ler cada fonte e extrair os trechos que descrevem trocas entre sistemas, decisões sobre o conjunto, participantes dessas decisões ou obstáculos.
3. Registrar cada trecho em `modelos/registro-de-evidencias.csv`, com fonte, link, data e um identificador único.
4. Guardar uma cópia arquivada de cada fonte web (por exemplo, no Internet Archive) e anotar o link arquivado, porque páginas mudam.
5. Buscar ativamente evidência contrária a cada proposição, e não só evidência a favor.

## 7. Análise

### 7.1 Codificação

A análise combina dois tipos de codificação (Charmaz, 2006). As regras estão em `livro-de-codigos.md`.

- **Dedutiva:** cada trecho recebe os códigos das categorias da teoria.
- **Aberta:** o que nenhuma categoria cobre recebe um código novo, que alimenta a QP2.

Uma amostra de pelo menos 20% dos trechos de cada caso é codificada de forma independente pelo orientador. As divergências são discutidas até o consenso e registradas.

### 7.2 Amplitude do diálogo

A amplitude é medida pelo número e pela diversidade de partes que participam das decisões sobre o conjunto, como fóruns, consultas, comitês e *issues*. A escala é ordinal:

- **Ampla:** partes de mais de uma organização propõem ou contestam mudanças, e há registro de que suas posições foram consideradas.
- **Restrita:** as decisões são tomadas por uma única parte, e as demais apenas recebem comunicados.

### 7.3 Classificação das proposições

Em cada caso, cada proposição recebe uma das classificações abaixo:

| Classificação | Regra |
|---|---|
| Sustentada | Evidência a favor em pelo menos dois tipos de fonte e nenhuma evidência contrária sem explicação |
| Parcialmente sustentada | Evidência a favor e também evidência contrária |
| Não sustentada | A evidência contrária predomina |
| Lacuna | O caso mostra algo que nenhuma categoria da teoria cobre |

A classificação vai para `modelos/matriz-proposicoes-por-caso.csv`, com os identificadores dos trechos que a sustentam. Assim, toda classificação tem uma cadeia de evidências rastreável.

### 7.4 Análise cruzada

Comparam-se as classificações entre os casos. Para P1, P2 e P4, o esperado é que os casos convirjam. Para P3, o esperado é que C1 e C2 mostrem diálogo amplo e C3 diálogo restrito. Resultados diferentes do esperado são discutidos como possíveis ajustes à teoria, sempre depois de examinar explicações alternativas.

## 8. Validade

| Ameaça | Tratamento |
|---|---|
| Validade de construto | Várias fontes por caso, cadeia de evidências registrada, protocolo revisado pelo orientador |
| Validade interna | Busca de explicações alternativas na análise cruzada |
| Validade externa | Limitada à generalização analítica; casos escolhidos por replicação, não por amostragem |
| Confiabilidade | Protocolo, livro de códigos e registros publicados abertamente |
| Fontes só públicas | Decisões tomadas fora de registros escritos podem escapar; essa limitação é declarada nos resultados |
| Viés do autor | O autor pode ter vínculo com algum caso; esse vínculo é declarado e a codificação é revisada |
| Viés do orientador | O orientador é o autor da teoria; o protocolo exige busca ativa por evidência contrária |

## 9. Ética e dados

A primeira fase usa apenas fontes públicas, sem coleta de dados pessoais. Nomes de pessoas que aparecem nas fontes não são registrados nas planilhas, só o papel delas (por exemplo, "mantenedor" ou "desenvolvedor de aplicativo de terceiros"). Se houver entrevistas, o projeto será submetido antes ao comitê de ética da instituição.

## 10. Cronograma

| Período | Atividade | Entrega |
|---|---|---|
| dez./2026 a abr./2027 | Busca sistemática de literatura, validação das proposições, livro de códigos e caso piloto | Protocolo versão 1.1 |
| mai. a jul./2027 | Casos C1 e C2 | Resultados parciais na qualificação |
| set./2027 a abr./2028 | Caso C3, análise cruzada e ajustes à teoria | Matriz completa e artigo de resultados |
| mai. a ago./2028 | Escrita da dissertação | Defesa |

## 11. Histórico de versões

| Versão | Data | Mudança |
|---|---|---|
| 1.0 | dez./2026 | Versão preliminar, publicada com o artigo da disciplina |
| 1.0.1 | dez./2026 | Revisão da redação do livro de códigos, sem mudança nos códigos |

## Referências

- Banco Central do Brasil; Conselho Monetário Nacional. *Resolução Conjunta nº 1, de 4 de maio de 2020*. Dispõe sobre a implementação do Sistema Financeiro Aberto (Open Banking). https://normativos.bcb.gov.br/Lists/Normativos/Attachments/51028/Res_Conj_0001_v3_L.pdf
- Charmaz, K. (2006). *Constructing Grounded Theory*. SAGE.
- OpenTelemetry. *OpenTelemetry Technical Committee Charter*. https://github.com/open-telemetry/community
- Runeson, P.; Höst, M. (2009). Guidelines for conducting and reporting case study research in software engineering. *Empirical Software Engineering*, 14(2), 131–164.
- Silva, J. R. F. da (2024). *Interoperabilidade: uma teoria fundamentada em dados*. Tese (Doutorado em Ciência da Computação), Universidade Federal de Pernambuco.
- Waltenberger, F.; Voggenreiter, A.; Wessel, M. P.; Pfeffer, J. (2025). Reddit Rehab: User Migration in Response to Mobile Client Shutdowns. arXiv:2503.19513.
- Yin, R. K. (2018). *Case Study Research and Applications: Design and Methods* (6ª ed.). SAGE.
