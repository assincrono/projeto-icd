# Dicionário de dados: Projeto AB2 (ICD)

Tabelas geradas por `notebooks/01_preparacao.ipynb` a partir de `dados/original/Projeto ICD - Dataset.xlsx` e
`dados/original/projecoes_2024_tab2_grupo_quinquenal.xlsx` (população, IBGE) e
`dados/original/ans_beneficiarias_50_69_uf_2020_2024.csv` (beneficiárias de planos de saúde, ANS).
Todas estão em `dados/tratados/`, como CSV UTF-8, separador vírgula, ponto decimal e sem índice. Campo vazio
indica valor ausente, o que só ocorre na coluna `observacao`.

**Fontes:** os dados vêm de oito fontes primárias oficiais, obtidas de três origens. Seis foram obtidas a
partir das tabelas compiladas pelo INCA em *Controle do câncer de mama no Brasil: dados e números 2025*; a
população foi baixada diretamente do IBGE, e as beneficiárias de planos, da ANS (detalhes no `README.md`,
seção "Fontes dos dados"). Na coluna "Fonte", o nome da aba de
origem vem primeiro, seguido da fonte primária e da tabela ou figura desse relatório em que o valor aparece
("via INCA, Tabela N").

Fontes primárias (a citação entre parênteses é a do rodapé da tabela ou figura no relatório do INCA):

| Nome usado | Fonte primária |
|---|---|
| Estimativa 2023 (INCA) | INCA, *Estimativa 2023: incidência de câncer no Brasil* (INCA 2022a) |
| Atlas On-line de Mortalidade (INCA) | INCA, Atlas On-line de Mortalidade (INCA 2025a) |
| SIA/SUS (DATASUS) | Sistema de Informações Ambulatoriais do SUS, produção ambulatorial (Brasil 2025f) |
| PNS 2013, PNS 2019 (IBGE) | IBGE, Pesquisa Nacional de Saúde 2013 e 2019 (IBGE 2021a, microdados; IBGE 2021b, SIDRA) |
| Painel-Oncologia (DATASUS) | DATASUS, Painel-Oncologia Brasil (Brasil 2025c) |
| CNES (DATASUS) | Cadastro Nacional de Estabelecimentos de Saúde, competência dez/2024 (Brasil 2025b) |
| Projeções da População (IBGE) | IBGE, *Projeções da População do Brasil e das Unidades da Federação: 2000–2070*, revisão 2024, tabela "População por sexo e grupos quinquenais" (consultada diretamente, não via INCA) |
| ANS | Agência Nacional de Saúde Suplementar, Sistema de Informações de Beneficiários (SIB/ANS), consulta no ANS TabNet "Beneficiários por UFs, Regiões Metropolitanas e Capitais" (consultada diretamente, não via INCA). Conta vínculos a planos, e não pessoas |

Abreviações: "p.p." = pontos percentuais; "SM" = salário mínimo; "IC 95%" = intervalo de confiança de 95%.

---

## 1. `base_uf.csv`

Uma linha por Unidade da Federação (27 linhas, 28 colunas), sem valores ausentes. As linhas estão ordenadas
por região (Norte, Nordeste, Sudeste, Sul, Centro-Oeste) e, dentro de cada região, por sigla.

