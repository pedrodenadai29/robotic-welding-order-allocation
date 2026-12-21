# Distribuição de Ordens de Produção para Robôs de Solda

![Python](https://img.shields.io/badge/Python-16324F?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-096B66?style=flat-square) ![Matplotlib](https://img.shields.io/badge/Matplotlib-365B89?style=flat-square) ![PDF](https://img.shields.io/badge/PDF-635084?style=flat-square)

**Demonstração:** Scripts Python locais com exemplos CSV e ODS sintéticos.

[English](README.md) · [GitHub Actions](https://github.com/pedrodenadai29/robotic-welding-order-allocation/actions)

Ferramentas em Python para distribuir ordens de produção entre robôs de solda, gerar relatórios diários de ocupação e acompanhar historicamente o percentual de ordens direcionadas à automação. A publicação utiliza exemplos sintéticos.

## Exemplo ilustrativo

A carga de um robô depende da duração de cada ordem. Contar ordens pode sugerir equilíbrio mesmo quando há pouca capacidade disponível.

| Situação | Como interpretar |
| --- | --- |
| Robô A: 2 ordens de 240 min | 480 de 528 min ocupados. Restam 48 min. |
| Robô B: 4 ordens de 90 min | 360 de 528 min ocupados. Restam 168 min, sujeitos à compatibilidade da próxima peça. |

## Demonstração visual

![Prévia de Distribuição de Ordens de Produção para Robôs de Solda](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/62da3233e672928a9a16a955457846fcb3aaae50/docs/previews/distribuicao-ordens-robos.jpg)

## Quais ordens cabem na programação do dia?

1. Confira os códigos de peças e os tempos unitários do CSV antes de carregar as ordens da programação ODS. Preserve os zeros à esquerda nas duas fontes.
2. Execute a distribuição. As regras de compatibilidade restringem os robôs elegíveis e os tempos acumulados orientam o balanceamento da carga.
3. Confira as ordens sem alocação e os minutos livres por robô no relatório diário. O histórico mostra a participação da automação nas ordens, uma medida diferente da ocupação de cada equipamento.

## Fluxo de trabalho

```mermaid
flowchart TD
    A["Ordens ODS"] --> D["Alocação"]
    B["Tempos CSV"] --> D
    C["Regras por robô"] --> D
    D --> E["Carga diária"]
    D --> F["Sem alocação"]
```

**Para explorar o código** · [Relatorio-das-Ordens-dos-Robos.py](Relatorio-das-Ordens-dos-Robos.py)

## Funcionalidades

### Distribuição diária

- Considera nove robôs configurados no código, com regras de direcionamento para equipamentos específicos e robôs gerais.
- Agrupa ordens semelhantes e distribui a carga dos robôs gerais pelo menor tempo acumulado.
- Considera **528 minutos disponíveis por robô/dia**.
- Mantém ordens não alocadas quando não há capacidade suficiente ou quando as regras não permitem o direcionamento.
- Gera gráfico de tempo trabalhado e ocioso e relatório PDF de ordens alocadas, não alocadas e resumo da programação.

### Análise histórica

O segundo script lê relatórios PDF, identifica a data no nome do arquivo e extrai o percentual do resumo. O gráfico apresenta os valores históricos, média móvel de sete relatórios, tendência linear, maior e menor valor.

## Arquivos do projeto

| Arquivo | Finalidade |
| --- | --- |
| [Relatorio-das-Ordens-dos-Robos.py](Relatorio-das-Ordens-dos-Robos.py) | Distribuição diária e geração do PDF. |
| [Grafico-da-Utilizacao-dos-Robos.py](Grafico-da-Utilizacao-dos-Robos.py) | Consolidação histórica dos PDFs e gráfico de tendência. |
| [pecas-robo.csv](pecas-robo.csv) | Exemplo sintético do cadastro de peças e tempos por unidade. |
| [ORDENS-REFERENTE-A-17.04.2025.ods](ORDENS-REFERENTE-A-17.04.2025.ods) | Exemplo de programação ODS. |

## Formato das entradas

### Cadastro de peças (CSV)

CSV separado por ponto e vírgula. Exemplo do arquivo versionado:

~~~csv
id;tempo
900002913;5
900004605;6
~~~

- `id`: código do item, lido como texto para preservar zeros à esquerda no CSV. Códigos no ODS devem ser armazenados como texto na origem; zeros perdidos em células numéricas não são recuperados.
- `tempo`: tempo de fabricação por unidade, em minutos.

### Programação (ODS)

A primeira planilha deve conter as colunas `item`, `Descrição`, `Qt. Ordem` e `Início`. A programação considera a referência de três dias úteis à frente. Para informar um arquivo específico, use `ROBOS_ODS`.

## Requisitos e instalação

Python 3.10 ou superior (requisito do leitor `pypdf`) e as bibliotecas utilizadas pelos dois scripts. O leitor PDF anterior, PyPDF2, foi substituído pela biblioteca mantida `pypdf`. Crie um ambiente virtual:

~~~bash
python -m venv .venv
~~~

Ative-o no Windows (Prompt de Comando): `.venv\Scripts\activate.bat`. No Linux/macOS: `source .venv/bin/activate`.

~~~bash
python -m pip install -r requirements.txt
~~~

## Configuração dos caminhos

| Variável de ambiente | Finalidade |
| --- | --- |
| `ROBOS_CSV` | Caminho do cadastro CSV de peças. |
| `ROBOS_ODS` | Caminho do arquivo ODS de programação. |
| `ROBOS_DIRETORIO` | Pasta de dados e saídas. |
| `ROBOS_RELATORIOS` | Pasta dos PDFs utilizados na análise histórica. |

Sem configuração adicional, a versão publicada utiliza os exemplos sintéticos versionados e a pasta `dados/` para saídas. Não é necessário copiar os exemplos para a Área de Trabalho ou renomeá-los para nomes antigos. Para usar outros arquivos, defina as variáveis de ambiente antes de executar os scripts.

## Execução

### Distribuição diária

Na pasta do projeto, execute:

~~~bash
python Relatorio-das-Ordens-dos-Robos.py
~~~

Arquivos de saída:

- `Tempo_Robos_DD_MM_YYYY.png`: gráfico de ocupação.
- `Pecas_e_Componentes_Relatorio_Ordens_DD_MM_YYYY.pdf`: relatório diário.

### Análise histórica

Coloque os PDFs diários no diretório de relatórios e, se necessário, configure `ROBOS_RELATORIOS`. Os nomes dos PDFs devem conter a data no formato `DD_MM_YYYY`.

~~~bash
python Grafico-da-Utilizacao-dos-Robos.py
~~~

O script gera o gráfico consolidado `Grafico-da-Utilização-dos-Robos.png` na pasta de saída.

## Premissas e limitações

- Robôs, tempos por peça, regras de direcionamento, robôs inativos e capacidade diária são parametrizados no código.
- A distribuição é baseada nas regras do script e nos tempos cadastrados; não representa integração em tempo real com APS ou ERP.
- A base CSV versionada é demonstrativa. Antes de usar resultados no planejamento, valide os códigos, tempos e regras vigentes no ambiente autorizado.

## Dados e publicação

Os arquivos de entrada versionados são exemplos sintéticos e os robôs da demonstração utilizam identificadores genéricos. Imagens, PDFs e planilhas operacionais anteriores foram retirados da árvore atual. Gráficos e relatórios podem ser gerados localmente. Dados reais devem permanecer em pasta local fora do Git. A remoção da versão atual **não remove cópias dos commits antigos**; a auditoria de histórico registra essa pendência separadamente.
