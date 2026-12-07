<img src="https://drive.google.com/thumbnail?id=1F9ZayTh5WS-dyqXuZ1eFlD7_pl5naQwv&sz=w1000" alt="Logo MicroHub" width="500">

# File-analysis
Repósitorio onde os arquivos .csv se encontram, para futuras análises no R utilizando Google Colab

O File Analysis é um repositório do projeto MicroHub que reúne os scripts em Python usados para **simular um ano de dados** e os arquivos ".csv" gerados por essas simulações. Esses arquivos foram feitos para serem utilizados em análises no **Google Colab**. Os dois principais componentes são:

- Arquivo de simulação de dados
- Arquivos CSV gerados 

## Simulação dos dados

Na pasta "simulações" se encontra o código em Python que simula o período de um ano das instâncias de um e-commerce, gerando dados sobre as capturas das instâncias, como: porcentagem de CPU usada, frequência da CPU, porcentagem da RAM, porcentagem da memória swap, quantidade de processos, quantidade de processos zumbis, upload de bytes, downloads de bytes, uso de disco e valor estimado de gasto da determinada instância no dia da captura. O script produz um arquivo ".csv" com o resultado da simulação.

## Arquivos CSV

Os dados gerados pelas simulações ficam salvos em ".csv", prontos para serem carregados em ferramentas de análise, sendo suas colunas:
            'nome_instancia',
            'nome_microsservico',
            'porcentagem_cpu',
            'frequencia_cpu',
            'porcentagem_ram',
            'porcentagem_mem_swap',
            'qtd_processos',
            'qtd_zumbis',
            'bytes_upload',
            'bytes_download',
            'disco',
            'data_hora',
            'valor_estimado'.

## Análise no Google Colab

Os arquivos CSV podem ser lidos diretamente do GitHub em um notebook do Google Colab, sem precisar baixá-los:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/microhub-project/file-analysis/main/data_simulacao1.csv"
df = pd.read_csv(url) ou df <- read.csv(url)_
df.head()
```
Também é possível enviar o arquivo manualmente para o Colab (aba **Arquivos**, ícone de upload) e carregá-lo com `pd.read_csv("data_simulacao1.csv")`.

## Tecnologias

- Python 3.2
- Bibliotecas importadas: csv, random e time

## Equipe MicroHub
 
- [Amanda Cardoso Reys](https://github.com/amandareys)
- [Andy Lin Araujo](https://github.com/Andylinaraujo)
- [Gabriel Matias da Palma](https://github.com/GabrielMatiasDaPalma)
- [Juan Oliveira Rodrigues](https://github.com/Juan-Oliveira-Rodrigues)
- [Lucas Raphael Garcia Quinália](https://github.com/lucasquinalia)
- [Yuri Aguilera Proença](https://github.com/aguilera-yuri)