| Nome | Descrição | Tipo | Unidade | Período | Fonte |
|---|---|---|---|---|---|
| `uf_sigla` | Sigla da UF (chave da tabela) | texto | — | — | todas as abas (colunas comuns) |
| `uf_nome` | Nome da UF | texto | — | — | todas as abas (colunas comuns) |
| `cod_ibge` | Código IBGE da UF (2 dígitos) | inteiro | — | — | todas as abas (colunas comuns) |
| `regiao` | Grande região (Norte, Nordeste, Sudeste, Sul, Centro-Oeste) | texto | — | — | todas as abas (colunas comuns) |
| `grupo_comparacao` | Agrupamento do projeto: Sul e Sudeste → "Sul/Sudeste"; Norte e Nordeste → "Norte/Nordeste"; Centro-Oeste → "Centro-Oeste" | texto | — | — | derivado de `regiao` |
| `incid_casos` | Número estimado de casos novos de câncer de mama feminino, **por ano** do triênio (o INCA arredonda para múltiplos de 10) | inteiro | casos/ano | 2023–2025 | `incidencia_mama_inca_2023_2025`; Estimativa 2023 (INCA), via INCA, Tabela 1 |
| `incid_taxa_bruta` | Taxa bruta estimada de incidência | decimal | casos por 100 mil mulheres | 2023–2025 | `incidencia_mama_inca_2023_2025`; Estimativa 2023 (INCA), via INCA, Tabela 1 |
| `incid_taxa_ajustada` | Taxa de incidência estimada, ajustada por idade (população padrão mundial) | decimal | casos por 100 mil mulheres | 2023–2025 | `incidencia_mama_inca_2023_2025`; Estimativa 2023 (INCA), via INCA, Tabela 1 |
| `mort_obitos_2023` | Número de óbitos por câncer de mama em mulheres | inteiro | óbitos | 2023 | `mortalidade_mama_uf_2023`; Atlas On-line de Mortalidade (INCA), via INCA, Tabela 2 |
| `mort_taxa_bruta_2023` | Taxa bruta de mortalidade por câncer de mama | decimal | óbitos por 100 mil mulheres | 2023 | `mortalidade_mama_uf_2023`; Atlas On-line de Mortalidade (INCA), via INCA, Tabela 2 |
| `mort_taxa_ajustada_2023` | Taxa de mortalidade ajustada por idade (população padrão mundial) | decimal | óbitos por 100 mil mulheres | 2023 | `mortalidade_mama_uf_2023`; Atlas On-line de Mortalidade (INCA), via INCA, Tabela 2 |
| `cobertura_pns_2013` | Percentual de mulheres de 50 a 69 anos que fizeram mamografia há menos de dois anos da entrevista (autorrelato, SUS e privado) | decimal | % | 2013 | `cobertura_mamografia_uf_pns_201` (ano = 2013); PNS 2013 (IBGE), via INCA, Figura 12 |
| `cobertura_pns_2019` | Mesmo indicador de `cobertura_pns_2013`, na PNS de 2019 | decimal | % | 2019 | `cobertura_mamografia_uf_pns_201` (ano = 2019); PNS 2019 (IBGE), via INCA, Figura 12 |
| `pct_tratados_ate_60_dias` | Percentual dos casos de câncer de mama com primeiro tratamento em até 60 dias após o diagnóstico, por UF de residência. Exclui casos sem informação de tratamento | decimal | % | 2020–2024 (acumulado) | `tratamento_ate_60_dias_uf_2020_`; Painel-Oncologia (DATASUS), via INCA, Figura 26 |
| `exames_sus_2024` | Número de mamografias de rastreamento em mulheres de 50 a 69 anos realizadas no SUS | inteiro | exames | 2024 | `mamografias_rastreamento_50_69_` (ano = 2024); SIA/SUS (DATASUS), via INCA, Tabela 4 |
| `mamografos_existentes_2024` | Mamógrafos existentes, todos os tipos (comando simples + estereotaxia + computadorizado), total cadastrado no CNES (não restrito ao SUS; os do SUS estão na Tabela 14, não usada) | inteiro | equipamentos | dez/2024 | `mamografos_uf_cnes_2024` (`existentes_total`); CNES (DATASUS), via INCA, Tabela 13 |
| `mamografos_em_uso_2024` | Mamógrafos em uso, todos os tipos | inteiro | equipamentos | dez/2024 | `mamografos_uf_cnes_2024` (`em_uso_total`); CNES (DATASUS), via INCA, Tabela 13 |
| `pop_feminina_2023` | População feminina residente, todas as idades (soma das 19 faixas etárias). Denominador da mortalidade de 2023 | inteiro | mulheres | 2023 | Projeções da População (IBGE), revisão 2024 |
| `pop_feminina_2024` | População feminina residente, todas as idades. Ano central da estimativa de incidência 2023–2025 | inteiro | mulheres | 2024 | Projeções da População (IBGE), revisão 2024 |
| `pop_feminina_50_69_2024` | População feminina de 50 a 69 anos (faixas 50–54, 55–59, 60–64 e 65–69), a população-alvo do rastreamento | inteiro | mulheres | 2024 | Projeções da População (IBGE), revisão 2024 |
| `mamografos_por_100mil_mulheres_50_69` | **Derivado.** `mamografos_em_uso_2024 / pop_feminina_50_69_2024 × 100.000`, 2 casas decimais. Inclui mamógrafos públicos e privados | decimal | equipamentos por 100 mil mulheres de 50 a 69 anos | dez/2024 | derivado (CNES e IBGE) |
| `razao_cobertura_sus_2024` | **Derivado.** `exames_sus_2024 / (pop_feminina_50_69_2024 / 2) × 100`, 1 casa decimal. Razão de cobertura do rastreamento no SUS (método do INCA): como a recomendação é um exame a cada 2 anos, metade da população-alvo deveria ser rastreada por ano. Conta exames, não mulheres, e só os do SUS | decimal | % | 2024 | derivado (SIA/SUS e IBGE) |
| `benef_planos_50_69_2024` | Beneficiárias de 50 a 69 anos com plano de assistência médica (vínculos, não pessoas) | inteiro | vínculos | dez/2024 | ANS |
| `pct_planos_50_69_2024` | **Derivado.** `benef_planos_50_69_2024 / pop_feminina_50_69_2024 × 100`, 1 casa decimal | decimal | % | 2024 | derivado (ANS e IBGE) |
| `pop_sus_dependente_50_69_2024` | **Derivado.** `pop_feminina_50_69_2024 − benef_planos_50_69_2024`: mulheres de 50 a 69 anos sem plano, que dependem do SUS. Um pouco subestimada, porque a ANS conta vínculos | inteiro | mulheres | 2024 | derivado (IBGE e ANS) |
| `razao_cobertura_sus_dependente_2024` | **Derivado.** `exames_sus_2024 / (pop_sus_dependente_50_69_2024 / 2) × 100`, 1 casa decimal. Mesma conta de `razao_cobertura_sus_2024`, só sobre as mulheres que dependem do SUS | decimal | % | 2024 | derivado (SIA/SUS, IBGE e ANS) |
| `var_cobertura_2013_2019` | **Derivado.** `cobertura_pns_2019 − cobertura_pns_2013`, 1 casa decimal. Positivo = aumento | decimal | p.p. | 2013→2019 | derivado |
| `razao_mortalidade_incidencia` | **Derivado.** `mort_taxa_ajustada_2023 / incid_taxa_ajustada`, 3 casas decimais. Indicador grosseiro de letalidade relativa, com períodos diferentes no numerador e no denominador | decimal | adimensional | 2023 ÷ 2023–2025 | derivado |

