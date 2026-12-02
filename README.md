# Sinistros em Seguro de Automóvel

Dashboard interativa feita com o **Quarto CLI** (Quarto Dashboards + Observable JS + Observable Plot) para analisar frequência, severidade e sinistralidade de uma carteira de seguro de automóvel.

- 🔗 **Dashboard publicada:** _ https://github.com/lucas-gab46/trabalhopvd_sinistro
- 💻 **Repositório:** _ https://github.com/lucas-gab46/trabalhopvd_sinistro

---

## 1. Sobre o projeto

O trabalho utiliza o conjunto de dados `sinistro_auto.csv`, com **50.000 apólices anuais** de uma seguradora (amostra da carteira), com início de vigência entre **01/01/2022 e 31/12/2024**. Cada linha é uma apólice e indica se houve sinistro indenizado durante a vigência e o valor pago. A base tem 17 colunas, sem valores ausentes e sem `id_apolice` duplicado.

A **sinistralidade**, usada pelas seguradoras para avaliar a carteira, é a soma das indenizações dividida pela soma dos prêmios.

### Big Numbers do painel (carteira inteira)

| Indicador | Valor |
|---|---|
| Apólices analisadas | 50.000 |
| Sinistros indenizados (frequência) | 6.089 (12,2%) |
| Prêmios emitidos | R$ 139,9 mi |
| Indenizações pagas | R$ 97,5 mi |
| **Sinistralidade** | **69,7%** |
| Severidade média (indenização por sinistro) | R$ 16.010 (mediana R$ 7.213) |
| Prêmio médio por apólice | R$ 2.798 |

---

## 2. Fonte dos dados

Arquivo `sinistro_auto.csv` (separado por vírgula, UTF-8), descrito em `sinistro_auto.md`.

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

---

## 3. Métricas

- **Frequência de sinistro:** proporção de apólices com `acionou_sinistro = 1`.
- **Severidade média:** soma das indenizações ÷ número de sinistros indenizados.
- **Sinistralidade:** soma das indenizações ÷ soma dos prêmios. Acima de 100%, o grupo pagou mais em indenizações do que arrecadou em prêmios.
- **Prêmio médio:** média de `valor_premio` por apólice.

---

## 4. Pré-processamento

A base original está íntegra, então não houve limpeza. Foram aplicadas apenas transformações dinâmicas via Observable JS (`{ojs}`), no navegador:

- **Ano e mês de início da vigência:** extraídos de `data_inicio_vigencia` para filtros e série temporal.
- **Faixa etária do condutor:** 18–24, 25–34, 35–44, 45–54, 55–64 e 65+.
- **Faixa de quilometragem anual:** até 5 mil, 5–10 mil, 10–15 mil, 15–20 mil, 20–30 mil e 30 mil+.
- **Histórico agrupado:** sinistros nos últimos 5 anos (0, 1, 2, 3+) e multas nos últimos 3 anos (0, 1, 2, 3, 4+), para evitar grupos com poucas apólices.

---

## 5. Estrutura da dashboard

| Página | O que mostra |
|---|---|
| **Visão geral** | Big Numbers, sinistralidade mensal, severidade por categoria, sinistralidade por UF e um explorador (escolha o agrupamento e a métrica) |
| **Perfil de risco** | Mapas de calor (idade × uso e idade × pernoite), frequência por km rodados e por histórico de sinistros |
| **Prêmio × risco** | Compara, lado a lado, a frequência de sinistro e o prêmio médio para o agrupamento escolhido |
| **Dados** | Tabela resumo por grupo e amostra das apólices |
| **Sobre** | Definições das métricas e cuidados de leitura |

Os filtros da barra lateral (ano, UF, categoria, uso e local de pernoite) valem para todas as páginas.

---

## 6. Perguntas de análise e respostas

### Pergunta 1
**Onde está o risco da carteira: como frequência e sinistralidade variam por uso do veículo e local de pernoite?**

**Gráficos:** Explorador por grupo e mapa de calor idade × pernoite.

| Uso do veículo | Frequência | Sinistralidade | Prêmio médio |
|---|---|---|---|
| Comercial | 30,6% | 95,6% | R$ 5.109 |
| Trabalho | 15,5% | 74,8% | R$ 3.286 |
| Particular | 9,2% | 61,7% | R$ 2.447 |
| Lazer | 5,2% | 45,2% | R$ 1.764 |

| Local de pernoite | Frequência | Sinistralidade | Prêmio médio |
|---|---|---|---|
| Rua | 18,2% | 96,5% | R$ 4.070 |
| Estacionamento | 13,6% | 58,4% | R$ 3.072 |
| Garagem aberta | 11,9% | 56,5% | R$ 2.657 |
| Garagem fechada | 8,6% | 53,1% | R$ 2.097 |

**Resposta:** o uso comercial tem frequência cerca de 6 vezes a do uso de lazer, e a sinistralidade fica perto de 100%. Veículos que pernoitam na rua têm a pior sinistralidade (96,5%), bem acima dos demais locais (53% a 58%).

### Pergunta 2
**Como o perfil do condutor (idade, histórico de sinistros e multas, quilometragem) se relaciona com a ocorrência de sinistro?**

