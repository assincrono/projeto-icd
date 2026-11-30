## Fontes dos dados

Os dados reúnem **8 fontes primárias** de bases oficiais brasileiras, obtidas de **três origens**: o relatório
do INCA (fontes 1 a 6), o IBGE (fonte 7) e a ANS (fonte 8).

1. **[Estimativa 2023: incidência de câncer no Brasil](https://www.inca.gov.br/publicacoes/livros/estimativa-2023-incidencia-de-cancer-no-brasil)** (INCA, 2022): número estimado de casos novos e taxas bruta e ajustada de incidência de câncer de mama, por UF, região e Brasil (Tabela 1 do relatório do INCA);
2. **[Atlas On-line de Mortalidade](https://mortalidade.inca.gov.br/MortalidadeWeb/)** (INCA, 2025): número de óbitos por câncer de mama em mulheres e taxas bruta e ajustada de mortalidade em 2023 (Tabela 2);
3. **[Sistema de Informações Ambulatoriais do SUS (SIA/SUS)](https://datasus.saude.gov.br/acesso-a-informacao/producao-ambulatorial-sia-sus/)** (Ministério da Saúde/DATASUS, 2025): número de mamografias de rastreamento em mulheres de 50 a 69 anos realizadas no SUS, de 2020 a 2024 (Tabela 4);
4. **[Pesquisa Nacional de Saúde (PNS) 2013 e 2019](https://sidra.ibge.gov.br/pesquisa/pns)** (IBGE, 2021): percentual de mulheres de 50 a 69 anos que fizeram mamografia há menos de dois anos, por UF (Figura 12), e, na PNS 2019, por escolaridade, cor ou raça e rendimento, incluindo o percentual que nunca fez mamografia (Tabelas 8 e 9; tabelas SIDRA 5491, 5493 e 5494);
5. **[Painel-Oncologia](http://tabnet.datasus.gov.br/cgi/dhdat.exe?PAINEL_ONCO/PAINEL_ONCOLOGIABR.def)** (Ministério da Saúde/DATASUS, 2025): percentual dos casos de câncer de mama tratados em até 60 dias após o diagnóstico, por UF de residência, de 2020 a 2024 (Figura 26);
6. **[Cadastro Nacional de Estabelecimentos de Saúde (CNES)](https://datasus.saude.gov.br/cnes-estabelecimentos/)** (Ministério da Saúde/DATASUS, 2025): número de mamógrafos existentes e em uso, por tipo, em dezembro de 2024 (Tabela 13);
7. **[Projeções da População do Brasil e das Unidades da Federação, revisão 2024](https://www.ibge.gov.br/estatisticas/sociais/populacao/9109-projecao-da-populacao.html)** (IBGE, 2024): população feminina por UF e grupo etário de 5 anos, de 2020 a 2024 (tabela "População por sexo e grupos quinquenais", arquivo `dados/original/projecoes_2024_tab2_grupo_quinquenal.xlsx`);
8. **[Beneficiários de planos de saúde, ANS TabNet](https://www.ans.gov.br/anstabnet/cgi-bin/dh?dados/tabnet_br.def)** (Agência Nacional de Saúde Suplementar, SIB/ANS, 2026): mulheres de 50 a 69 anos com plano de assistência médica, por UF, em dezembro de 2020 a 2024 (arquivo `dados/original/ans_beneficiarias_50_69_uf_2020_2024.csv`).

Os dados das fontes 1 a 6 foram obtidos a partir das tabelas compiladas pelo INCA em
[*Controle do câncer de mama no Brasil: dados e números 2025*](https://ninho.inca.gov.br/jspui/bitstream/123456789/17733/1/completo%20controle%20do%20Ca%20de%20mama_2025.pdf),
que padroniza essas fontes por UF. O grupo não consultou esses sistemas diretamente: as referências e os
anos são os citados pelo próprio relatório. A correspondência entre cada aba da planilha e a tabela ou figura
do INCA está em `docs/relatorio_de_alteracoes.md`. As fontes 7 e 8 foram baixadas diretamente dos sites do
IBGE e da ANS: a primeira fornece os denominadores por mulher (todas as idades e 50 a 69 anos), e a segunda
permite calcular a população que depende só do SUS.

## Outras referências consultadas

Os itens abaixo foram consultados durante o planejamento do projeto, mas **não foram usados para extrair
dados**: nenhum número das tabelas tratadas vem deles.

- [**Controle do câncer de mama no Brasil: dados e números 2024**](https://ninho.inca.gov.br/jspui/bitstream/123456789/17002/1/Controle%20do%20c%C3%A2ncer%20de%20mamano%20Brasil%20-%20dados%20e%20n%C3%BAmeros%202024.pdf) (INCA): edição anterior do relatório, em PDF
- [**TabNet**](https://datasus.saude.gov.br/informacoes-de-saude-tabnet/) (DATASUS): painel central de tabulação (exportação em CSV)
- [**Siscan – Colo do útero e mama**](https://datasus.saude.gov.br/acesso-a-informacao/sistema-de-informacao-do-cancer-siscan-colo-do-utero-e-mama/) (DATASUS): mamografias de rastreamento e diagnósticas
- [**Portal de Dados Abertos do SUS (OpenDataSUS)**](https://dadosabertos.saude.gov.br/): microdados anonimizados em CSV
- [**datazoom.saude**](https://github.com/datazoompuc/datazoom.saude): pacote R (Painel-Oncologia e outras bases do DATASUS)
- [**PySUS**](https://pysus.readthedocs.io/en/latest/): biblioteca Python para microdados do DATASUS
