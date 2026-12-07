# Time 14 — Biohacking \| Pauta e método para 06/12/2026

## O que já está pronto

- Conferi o dicionário e as estatísticas do guia da Nexus Cardiometabólico. O guia registra **7.814 pessoas com I48** na coorte do evento. É uma referência para localizar o código. O número elegível para a nossa pergunta depende de onde e quando o código aparece e do tamanho dos dois grupos.  
- Estruturei a pergunta no formato PICOT, defini as datas e deixei o código da comparação inicial no notebook. Ele entrega denominadores, número de pessoas com internação e percentual em cada grupo. O CSV do pôster e do painel suprime células pequenas.  
- A primeira rodada com os arquivos reais está concluída. Os resultados agregados estão abaixo.

## Resultado preliminar com os dados reais — 05/12/2026

Os quatro arquivos anuais de eventos foram processados. Para I48, 4.642 pessoas tinham registro ambulatorial em algum momento da base e 2.462 cumpriram os critérios da análise.

| Recorte | Com N18 registrado antes do índice | Sem N18 registrado antes do índice |
| :---- | ----: | ----: |
| Fibrilação/flutter atrial (I48) | 13/44 (29,55%) | 646/2.418 (26,72%) |
| Insuficiência cardíaca (I50), checagem de viabilidade | 293/810 (36,17%) | 8.537/43.343 (19,70%) |

Os números mostram a fração com pelo menos uma internação registrada nos 12 meses seguintes. Para I48, o grupo com registro renal prévio tem 44 pessoas e 13 desfechos. Tratar os percentuais como resultados brutos e preliminares, com atenção à precisão e ao sub-registro. A escolha do recorte e qualquer ajuste ainda serão discutidos com o trio.

A checagem de I50 substitui o prefixo do CID de entrada e mantém todas as demais regras. Levar as duas opções à reunião, considerando o tamanho dos grupos e a pergunta que a equipe quer responder.

- [Tabela agregada de I48](https://drive.google.com/file/d/1eY4g1DuJzoi2ZR0M74zEotAtUIWaANe-/view?usp=drivesdk)  
- [Tabela agregada da checagem de I50](https://drive.google.com/file/d/17bVUWWlv28RDgCn_UFFu_S_fCZHgiBdS/view?usp=drivesdk)

## Pergunta PICOT

Entre adultos da Nexus com primeiro registro ambulatorial observado de fibrilação ou flutter atrial em 2023–2024, a proporção com internação SUS registrada nos 12 meses seguintes difere entre quem tem e quem não tem registro de doença renal crônica nos 12 meses anteriores?

| Componente | Definição inicial |
| :---- | :---- |
| **P — População** | Adultos com CID principal I48, incluindo eventuais subcódigos, no SIA. Um índice por pessoa, no primeiro mês com I48 ambulatorial observado entre os arquivos de 2022 a 2025, quando esse primeiro mês cai em 2023 ou 2024\. Confirmar idade adulta no mês-índice. |
| **I — Exposição** | CID principal N18 ou subcódigo registrado no SIA ou no SIH nos 12 meses completos antes do mês-índice. |
| **C — Comparador** | Pessoas elegíveis sem N18 registrado na mesma janela. A classificação depende da cobertura e do preenchimento dos registros. |
| **O — Desfecho** | Pelo menos uma internação por qualquer causa registrada no SIH. Consolidar as linhas de uma AIH por paciente e `atendimento_id`, usando a primeira data disponível para a AIH. |
| **T — Tempo** | Janela de 12 meses completos antes do índice e de 12 meses completos depois dele. O mês-índice fica fora das duas janelas porque a data ambulatorial tem precisão mensal. |

Método inicial para o pôster

Análise exploratória de coorte retrospectiva baseada nos arquivos de eventos da Nexus Cardiometabólico, com registros de 2022 a 2025\. Usamos o identificador desidentificado `patient_id` para reunir eventos e `base` para distinguir SIA e SIH. Classificamos cada pessoa pelo registro prévio de N18 e estimamos, em cada grupo, a proporção bruta com pelo menos uma internação registrada nos 12 meses posteriores ao mês-índice. O período de entrada em 2023–2024 permite observar as janelas de busca antes e depois do índice dentro do calendário da base. No relatório e no painel, divulgamos somente resultados agregados e suprimimos a linha do grupo quando o denominador, a contagem com internação ou seu complemento é inferior a 10\.

A base tem cobertura seletiva, com foco em atendimento ambulatorial de maior complexidade e hospitalizações registradas no SUS. A ausência de N18 pode refletir sub-registro e o primeiro I48 observado é um marco administrativo. A janela disponível no calendário tampouco garante observação contínua de cada pessoa. A comparação inicial é descritiva e bruta. Diferenças de idade, sexo, volume de contatos com o SUS e outras características podem influenciar a comparação. Óbitos fora do hospital não são captados por esse desfecho, e a análise inicial não estima riscos competitivos nem efeitos causais.

## Pauta proposta para domingo, 06/12, às 10h30 — 30 minutos

| Tempo | O que cada pessoa traz | Decisão ou saída |
| :---- | :---- | :---- |
| 0–5 min | Laércio mostra se os quatro arquivos abriram e confirma as colunas. | Conferir como cada integrante abre a pasta e o notebook. |
| 5–15 min | Zuleica apresenta a pergunta PICOT, as regras do Colab e as primeiras tabelas agregadas. | Comparar a viabilidade de I48 e I50 e decidir qual pergunta vai para o pôster. |
| 15–25 min | Karen traz as referências e o rascunho do painel. | Alinhar quais indicadores a mesma tabela vai alimentar no pôster, no painel e no vídeo. |
| 25–30 min | Os três revisam o que falta e escolhem uma dúvida para a mentoria, se houver. | Apontar donos das tarefas finais e conferir a entrega de segunda, 07/12, às 17h. |

Se houver amostra e tempo, levar à mentoria a pertinência de comparar por faixa etária e sexo e de avaliar o viés causado por diferenças no registro de diagnósticos entre os grupos. Manter essa extensão separada da primeira tabela.

## Fala de abertura

“Eu conferi o guia da Nexus, fechei uma proposta de PICOT e preparei no Colab a lógica que monta os grupos e conta quem teve internação. Usei meses completos porque é assim que a data ambulatorial vem na base. A decisão de hoje é ver se os dois grupos têm tamanho suficiente para manter o recorte e quais números vão entrar no pôster e no painel.”

## Fontes

- Precision Data. *Nexus Cardiometabólico — Guia da base e da coorte*, versão 2026.11, especialmente a tabela de CIDs, o dicionário de eventos e as limitações.  
- [Oliveira et al. — Artigo de metodologia da Nexus](https://doi.org/10.1002/pds.70391).  
- Study-a-thon 2026\. *Guia do sprint*, abertura de 05/12/2026.