# Transparência no Cartão Corporativo do Governo Federal (2025)

**Autor(a):** Lucas Ricardo Borba · **Turma:** 09 · **Módulo 1:** Análise de Dados com Python

## 1. O problema

O Cartão de Pagamento do Governo Federal (CPGF) é utilizado por órgãos públicos para despesas operacionais de pronto pagamento, mas seus extratos mensais vêm em arquivos CSV extensos, com formatação brasileira de números/datas, códigos especiais negativos para ausência de favorecido e despesas protegidas por sigilo. Este projeto resolve o desafio de transformar **160.799 transações de 2025** em uma base relacional limpa e auditável, permitindo que gestores, órgãos de controle e cidadãos entendam quem gasta, quem recebe, como se compra e qual parcela do dinheiro público carece de rastreabilidade.

## 2. Tecnologias e técnicas

| Tecnologia | Para que usei |
|---|---|
| **Python 3** | Orquestração do pipeline ETL (`0_testar_ambiente.py`, `1_extrair.py`, `2_transformar.py`) e execução das análises |
| **gdown** | Download automático do arquivo compactado (`cpgf_2025.zip`) com os 12 extratos mensais do Google Drive |
| **pandas** | Leitura dos CSVs em blocos (`chunks` de 20.000 linhas), manipulação tabular e integração com consultas SQL |
| **MySQL 8.0** | Armazenamento nas camadas Raw, Silver e Gold, integridade referencial (PK/FK/CHECK) e agregações SQL |
| **SQL** | Normalização `RAW -> SILVER`, criação de `VIEW`s (`vw_transacao_completa`, `vw_gold_gasto_orgao_mes`) e consultas analíticas |
| **Matplotlib e Seaborn** | Construção e exportação dos 16 gráficos de análise em PNG (`graficos/`) e do diagrama DER (`docs/der.png`) |
| **Jupyter Notebook** | Documentação interativa das perguntas P1–P15, investigações I1–I5 e conclusão executiva (`notebooks/3_analise.ipynb`) |
| **Git e GitHub** | Versionamento por feature branches (`feature/*` e `docs/*`), Conventional Commits e integração organizada na `main` |

## 3. Arquitetura do pipeline

O projeto segue a **arquitetura Medallion** em três camadas sobre o banco `cartao_corporativo`:

1. **Extração (`Drive -> Raw`):** o script `scripts/1_extrair.py` baixa o `.zip` do Google Drive para `data/`, extrai os 12 CSVs mensais (`202501_CPGF.csv` a `202512_CPGF.csv`) e carrega todas as **160.799 linhas** sem alterações na tabela `raw_cpgf` (todas as colunas em `VARCHAR`).
2. **Transformação (`Raw -> Silver`):** o script `scripts/2_transformar.py`, apoiado pelas funções de `scripts/transformacoes.py`, limpa espaços, converte valores (`1.500,50` → `DECIMAL(12,2)`) e datas (`DATE`), transforma códigos negativos (`-1`, `-2`, `-11`) em `NULL`, marca transações sigilosas (`sigilosa = 1`) e distribui os dados em **4 tabelas normalizadas**: `silver_orgao` (189 linhas), `silver_unidade_gestora` (1.215 linhas), `silver_favorecido` (38.482 linhas) e `silver_transacao` (160.799 linhas).
3. **Consumo (`Silver -> Gold`):** o notebook `notebooks/3_analise.ipynb` cria a `VIEW` de apoio `vw_transacao_completa` (com `LEFT JOIN` em `silver_favorecido` para não descartar saques e sigilosos), responde às perguntas P1–P15 e investigações I1–I5, e materializa a camada agregada mensal por órgão superior tanto em tabela física (`gold_gasto_orgao_mes`, 328 linhas) quanto em `VIEW` (`vw_gold_gasto_orgao_mes`).

## 4. Diagrama Entidade-Relacionamento (DER)

![DER da camada Silver](docs/der.png)

