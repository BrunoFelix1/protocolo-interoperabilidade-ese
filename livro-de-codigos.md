# Livro de códigos

Versão 1.0.1, dezembro de 2026.

Este livro de códigos orienta a codificação das evidências descrita na seção 7.1 do protocolo. As descrições a seguir são operacionais, isto é, indicam em que situação cada código é atribuído a um trecho. Elas ainda serão conferidas com as seções correspondentes da tese de Silva (2024) e validadas com o orientador antes do caso piloto. Havendo divergência entre a descrição operacional e a tese, prevalece a definição da tese.

## Categorias da teoria (codificação dedutiva)

| Código | Categoria | Seção da tese | Descrição operacional |
|---|---|---|---|
| `TS` | Tipo de sistema | 5.3.1 | Trechos que caracterizam um ente do conjunto ou o papel que ele desempenha |
| `RE` | Restrição | 5.3.2 | Limites à troca de natureza legal, técnica, contratual ou econômica |
| `PR` | Provedor | 5.3.3 | Identificação de quem fornece o meio ou a infraestrutura da troca |
| `FI` | Finalidade | 5.3.4 | Atividade institucional ou produtiva que a troca sustenta |
| `PB` | Problema | 5.3.5 | Obstáculos, falhas ou conflitos na troca entre os entes |
| `IO` | Interoperabilidade | 5.3.6 | Registros de que os entes trabalham juntos ou deixaram de trabalhar |
| `CO-ORG` | Condição organizacional | 5.3.7 | Acordos, regras de governança e decisões entre organizações |
| `CO-HUM` | Condição humana | 5.3.7 | Papéis, conhecimento e esforço de pessoas envolvidas na troca |
| `CO-TEC` | Condição técnica | 5.3.7 | Requisitos de interface, protocolo, formato, autenticação ou desempenho |
| `SI-EST` | Símbolo: estrutura | 5.3.8 | Forma dos dados trocados (esquemas, formatos, especificações de mensagem) |
| `SI-UNI` | Símbolo: unidade de informação | 5.3.8 | Conteúdo trocado, como um pagamento, um registro ou uma métrica |
| `SI-MEI` | Símbolo: meio | 5.3.8 | Canal da troca, como uma API, uma fila ou um arquivo |

## Controle social, diálogo e temporalidade

Os códigos abaixo sustentam diretamente as proposições P3 e P4. O controle social (`CS`) recebe um dos valores `IMP` (imposição), `LID` (liderança), `REG` (regulação) ou `COM` (comensalismo), conforme a seção 5.4.4 e a Tabela 10 da tese, e é atribuído a trechos que mostram quem define as regras do conjunto e de que forma. A amplitude do diálogo (`DI`) assume os valores `AMP` ou `RES`, segundo os critérios da seção 7.2 do protocolo, e se aplica a trechos que registram a participação das partes em decisões sobre o conjunto.

Para a temporalidade (seção 5.4.2 da tese), distinguem-se três situações: o ente em troca efetiva de símbolos (`TE-INT`), o ente apto a interoperar mas sem troca no período observado (`TE-OCI`) e o pedido ou evento que inicia uma troca (`TE-GAT`).

Além dos códigos de conteúdo, cada trecho relacionado a uma proposição recebe a direção da evidência, marcada como `+P1` a `+P4` quando favorável e `-P1` a `-P4` quando contrária. Essa marcação alimenta a classificação descrita na seção 7.3 do protocolo.

## Codificação aberta

Trechos que nenhuma das categorias acima descreve adequadamente recebem códigos abertos, identificados pelo prefixo `AB-` seguido de um termo curto (por exemplo, `AB-reputacao`). A definição de cada código aberto é registrada no momento em que ele surge, com o caso de origem e a data, em um arquivo próprio que passa a integrar o repositório. Códigos abertos recorrentes em mais de um caso são tratados como candidatos a lacunas da teoria e analisados no âmbito da QP2.

## Procedimentos de codificação

Um mesmo trecho pode receber mais de um código, e a codificação se atém ao que o trecho efetivamente registra, sem inferências sobre o caso que a fonte não sustente. Quando houver dúvida entre códigos, ambos são atribuídos e a dúvida é anotada na coluna de observações do registro de evidências, para discussão na revisão com o orientador. Alterações neste livro de códigos dão origem a uma nova versão, registrada no histórico do protocolo.

## Referência

Silva, J. R. F. da (2024). *Interoperabilidade: uma teoria fundamentada em dados*. Tese (Doutorado em Ciência da Computação), Universidade Federal de Pernambuco.
