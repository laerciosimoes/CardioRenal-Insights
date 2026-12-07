# Time 14 — Biohacking | Índice do Study-a-thon

## Materiais do evento

- [Edital oficial](https://drive.google.com/file/d/1pQwcxkPR89tGO5jTmz_Pm2U130Da2o4R/view?usp=drivesdk)
- [Guia do sprint](https://drive.google.com/file/d/1EQDBeeCsFo34NYi6d94aTjqmhcob7rkH/view?usp=drivesdk)
- [Nexus Cardiometabólico — guia da base e dicionário de dados](https://drive.google.com/file/d/1D6TgdUo-lv4PHxNPK2vQZa6xDfRpW5K5/view?usp=drivesdk)
- [Artigo de Oliveira et al. sobre a metodologia da Nexus](https://doi.org/10.1002/pds.70391) · [cópia em PDF na pasta da equipe](https://drive.google.com/file/d/1qQGyeO0rcCVUYs2uWjiRJINyKU82H-82/view?usp=drivesdk)
- [Download da Nexus para inscritos, divulgado em #materiais](https://www.precisiondata.ai/dados/studyathon-dasa-2026.html) · [Parquet já disponíveis no Drive do time](https://drive.google.com/drive/folders/1KsC87oEti4m_a_5dLch3hvj3sMh7YcFp)
- [Discord Study-a-thon 2026](https://discord.gg/MHeeZXqXv) · canal da equipe `#14-biohacking` · mentoria em `#pedir-mentoria`
- [Pasta de materiais e capturas das instruções](https://drive.google.com/drive/folders/1J3sfGQXPXM7we-iK5rC01GNyh116SG9D)

## Trabalho da equipe

- [Roteiro inicial da equipe](https://drive.google.com/file/d/1jkwtXyMGSNBSAB-UhztquwX_Obx2rUur/view?usp=drivesdk)
- [Pauta, PICOT e método](https://docs.google.com/document/d/1Bcwc6njUkqbkBk3PtnFEjBbx1fWBk-u6/edit?usp=drivesdk&ouid=107732081678554589703&rtpof=true&sd=true)
- [Notebook inicial do time](https://drive.google.com/file/d/1P4U72wnHjVCQf0zdMCX46ppNpBLQV0LS/view?usp=drivesdk)
- [Notebook da análise Nexus I48/N18](https://drive.google.com/file/d/1w-GUbaHbt_d6n-e0mxSFWK0zODkG93dr/view?usp=drivesdk)
- [Dashboard e vídeo](https://drive.google.com/drive/folders/1CtYr4bOdqHEh0Kb1yGzeVgMOVBe6XyRd) · [Artigos do recorte](https://drive.google.com/drive/folders/1L6QF9VKwFwAHiC4nwZRbpI_Jn2_RclJb)

## Links de apoio já compartilhados

- [Portal de Dados Abertos do SUS](https://dadosabertos.saude.gov.br/) — catálogo de conjuntos de dados do Ministério da Saúde.
- [Informações de Saúde — TabNet/DATASUS](https://datasus.saude.gov.br/informacoes-de-saude-tabnet/) — tabulação para contextualizar o volume de internações no SUS. Se usado no estudo, registrar local, período, CID, filtro e unidade de contagem. A comparação de internação em 12 meses por registro prévio de N18 permanece baseada no seguimento individual da Nexus.

- [DATASUS — morbidade hospitalar do SUS (SIH/SUS)](https://datasus.saude.gov.br/acesso-a-informacao/morbidade-hospitalar-do-sus-sih-sus/)
- [TabNet D.29 — taxa de internação por causas selecionadas](https://share.google/9bo4DEyJFP1v0fyqN)
- [BVS — busca de literatura](https://share.google/ae9tvrK6U4zNpG4Ed)
- [Biblioteca Dasa Educa](https://www.dasaeduca.com.br/biblioteca?tipo=pdf_collection&banner_id=1&group_by=especialidades)

## Decisões registradas da abertura

Cada equipe escolhe sua pergunta no universo cardiovascular. As entregas são pôster com PICOT e análise, dashboard e vídeo de até 1 minuto explicando o painel. Entrega oficial na segunda, **07/12, às 17h**. A proposta da reunião do Time 14 é domingo, **06/12, às 10h30**, sujeita à confirmação do trio.

A coorte Nexus liga registros de atendimento ambulatorial e hospitalar. O recorte do time compara internações em adultos com fibrilação/flutter atrial, com e sem registro prévio de doença renal crônica. A PNS fica como origem da ideia sobre atividade física. O time usa a Nexus para a comparação longitudinal.

## Resultado preliminar com os dados reais — 05/12/2026

Os quatro arquivos anuais de eventos foram processados. Para I48, 4.642 pessoas tinham registro ambulatorial em algum momento da base e 2.462 cumpriram os critérios da análise.

| Recorte | Com N18 registrado antes do índice | Sem N18 registrado antes do índice |
|---|---:|---:|
| Fibrilação/flutter atrial (I48) | 13/44 (29,55%) | 646/2.418 (26,72%) |
| Insuficiência cardíaca (I50), checagem de viabilidade | 293/810 (36,17%) | 8.537/43.343 (19,70%) |

Os números mostram a fração com pelo menos uma internação registrada nos 12 meses seguintes. Para I48, o grupo com registro renal prévio tem 44 pessoas e 13 desfechos. Tratar os percentuais como resultados brutos e preliminares, com atenção à precisão e ao sub-registro. A escolha do recorte e qualquer ajuste ainda serão discutidos com o trio.

A checagem de I50 substitui o prefixo do CID de entrada e mantém todas as demais regras. Levar as duas opções à reunião, considerando o tamanho dos grupos e a pergunta que a equipe quer responder.

- [Tabela agregada de I48](https://drive.google.com/file/d/1eY4g1DuJzoi2ZR0M74zEotAtUIWaANe-/view?usp=drivesdk)
- [Tabela agregada da checagem de I50](https://drive.google.com/file/d/17bVUWWlv28RDgCn_UFFu_S_fCZHgiBdS/view?usp=drivesdk)

## Seleção para a banca e uso das fontes

O edital (§5.1) prevê que a organização selecione **até 20 finalistas** após avaliar os materiais enviados. Os critérios do §6.1 descrevem a avaliação das finalistas pela banca. Usaremos esses critérios para revisar as entregas antes da submissão.

| Fonte | Aplicação no trabalho |
|---|---|
| Edital e guia do sprint | Conferir prazo, pasta de submissão e requisitos. A entrega de evidência reúne PICOT, análise e pôster com resumo científico. A entrega visual reúne dashboard, narrativa de uma página prevista no edital e vídeo de até um minuto indicado no guia do sprint. Confirmar formato no canal oficial. |
| Transcrição da abertura | A organização autorizou escolher a afecção dentro do tema cardiovascular e usar fontes complementares do DATASUS. Orientou documentar as fontes e suas limitações e explicar a utilidade dos achados para um público definido. Essas decisões estão registradas acima. |
| Dicionário e artigo da Nexus | Documentar códigos, vínculo entre eventos, definição de internação, precisão mensal e limites de cobertura. O artigo sustenta a descrição da base. |
| Dasa Educa e BVS | Buscar contexto clínico e estudos diretamente pertinentes ao recorte escolhido. No pôster, citar os textos que de fato fundamentarem a pergunta ou a interpretação. |
| DATASUS e TabNet | Usar como contexto externo se período, população e denominador estiverem identificados. A comparação longitudinal parte dos Parquet do evento. |
| Notebook e CSVs agregados | Reproduzir os dois recortes, conferir denominadores e manter os mesmos números no pôster, painel e vídeo. |

### Revisão antes de entregar

- [ ] Fixar uma pergunta PICOT e explicar para quem o resultado é útil.
- [ ] Registrar critérios de inclusão, janelas, diagnósticos, fonte, denominadores e limitações. Conferir se as conclusões tratam os resultados como comparação observacional.
- [ ] Mostrar tamanho dos grupos e percentual com internação. Se houver estratificação, comparar apenas grupos adequadamente representados e aplicar a supressão de células pequenas.
- [ ] Ligar os gráficos a uma pergunta concreta do SUS e preparar respostas sobre sub-registro, cobertura e diferenças de perfil dos pacientes.
- [ ] Conferir as duas entregas com a equipe e validar o link da pasta indicada pela organização antes de segunda às 17h.

Na reunião, usar a primeira tabela para decidir entre I48 e I50. I50 oferece mais registros no grupo com doença renal prévia. Se o trio escolher I50, alinhar a revisão de literatura, a PICOT, o pôster e o painel à mesma pergunta antes de ampliar a análise.

## Avisos da organização no Discord — 05/12/2026

- **Tema elegível e tipo de estudo.** A doença em foco deve estar na lista do desafio. I48 e I50 estão no grupo I30–I52. N18 é a comorbidade registrada proposta para comparar os grupos e está fora da lista de doenças em foco. O aviso permite estudos descritivos, inferenciais e preditivos, com dados públicos desidentificados e pergunta clara no pôster. A comparação entre grupos está entre os exemplos aceitos. [Aviso de elegibilidade e métodos](https://drive.google.com/file/d/1uNJcRRGKMlTtGWrXz30pCeGl88LAgEPk/view?usp=drivesdk)
- **Fontes e ferramentas.** A Nexus pode ser usada sozinha. A organização também indicou microdatasus (R), PySUS e OmniSUS (Python) para consultas ao DATASUS. Citar no pôster a fonte e as ferramentas realmente utilizadas. A análise atual dos Parquet usou Python, pandas e PyArrow. [Aviso de bibliotecas](https://drive.google.com/file/d/1J6v9sHkguj6IlxOj5MnUYkylyVUFUFPo/view?usp=drivesdk)
- **Pôster.** O template em PowerPoint é opcional e vem em A0 retrato (84,1 × 118,9 cm). A entrega é em PDF, até segunda, 07/12, às 17h. Em resposta posterior, a organização confirmou: até **3.500 caracteres com espaços no total do texto das seções**, excluindo título, autores, referências e legendas. O limite também vale para layouts próprios. [Aviso do pôster](https://drive.google.com/file/d/1vwEe8exF5PgTnvduzvcdyf0Nju83REjN/view?usp=drivesdk)

**Dúvida em aberto para a organização:** o N18 pode entrar como comorbidade na comparação, com a insuficiência cardíaca (I50) como foco?

## Template oficial do pôster

- [PowerPoint original em A0 retrato](https://docs.google.com/presentation/d/1pTiTmWK4hoRW8oViULeee1uaUrzVrY_S/edit?usp=drivesdk&ouid=107732081678554589703&rtpof=true&sd=true) e [mensagem fixada no Discord](https://drive.google.com/file/d/1knfEYouu1uF9-ZGp2ZjeehVX4lwY1qi5/view?usp=drivesdk).
- A apresentação tem uma página editável. As notas orientam usar corpo de texto de pelo menos 24 pt.

## Critérios da primeira fase — aviso oficial de 05/12/2026

| Critério | Pontos |
|---|---:|
| Pergunta de pesquisa | 10 |
| Dados e método | 20 |
| Achados | 15 |
| Dashboard, incluindo o vídeo de um minuto | 20 |
| Equipe | 5 |
| **Total** | **70** |

O aviso específico da primeira fase apresenta a ordem de desempate: dados e método, dashboard, achados, pergunta de pesquisa e equipe. O esclarecimento adicional inclui **perguntas e respostas (10 pontos)** e, na ordem de desempate que ele informa, coloca esse quesito entre pergunta de pesquisa e equipe. A apresentação ao vivo está reservada aos finalistas, que devem demonstrar as principais funcionalidades do dashboard em tempo real. O texto adicional não detalha a composição total da nota da final.

O vídeo de um minuto integra a nota do dashboard. Deve mostrar os destaques do painel e como o usuário o utiliza. A resposta da organização descreve o vídeo e a demonstração ao vivo, e deixa em aberto a obrigatoriedade de hospedagem ou link navegável na primeira fase. O pôster deve declarar as limitações da base na metodologia e na discussão.

**Revisão do Time 14.** Método e dashboard somam 40 dos 70 pontos e abrem o desempate. No pôster, explicitar fonte, definição da coorte, período, denominadores, limitações da base e caráter observacional. No painel e no vídeo, demonstrar a comparação, manter os números do pôster e mostrar uma aplicação prática compatível com os dados. Os resultados disponíveis até aqui são brutos. Na reunião, alinhar o recorte e combinar a revisão de ambos os entregáveis.

- [Pontuação e avaliação do dashboard](https://drive.google.com/file/d/1FPmSaOdXmzfSuMO6Tw50gWQxDzVFtajF/view?usp=drivesdk)
- [Ordem de desempate e limitações](https://drive.google.com/file/d/1BitEeYUnz_hYT4XxPv2Z2ilGdLKnXLxB/view?usp=drivesdk)