---

## 2. `subgrupos_pns_2019.csv`

Formato longo, 551 linhas e 10 colunas. Cada linha corresponde a um indicador × local × subgrupo. A chave é
(`nivel`, `regiao`, `uf_sigla`, `indicador`, `dimensao`, `categoria`).

| Nome | Descrição | Tipo | Unidade | Período | Fonte |
|---|---|---|---|---|---|
| `nivel` | Nível geográfico: `uf`, `regiao` ou `pais` | texto | — | — | abas `cobertura_mamografia_pns2019_an` e `nunca_fez_mamografia_pns2019_an` |
| `regiao` | Grande região; em `nivel = pais`, vale "Brasil" | texto | — | — | idem |
| `uf_sigla` | Sigla da UF; vazio quando `nivel` é `regiao` ou `pais` | texto | — | — | idem |
| `indicador` | `fez_ultimos_2_anos`: fez mamografia há menos de dois anos da entrevista (UF, região e Brasil). `nunca_fez`: nunca fez mamografia (só região e Brasil) | texto | — | — | `fez_ultimos_2_anos` ← `cobertura_mamografia_pns2019_an` (PNS 2019 (IBGE), via INCA, Tabela 8); `nunca_fez` ← `nunca_fez_mamografia_pns2019_an` (PNS 2019 (IBGE), via INCA, Tabela 9) |
| `dimensao` | Dimensão do subgrupo: `escolaridade`, `cor_raca`, `rendimento` (domiciliar per capita) ou `total` (este último só em `nunca_fez`) | texto | — | — | idem |
| `categoria` | Categoria dentro da dimensão. Escolaridade: "Sem instrução e fundamental incompleto", "Fundamental completo e médio incompleto", "Médio completo e superior incompleto", "Superior completo". Cor ou raça: "Branca", "Parda", "Preta". Rendimento: "Sem rendimento até 1/4 SM", "De 1/4 a 1/2 SM", "De 1/2 a 1 SM", "De 1 a 2 SM", "De 2 a 3 SM", "De 3 a 5 SM", "Mais de 5 SM". Total: "Total" | texto | — | — | idem |
| `percentual` | Percentual de mulheres de 50 a 69 anos no subgrupo com o desfecho do `indicador` (renomeado de `pct_mamografia_ultimos_2_anos` / `pct_nunca_fez_mamografia`) | decimal | % | 2019 | idem: PNS 2019 (IBGE), via INCA, Tabelas 8 e 9 (para a Tabela 8, o INCA cita as tabelas SIDRA 5491, 5493 e 5494) |
| `ic95_inferior` | Limite inferior do IC 95% do `percentual` | decimal | % | 2019 | idem |
| `ic95_superior` | Limite superior do IC 95% do `percentual` | decimal | % | 2019 | idem |
| `observacao` | Nota da planilha original, mantida sem alteração: "Valor em cinza na fonte" (4 linhas, UFs do Centro-Oeste) ou "Na fonte aparece um dígito extra junto ao valor (...)" (8 linhas). Vazio nas demais | texto | — | — | idem (anotação do grupo) |

