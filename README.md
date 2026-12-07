# CardioRenal Insights

Repositório da equipe **Time 14 — Biohacking** no **Study-a-thon RWE Brasil 2026**.

O projeto analisa registros longitudinais desidentificados da **Nexus Cardiometabólica** para comparar internações hospitalares entre adultos com insuficiência cardíaca (I50) com e sem registro prévio de doença renal crônica (N18).

> **Status:** análise exploratória e observacional em andamento. Os resultados apresentados são brutos e não ajustados para confundidores.

## Pergunta de pesquisa

Entre adultos com primeiro registro ambulatorial observado de insuficiência cardíaca (I50) em 2023–2024, a proporção com pelo menos uma internação registrada no SUS nos 12 meses seguintes difere entre pessoas com e sem registro prévio de doença renal crônica (N18)?

### Definições principais

| Componente | Definição |
|---|---|
| População | Adultos com CID-10 I50 como diagnóstico principal em registro ambulatorial do SIA |
| Índice | Primeiro mês observado com I50 entre janeiro de 2023 e dezembro de 2024 |
| Exposição | Registro de N18 como diagnóstico principal no SIA ou SIH nos 12 meses completos anteriores ao índice |
| Comparador | Elegíveis sem registro de N18 na mesma janela |
| Desfecho | Pelo menos uma internação por qualquer causa no SIH nos 12 meses seguintes ao mês-índice |

As contagens são agregadas. Ausência de registro de N18 não significa necessariamente ausência de doença renal crônica; pode refletir cobertura, preenchimento ou acesso a outros níveis de atenção.

## Principais resultados preliminares

| Grupo | Elegíveis | Com internação | Sem internação | Percentual |
|---|---:|---:|---:|---:|
| Com N18 prévio | 810 | 293 | 517 | 36,17% |
| Sem N18 prévio | 43.343 | 8.537 | 34.806 | 19,70% |

Os arquivos agregados correspondentes estão em [`nexus_i50_n18_internacao_12m.csv`](./Bases%20e%20extrações/nexus_i50_n18_internacao_12m.csv).

Uma comparação I48 é mantida como recorte exploratório e pode ser consultada em [`nexus_i48_n18_internacao_12m.csv`](./Bases%20e%20extrações/nexus_i48_n18_internacao_12m.csv). Ela não substitui a análise principal enquanto a seleção do recorte não estiver formalmente definida pela equipe.

## Estrutura do repositório

| Caminho | Conteúdo |
|---|---|
| [`Bases e extrações/`](./Bases%20e%20extrações/) | Notebooks de análise, perfil exploratório e tabelas agregadas |
| [`data/`](./data/) | Orientações sobre acesso, formato e governança dos dados Nexus |
| [`conferencia_estratificada_i50/`](./conferencia_estratificada_i50/) | Conferências agregadas por sexo e faixa etária |
| [`conferencia_i50_independente.csv`](./conferencia_i50_independente.csv) | Replicação independente dos resultados principais |
| [`Resumo PICOT/`](./Resumo%20PICOT/) | Pauta, método, PICOT e rascunho visual |
| [`Materiais oficiais e registros/`](./Materiais%20oficiais%20e%20registros/) | Edital, guia do sprint, template e registros oficiais |
| [`Artigos/`](./Artigos/) | Referências bibliográficas selecionadas pela equipe |
| [`Time14_Indice_do_projeto.md`](./Time14_Indice_do_projeto.md) | Índice de documentos, fontes e decisões |
| [`Comece aqui - Roteiro da equipe.txt`](./Comece%20aqui%20-%20Roteiro%20da%20equipe.txt) | Orientações operacionais da equipe |

## Notebooks

- [`Study-a-thon_RWE_2026.ipynb`](./Bases%20e%20extrações/Study-a-thon_RWE_2026.ipynb): ambiente, estrutura inicial e roteiro de execução.
- [`Time14_Nexus_Analise.ipynb`](./Bases%20e%20extrações/Time14_Nexus_Analise.ipynb): construção da coorte I50/N18, cálculo dos resultados e conferências por sexo e idade.
- [`Time14_Validacao_Independente_I50.ipynb`](./Bases%20e%20extrações/Time14_Validacao_Independente_I50.ipynb): reprodução independente em DuckDB/SQL e comparação com os totais de referência.
- [`Time14_Perfil_Medicamentos_DRC.ipynb`](./Bases%20e%20extrações/Time14_Perfil_Medicamentos_DRC.ipynb): perfil exploratório de medicamentos no grupo com registro prévio de N18.

## Reprodução da análise

Os arquivos-paciente da Nexus não são distribuídos neste repositório.

1. Solicite acesso ao conjunto de dados pela plataforma oficial da Precision Data.
2. Leia e aceite os termos de uso aplicáveis.
3. Baixe os arquivos Parquet autorizados.
4. Coloque os dados na pasta `data/` sem alterar o identificador desidentificado nem publicar registros individuais.
5. Abra os notebooks no Google Colab ou em ambiente Jupyter com Python, pandas e PyArrow.
6. Ajuste os caminhos locais no notebook escolhido.
7. Execute todas as células em ordem.

A principal análise pode ser reproduzida em [`Time14_Nexus_Analise.ipynb`](./Bases%20e%20extrações/Time14_Nexus_Analise.ipynb). A reprodução independente está em [`Time14_Validacao_Independente_I50.ipynb`](./Bases%20e%20extrações/Time14_Validacao_Independente_I50.ipynb).

## Proteção de privacidade

Somente resultados agregados podem ser publicados. Não inclua neste repositório:

- arquivos originais ou cópias dos dados Nexus;
- identificadores, registros individuais ou extrações intermediárias com nível paciente;
- links privados de download;
- marginais ou cruzamentos que permitam reconstruir células menores que 10;
- tentativas de reidentificação.

Tabelas agregadas devem passar por revisão de divulgação e supressão de células pequenas.

## Limitações

- A Nexus tem cobertura seletiva e não representa toda a população brasileira.
- A observação é incompleta; o primeiro I50 ou N18 observado pode ser um marco administrativo.
- Ausência de um diagnóstico registrado pode representar sub-registro.
- Os resultados são descritivos e brutos, sem ajuste por idade, sexo, comorbidades ou outros fatores.
- A definição de exposição não estabelece causalidade ou gravidade da doença renal crônica.
- Óbitos fora do hospital não são captados pelo desfecho de internação.
- Pequenos números exigem cautela com a precisão e a divulgação dos estratos.

## Fontes e documentação

- [Documentação da base Nexus](./data/README.md)
- [Pauta e método](./Resumo%20PICOT/Time14_Pauta_e_Metodo.md)
- [Índice do projeto](./Time14_Indice_do_projeto.md)
- Oliveira JCB, Sarmento TTR, Rocha DMUP, et al. **Nexus: A Deterministic Linkage Framework for Constructing Longitudinal Real-World Data in Brazil's Public Health System.** *Pharmacoepidemiology and Drug Safety*. 2026;35(6):e70391. DOI: https://doi.org/10.1002/pds.70391

## Equipe

**Time 14 — Biohacking**

- Zuleica Morais
- Laércio Simões
- Karen Costa

## Agradecimentos

Agradecemos à Precision Data pela disponibilização da Nexus Cardiometabólica e à organização do Study-a-thon Dasa Brasil 2026 pelo suporte à pesquisa em evidências do mundo real.
