# Duração e concentração do sucesso de artistas no Brasil

Análise descritiva das fases de sucesso no mercado brasileiro, comparando a época do disco (certificados da Pró-Música Brasil, 1990–2015) e a época do streaming (as 200 músicas mais tocadas do Spotify no Brasil, 2017–2020).

**Autora:** Agatha Alessandra Pinheiro Julião
**Matrícula:** 4052026000979
**Disciplina:** Análise de Dados e Boas Práticas (MVP)
**Versão:** 18/12/2026

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/agathajuliao-source/mvp-sucesso-musical-brasil/blob/main/analise_hot_streak_br.ipynb)

## O que o trabalho responde

- **H1.** A fase típica na época do disco dura 24 meses. No Spotify, dura 2,8 meses, cerca de 8,7 vezes menos.
- **H2.** Poucos artistas não concentram uma fatia maior do tempo no Spotify. Os 10% com mais meses ficam com 19,8% do tempo digital e 22,5% do tempo da época do disco.

O recorte é o sucesso no mercado brasileiro, não a nacionalidade do artista. Não há modelo de aprendizado de máquina.

## Como executar

1. Clique no selo **Abrir no Colab**.
2. Entre com a conta Google, se o Colab pedir.
3. No menu, **Ambiente de execução** e depois **Executar tudo**.
4. A célula de carga lê os dois CSV pela URL raw deste repositório. As duas linhas de MD5 devem aparecer como `True`.

Não é preciso baixar o zip do Zenodo nem enviar arquivo para o Colab. Se a URL do GitHub falhar, a mesma célula busca os arquivos no zip público do Zenodo.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `analise_hot_streak_br.ipynb` | Notebook do trabalho |
| `digital_artist_hot_streak_summary.csv` | 599 fases de sucesso no Spotify |
| `physical_artist_hot_streak_summary.csv` | 772 fases de sucesso na época do disco |
| `README.md` | Este arquivo |

Os CSV usam tabulação como separador. O notebook confere o MD5 `492ce57475a140c71d907306fa33a72b` (digital) e `42a456c29d81f582073f7054b1b334dc` (físico).

## Dados

Fonte original: Oliveira, G. P. et al. (2021). *MUHSIC: An open dataset with temporal musical success information* (Version 3) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.5591015

Licença: CC BY 4.0. Os certificados físicos foram reunidos pelos autores a partir da Pró-Música Brasil (antiga ABPD). O streaming é o ranking semanal do Spotify no Brasil.

## Ambiente

Python 3 com pandas, numpy, matplotlib e seaborn. O Google Colab já traz esses pacotes. Não é usado scikit-learn, porque a análise é descritiva.

## Uso de IA

A declaração está na seção 8 do notebook. O Gemini ajudou a escolher o recorte. O Grok, no Cursor, ajudou a montar o código e a revisar o texto. A execução e a responsabilidade pelo texto são da autora.