---

## 3. `exames_sus_2020_2024.csv`

Formato longo, 135 linhas (27 UFs × 5 anos) e 11 colunas. A chave é (`uf_sigla`, `ano`).

| Nome | Descrição | Tipo | Unidade | Período | Fonte |
|---|---|---|---|---|---|
| `uf_sigla` | Sigla da UF | texto | — | — | `mamografias_rastreamento_50_69_` |
| `uf_nome` | Nome da UF | texto | — | — | `mamografias_rastreamento_50_69_` |
| `regiao` | Grande região | texto | — | — | `mamografias_rastreamento_50_69_` |
| `grupo_comparacao` | Agrupamento do projeto (mesma regra da `base_uf`) | texto | — | — | derivado de `regiao` |
| `ano` | Ano de realização dos exames | inteiro | ano | 2020–2024 | `mamografias_rastreamento_50_69_` |
| `n_mamografias_rastreamento_50_69` | Número de mamografias de rastreamento em mulheres de 50 a 69 anos realizadas no SUS | inteiro | exames | 2020–2024 | `mamografias_rastreamento_50_69_`; SIA/SUS (DATASUS), via INCA, Tabela 4 |
| `pop_feminina_50_69` | População feminina de 50 a 69 anos no mesmo ano | inteiro | mulheres | 2020–2024 | Projeções da População (IBGE), revisão 2024 |
| `razao_cobertura_sus` | **Derivado.** `n_mamografias_rastreamento_50_69 / (pop_feminina_50_69 / 2) × 100`, 1 casa decimal. Mesma conta de `razao_cobertura_sus_2024` da `base_uf`, ano a ano | decimal | % | 2020–2024 | derivado (SIA/SUS e IBGE) |
| `benef_planos_50_69` | Beneficiárias de 50 a 69 anos com plano de assistência médica, em dezembro do mesmo ano | inteiro | vínculos | 2020–2024 | ANS |
| `pop_sus_dependente_50_69` | **Derivado.** `pop_feminina_50_69 − benef_planos_50_69` | inteiro | mulheres | 2020–2024 | derivado (IBGE e ANS) |
| `razao_cobertura_sus_dependente` | **Derivado.** `n_mamografias_rastreamento_50_69 / (pop_sus_dependente_50_69 / 2) × 100`, 1 casa decimal | decimal | % | 2020–2024 | derivado (SIA/SUS, IBGE e ANS) |
