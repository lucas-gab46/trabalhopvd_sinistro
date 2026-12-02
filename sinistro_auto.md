# Sinistros em seguro de automóvel

Apólices de seguro de automóvel de uma seguradora. Cada linha é uma apólice anual, com a
indicação de que houve sinistro indenizado durante a vigência e o valor pago.

- **Linhas:** 50.000
- **Colunas:** 17
- **Período:** apólices com início de vigência de 01/01/2022 a 31/12/2024
- **Granularidade:** uma apólice (amostra da carteira)
- **Arquivo:** `sinistro_auto.csv`, separado por vírgula, codificação UTF-8

A sinistralidade, usada pelas seguradoras para avaliar a carteira, é a soma das
indenizações dividida pela soma dos prêmios.

## Colunas

| coluna | descrição | unidade |
|---|---|---|
| `id_apolice` | identificador da apólice | |
| `data_inicio_vigencia` | início da vigência de 12 meses | AAAA-MM-DD |
| `uf` | UF do segurado | |
| `categoria_veiculo` | hatch, sedan, suv ou picape | |
| `local_pernoite` | onde o veículo passa a noite | |
| `faixa_uso_veiculo` | uso principal: lazer, particular, trabalho ou comercial | |
| `idade_condutor` | idade do condutor principal | anos |
| `tempo_habilitacao_anos` | tempo de habilitação do condutor | anos |
| `km_rodados_ano` | quilometragem anual declarada | km |
| `num_sinistros_5a` | sinistros do segurado nos 5 anos anteriores | |
| `num_multas_3a` | multas do condutor nos 3 anos anteriores | |
| `idade_veiculo_anos` | idade do veículo | anos |
| `valor_veiculo` | valor do veículo na tabela de referência | R$ |
| `potencia_motor_cv` | potência do motor | cv |
| `valor_premio` | prêmio anual pago pelo segurado | R$ |
| `acionou_sinistro` | 1 se houve sinistro indenizado na vigência, 0 caso contrário | |
| `valor_indenizacao` | valor indenizado na vigência, 0 se não houve sinistro | R$ |
