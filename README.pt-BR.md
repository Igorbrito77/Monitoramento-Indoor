# 📡 Monitoramento Indoor

[English](README.md) · **Português**

Descobre em que cômodo um dispositivo está pela intensidade do sinal de Wi-Fi (RSSI), sem GPS, que funciona mal em locais fechados.

O projeto usa a técnica de *Wi-Fi fingerprint*: cada lugar tem uma "assinatura" de sinal, formada pela força com que ele chega a cada sensor. Primeiro, as assinaturas de lugares conhecidos são coletadas. Depois, um classificador **KNN** compara novas leituras com elas para dizer o lugar.

Foi desenvolvido durante a graduação em Ciência da Computação na UFRRJ, com **Python**, **Scapy**, **pandas** e **scikit-learn**.

## Resultados

Os dados vêm de uma coleta em uma casa, com 3 sensores e 7 pontos de referência: sala, cozinha, banheiro, corredor e três quartos. São 547.677 leituras, incluídas no repositório.

Cada amostra é a média do sinal em um intervalo de tempo. Quanto maior o intervalo, mais estável a assinatura:

| Intervalo por amostra | Amostras por ponto | Acerto no teste |
|---|---|---|
| 1 segundo | 600 | 87% |
| 5 segundos | 100 | 93% |
| **10 segundos** | **60** | **98%** |

Em todos os casos, 70% das amostras foram para treino e 30% para teste. Como as duas partes vêm da mesma coleta, o acerto pode ser menor em outro dia ou com os móveis em outro lugar.

## Como reproduzir

Não precisa de placa de Wi-Fi especial, só do **Python 3.11**. O código usa uma forma de chamar o pandas que deixou de existir na versão 2, por isso o [`requirements.txt`](requirements.txt) fixa todas as versões:

```bash
git clone https://github.com/Igorbrito77/Monitoramento-Indoor.git
cd Monitoramento-Indoor
pip install -r requirements.txt
python script_validacao.py teste 60 10 0.3 N
```

| Parâmetro | No exemplo | O que é |
|---|---|---|
| 1 | `teste` | Nome usado nos arquivos gerados |
| 2 | `60` | Amostras por ponto de referência |
| 3 | `10` | Segundos de cada amostra |
| 4 | `0.3` | Parte das amostras usada no teste |
| 5 | `N` | `S` sorteia uma divisão nova a cada execução, e `N` repete sempre a mesma |

O script mostra a tabela de acertos por cômodo e gera dois arquivos: `leituras_sinal_teste.csv`, com as amostras, e `metricas_teste.csv`, com as métricas.

## Como coletar novos dados

1. Em cada ponto de referência, um notebook envia pacotes de Wi-Fi com um endereço MAC criado a partir do nome do lugar.
2. Os sensores espalhados pelo ambiente captam os pacotes e registram a força do sinal.
3. O MAC identifica de que ponto veio cada leitura.

Este repositório tem a parte do envio. Os sensores e o banco que guarda as leituras não estão aqui.

O envio exige Linux, acesso de administrador, o Scapy, que já está no `requirements.txt`, o pacote `aircrack-ng` e uma placa que aceite o modo monitor. Use apenas em redes e ambientes em que você tenha autorização.

```bash
sudo airmon-ng check kill          # encerra o que usa a placa, inclusive o Wi-Fi
sudo airmon-ng start wlp3s0        # ativa o modo monitor
sudo python script_coleta.py       # pede o nome do ponto, o tempo e o intervalo de envio
sudo airmon-ng stop wlp3s0mon      # volta ao modo normal
```

Troque `wlp3s0` pelo nome da sua placa. No `script_coleta.py`, ajuste também `iface` (a placa em modo monitor) e `addr1` (o MAC de destino).

## Arquivos

| Arquivo | O que faz |
|---|---|
| `script_coleta.py` | Cria o MAC do ponto de referência e envia os pacotes |
| `script_validacao.py` | Monta as amostras, treina o KNN e mede os acertos |
| `script_validacao_input.py` | O mesmo, mas pergunta os parâmetros na tela |
| `plotando_grafico_2d.py`, `plotando_grafico_parallel.py` | Desenham gráficos das amostras (pedem também `matplotlib` e `mlxtend`) |
| `pkts-tcc-igor.csv` | Leituras coletadas em fevereiro de 2021 |
| `geracao_pacotes.py` | Teste simples de envio de pacotes |
| `interface.py` | Primeira versão com janela, em Python 2 |
| `knn/` | Primeiros experimentos, com dados de sensores da UFRRJ. Dependem de uma API externa |