- **`silver_orgao` (`cod_orgao` PK):** armazena os 189 órgãos e seus respectivos órgãos superiores/ministérios.
- **`silver_unidade_gestora` (`cod_ug` PK, `cod_orgao` FK):** representa as 1.215 unidades gestoras que operam o cartão; cada órgão possui várias unidades gestoras (**1:N**).
- **`silver_favorecido` (`cod_favorecido` PK):** reúne os 38.482 recebedores identificados (CNPJ para `PJ` e CPF mascarado para `PF`, validados por `CHECK (tipo_favorecido IN ('PJ', 'PF'))`).
- **`silver_transacao` (`id_transacao` PK, `cod_ug` FK, `cod_favorecido` FK anulável):** concentra as 160.799 transações, com `valor > 0` e `sigilosa IN (0, 1)`. Cada unidade gestora realiza várias transações (**1:N**), e cada favorecido recebe várias transações (**1:0..N** via `LEFT JOIN`, pois saques e despesas sigilosas ficam com `cod_favorecido = NULL`).
- **Relação lógica Órgão × Favorecido (N:N):** um mesmo órgão compra de vários fornecedores e um mesmo fornecedor (como a `PAGAR.ME S.A.`, que atendeu 95 órgãos) vende para vários órgãos; essa relação N:N é resolvida no banco pela tabela de fatos `silver_transacao` (ligada indiretamente ao órgão via `silver_unidade_gestora`).

## 5. Como executar

1. **Criar e ativar o ambiente virtual e instalar as dependências:**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **Configurar as credenciais do MySQL:** crie o arquivo `.env` na raiz do projeto com as variáveis abaixo e preencha `MYSQL_PASSWORD` com a sua senha do MySQL:
   ```env
   MYSQL_HOST=localhost
   MYSQL_PORT=3306
   MYSQL_USER=root
   MYSQL_PASSWORD=sua_senha_aqui
   MYSQL_DATABASE=cartao_corporativo
   ```
3. **Criar o banco e as tabelas:** execute `sql/0_criar_banco.sql` no MySQL Workbench (ou cliente MySQL) e valide o ambiente:
   ```bash
   python scripts/0_testar_ambiente.py
   ```
4. **Executar o pipeline de extração e transformação:**
   ```bash
   python scripts/1_extrair.py
   python scripts/2_transformar.py
   ```
5. **Executar o notebook de análise:** abra `notebooks/3_analise.ipynb` no VS Code ou Jupyter (usando o kernel da `.venv`) e execute todas as células de cima para baixo (`Restart & Run All`).

## 6. Principais insights

### 1. Gasto total de R$ 122,25 milhões e forte crescimento ao longo do ano (`P1`, `I1`)
Em 2025, o cartão corporativo movimentou **R$ 122.252.502,30** em **160.799 transações**, saltando de **R$ 17,41 milhões** no 1º trimestre para **R$ 43,79 milhões** no 4º trimestre (**+151,6%**). Dezembro atingiu o pico mensal de **R$ 19,48 milhões** (alta de **R$ 6,90 milhões** frente a novembro), puxada por Polícia Federal (+R$ 1,97 milhão) e Presidência da República (+R$ 1,30 milhão).

![Gasto trimestral com o cartão corporativo](graficos/p01_gasto_trimestre.png)

### 2. Polícia Federal e Presidência da República concentram quase metade dos gastos (`P4`, `P13`, `I2`)
A **Polícia Federal** liderou os gastos com **R$ 33,44 milhões** (31.819 transações, sendo **78,7%** sigilosos), seguida pela **Presidência da República** (**R$ 22,57 milhões**, **99,4%** sigilosos) e pelo **Comando do Exército** (**R$ 10,78 milhões**). Juntas, Polícia Federal (R$ 26,31 milhões) e Presidência (R$ 22,44 milhões) concentram **96,3%** de todo o gasto sigiloso do governo.

![Top 10 órgãos por gasto total](graficos/p04_top10_orgaos.png)