**Gráficos:** Mapa de calor idade × uso, frequência por km rodados e por histórico de sinistros.

| Faixa etária | Frequência | Sinistralidade |
|---|---|---|
| 18–24 | 33,3% | 124,6% |
| 25–34 | 11,3% | 68,2% |
| 35–44 | 8,4% | 52,4% |
| 45–54 | 8,0% | 47,7% |
| 55–64 | 9,7% | 58,3% |
| 65+ | 17,3% | 111,0% |

| Sinistros nos últimos 5 anos | Frequência | Sinistralidade |
|---|---|---|
| 0 | 8,9% | 51,9% |
| 1 | 13,6% | 80,1% |
| 2 | 21,1% | 106,3% |
| 3+ | 32,8% | 185,8% |

**Resposta:**
- A relação com a idade tem formato de "U": jovens (18–24) e idosos (65+) têm frequência e sinistralidade bem acima da média, e a faixa de 45–54 anos é a melhor.
- Quanto mais sinistros no histórico, maior a frequência: de 8,9% (nenhum) a 32,8% (3 ou mais).
- Multas seguem o mesmo padrão: a frequência vai de 8,4% (nenhuma) a 24,2% (4 ou mais).
- Quilometragem: a frequência vai de 3,6% (até 5 mil km por ano) a 32,1% (mais de 30 mil km).

### Pergunta 3
**O prêmio cobrado acompanha o risco observado?**

**Gráficos:** página "Prêmio × risco".

| Variável | Frequência (mínimo → máximo entre grupos) | Prêmio médio (mínimo → máximo entre grupos) |
|---|---|---|
| Sinistros nos últimos 5 anos | 8,9% → 32,8% | R$ 2.777 → R$ 2.856 |
| Multas nos últimos 3 anos | 8,4% → 24,2% | R$ 2.647 → R$ 2.842 |
| Km rodados por ano | 3,6% → 32,1% | R$ 1.592 → R$ 5.370 |
| Uso do veículo | 5,2% → 30,6% | R$ 1.764 → R$ 5.109 |

**Resposta:**
- Para quilometragem e uso, o prêmio sobe junto com o risco.
- Para histórico de sinistros e de multas, o prêmio médio praticamente não muda, embora a frequência de sinistro mais que triplique no caso do histórico de sinistros. Os grupos com 3 ou mais sinistros anteriores têm sinistralidade de 185,8%.
- Na idade, o prêmio de 18–24 anos é maior (R$ 4.313), mas os 65+ pagam em média R$ 2.627, parecido com as faixas de 25 a 64 anos, mesmo com sinistralidade de 111,0%.

> São associações observadas na amostra, não relações de causa e efeito. O prêmio médio de cada grupo também reflete outras variáveis (como valor do veículo e categoria), então a comparação acima é um ponto de partida, não uma avaliação de adequação de preço.

### Pergunta 4
**Como a sinistralidade varia no tempo, por UF e por categoria do veículo?**

**Gráficos:** Sinistralidade mensal, sinistralidade por UF e severidade por categoria.

**Resposta:**
- **Tempo:** por ano de início, a sinistralidade é 70,9% (2022), 67,4% (2023) e 70,8% (2024), e a frequência fica estável (12,2%, 12,2% e 12,1%). Mês a mês oscila entre 49,4% (jun/2022) e 91,9% (out/2022), sem tendência clara.
- **UF:** vai de 46,3% (RO) a 109,5% (RR), mas as UFs pequenas oscilam muito (RR tem 146 apólices). Em SP, com 11.021 apólices, a sinistralidade é de 64,7%.
- **Categoria:** a frequência é parecida entre as categorias (11,3% a 14,1%), mas a severidade muda bastante: a indenização média da picape é R$ 27.862, contra R$ 9.376 do hatch.

---

## 7. Estrutura do repositório

```
.
├── _quarto.yml           # projeto Quarto (saída em docs/)
├── index.qmd             # dashboard (OJS + Observable Plot)
├── custom.scss           # estilos (paleta, KPIs)
├── sinistro_auto.csv     # dados
├── sinistro_auto.md      # dicionário de dados original
├── docs/                 # site renderizado (GitHub Pages)
└── README.md
```

---

## 8. Como executar localmente

Pré-requisito: [Quarto CLI](https://quarto.org/docs/get-started/) instalado.

```bash
quarto preview
```

Para gerar o site final (pasta `docs/`):

```bash
quarto render
```

> A dashboard carrega as bibliotecas Observable Plot e Inputs de uma CDN, então precisa de conexão com a internet ao abrir.

### Publicação no GitHub Pages

1. Rode `quarto render` e faça commit da pasta `docs/`.
2. No repositório, vá em **Settings → Pages**.
3. Em **Branch**, escolha `main` e a pasta `/docs`, e salve.

---

## 9. Tecnologias

- [Quarto](https://quarto.org/) (Dashboards)
- Observable JS (`{ojs}`) para filtros, agregações e gráficos interativos
- [Observable Plot](https://observablehq.com/plot/) e Observable Inputs
- GitHub Pages para publicação
