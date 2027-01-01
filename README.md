# 📡 Indoor Positioning

**English** · [Português](README.pt-BR.md)

Finds which room a device is in from the strength of its Wi-Fi signal (RSSI), without GPS, which works poorly indoors.

The project uses a technique called *Wi-Fi fingerprinting*: each place has a signal "fingerprint", made up of how strongly the signal reaches each sensor. First, the fingerprints of known places are collected. Then a **KNN** classifier compares new readings with them to tell the place.

It was developed during my Computer Science degree at UFRRJ, in Brazil, with **Python**, **Scapy**, **pandas** and **scikit-learn**.

## Results

The data was collected in a house, with 3 sensors and 7 reference points: living room, kitchen, bathroom, hallway and three bedrooms. There are 547,677 readings, included in the repository.

Each sample is the average signal over a time interval. The longer the interval, the more stable the fingerprint:

| Interval per sample | Samples per point | Test accuracy |
|---|---|---|
| 1 second | 600 | 87% |
| 5 seconds | 100 | 93% |
| **10 seconds** | **60** | **98%** |

In every case, 70% of the samples were used for training and 30% for testing. Since both parts come from the same collection, accuracy may be lower on another day or with the furniture moved around.

## Reproducing the results

You don't need a special Wi-Fi card, just **Python 3.11**. The code calls pandas in a way that no longer exists in version 2, so [`requirements.txt`](requirements.txt) pins every version:

```bash
git clone https://github.com/Igorbrito77/Monitoramento-Indoor.git
cd Monitoramento-Indoor
pip install -r requirements.txt
python script_validacao.py teste 60 10 0.3 N
```

| Parameter | In the example | What it is |
|---|---|---|
| 1 | `teste` | Name used in the generated files |
| 2 | `60` | Samples per reference point |
| 3 | `10` | Seconds in each sample |
| 4 | `0.3` | Share of the samples used for testing |
| 5 | `N` | `S` draws a new split on every run, and `N` always repeats the same one |

The script shows a table of accuracy by room and generates two files: `leituras_sinal_teste.csv`, with the samples, and `metricas_teste.csv`, with the metrics.

## Collecting new data

1. At each reference point, a laptop sends Wi-Fi packets with a MAC address created from the name of the place.
2. The sensors placed around the environment pick up the packets and record the signal strength.
3. The MAC address identifies which point each reading came from.

This repository has the sending part. The sensors and the database that stores the readings are not here.

Sending requires Linux, administrator access, Scapy, which is already in `requirements.txt`, the `aircrack-ng` package and a card that supports monitor mode. Use it only on networks and in places where you have permission.

```bash
sudo airmon-ng check kill          # stops whatever is using the card, including Wi-Fi
sudo airmon-ng start wlp3s0        # turns on monitor mode
sudo python script_coleta.py       # asks for the point name, the duration and the sending interval
sudo airmon-ng stop wlp3s0mon      # goes back to normal mode
```

Replace `wlp3s0` with the name of your card. In `script_coleta.py`, also set `iface` (the card in monitor mode) and `addr1` (the destination MAC address).

## Files

| File | What it does |
|---|---|
| `script_coleta.py` | Creates the reference point's MAC address and sends the packets |
| `script_validacao.py` | Builds the samples, trains the KNN and measures the accuracy |
| `script_validacao_input.py` | The same, but asks for the parameters on screen |
| `plotando_grafico_2d.py`, `plotando_grafico_parallel.py` | Draw charts of the samples (they also need `matplotlib` and `mlxtend`) |
| `pkts-tcc-igor.csv` | Readings collected in February 2021 |
| `geracao_pacotes.py` | Simple packet sending test |
| `interface.py` | First version with a window, in Python 2 |
| `knn/` | First experiments, with data from sensors at UFRRJ. They depend on an external API |