### 3. Mais da metade do dinheiro vai para destinos não identificados (`P7`, `P13`)
Ao somar despesas sigilosas, saques em dinheiro e compras públicas sem favorecido cadastrado, **54,63%** do valor movimentado (**R$ 66,79 milhões** em 59.915 transações) não identifica quem recebeu o recurso. Empresas (**PJ**) receberam **R$ 50,46 milhões** (41,3%, em 94.790 transações) e pessoas físicas (**PF**) receberam **R$ 5,00 milhões** (4,1%, em 6.094 transações).

![Gasto por tipo de favorecido](graficos/p07_tipo_favorecido.png)

### 4. Intermediadoras de pagamento lideram o ranking empresarial (`P8`, `P9`, `I3`)
A empresa que mais recebeu em 2025 foi a intermediadora **PAGAR.ME S.A.** (**R$ 607,15 mil** em 631 transações para 95 órgãos), superando redes físicas como Leroy Merlin (R$ 399,55 mil) e Kalunga (R$ 368,04 mil, com 145 filiais). Ao todo, **38 intermediadoras** somaram **R$ 1,76 milhão** (**3,50%** de todo o gasto PJ), ocultando o lojista final mesmo em compras públicas.

### 5. Saques no IBGE e compras internacionais sem favorecido (`P10`, `P12`, `I4`)
O **IBGE** respondeu pelo maior volume de saques em dinheiro vivo (**R$ 5,57 milhões**, equivalentes a **63,0%** do seu gasto total). Já nas compras não sigilosas, **todas as 10 maiores transações** (de R$ 40,00 mil a R$ 76,28 mil — 8 delas em moeda estrangeira) não trazem o nome do favorecido, e **68 das 192 compras acima de R$ 10 mil** (**R$ 1,62 milhão**) também têm favorecido nulo.

### 6. O sigilo ultrapassa 40% do gasto e se concentra em 8 órgãos (`P13`, `P15`)
As despesas sigilosas somaram **R$ 50,60 milhões** (**41,39%** do total anual) em 38.663 transações, presentes em apenas **8 órgãos**. Quatro deles superam a média geral de sigilo: **Presidência da República (99,4%)**, **Gabinete da Vice-Presidência (98,9%)**, **Polícia Federal (78,7%)** e **Polícia Rodoviária Federal (49,5%)**.

![Percentual sigiloso nos 8 órgãos com transações sigilosas](graficos/p15_pct_sigiloso_orgao.png)

## 7. Transparência: o que dá e o que não dá para fiscalizar

Com base na investigação `I5`, a fiscalização cidadã pelos dados abertos alcança apenas **45,37%** do valor gasto (**R$ 55,46 milhões** em compras públicas com CNPJ ou CPF identificado) — e mesmo nessa fatia há perda de visibilidade quando o pagamento passa por intermediadoras. Nos outros **54,63%** (**R$ 66,79 milhões**), não há como saber quem recebeu o dinheiro: nas **38.663 transações sigilosas** (`R$ 50,60 milhões`), **zero** registros trazem data da compra, portador ou favorecido, e **27.961 lançamentos** (**72,3%**) repetem o valor exato de **R$ 1.000,00** (`R$ 27,96 milhões`). Somam-se a isso **R$ 9,34 milhões** em saques em dinheiro e **R$ 6,85 milhões** em compras públicas sem favorecido (majoritariamente internacionais). Assim, os dados permitem monitorar **quem gasta, quanto, em qual mês e a evolução por órgão**, mas impedem o cidadão de auditar o destinatário final em mais da metade do orçamento do cartão.

## 8. Limitações e melhorias futuras

- **Limitações da base:** não há descrição dos itens ou serviços comprados, justificativa administrativa da despesa, nem identificação do estabelecimento final em compras internacionais, saques, transações sigilosas ou intermediadas por carteiras/maquininhas.
- **Melhorias futuras:** cruzar os CNPJs favorecidos com a base da Receita Federal (CNAE e quadro societário) para identificar o setor econômico de cada fornecedor, além de automatizar alertas de fracionamento (compras repetidas no mesmo dia, portador e favorecido, como observado na `I4`) em um painel interativo.
