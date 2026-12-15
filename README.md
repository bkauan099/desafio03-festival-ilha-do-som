# Desafio 03: O Mistério do Festival Ilha do Som

Análise de Ciência de Dados que cruza os relatos do público com as vendas por horário para descobrir a causa raiz do prejuízo (~25%) nos bares e na praça de alimentação do festival.

## Squad: DEF 3 equipe

| Integrante | Trilha |
|---|---|
| Vinicius Lira Caldas | Ciência de Dados |
| Bruno Kauan Rodrigues Silva | Ciência de Dados |
| Elanne Christine Costa Silva | Ciência de Dados |
| Lucas David Martins de Jesus | Ciência de Dados |
| Vyktor Gabryel Costa de Souza | Automação e AI |
| Ryan Daniel Silva Pereira | Automação e AI |

**Ferramenta usada:** Python (pandas, matplotlib, seaborn), no notebook [`analise/analise.ipynb`](analise/analise.ipynb).

**Planilha do squad:** https://docs.google.com/spreadsheets/d/1-nv2axCQqYfscXXGSi_RnaEQqj9D_Q2IrCN6eUT8g94/edit?usp=sharing

## Estrutura do repositório

```
dados/
  vendas_original.csv   base de vendas como veio da produtora (134 linhas)
  relatos.csv           aba Relatos (contrato de entrada, 49 relatos)
  vendas_tratada.csv    base de vendas depois da limpeza (128 linhas)
  cruzamento.csv        local x faixa horária (16 linhas, mesmas colunas da aba Cruzamento)
  resumo.csv            os 5 campos do contrato de saída
analise/
  analise.ipynb         notebook executado, nas etapas do Passo 3
  planilha_squad.xlsx   abas Relatos, Vendas, Cruzamento e Resumo, prontas para colar na planilha do squad
imagens/
  mapa_vendas.png  mapa_relatos.png  mapa_estrelas.png  grafico_noite.png  correlacao.png
requirements.txt
```

Para rodar de novo: `pip install -r requirements.txt` e abrir `analise/analise.ipynb`.

## Como fizemos

1. **Tratamento das vendas.** Padronizamos os setores (`bar central`, `Bar Principal` e `Praca de Alimentacao` viraram os nomes oficiais), unificamos as faixas (`16:00-18:00` → `16h - 18h`), convertemos o valor em texto (`"R$ 1.239,64"`) para número, padronizamos `estoque_zerado` (`NÃO`/`SIM`) e removemos 6 linhas repetidas. Todos os números de conferência da aba LEIA-ME bateram: 134 → 128 linhas, 4 setores, 4 faixas, R$ 225.993,47 vendidos e 339 transações recusadas.
2. **Preparação dos relatos.** Criamos `hora` e `faixa_horaria` a partir de `data_hora` e separamos os relatos de problema (Fila, Estoque, Pagamento) dos 4 pontos de venda: 39 dos 49 relatos (bate com a conferência). Antes dos relatos reais, testamos o mesmo fluxo com 12 relatos inventados.
3. **Cruzamento.** Somamos vendas e relatos por local e faixa horária, juntando os dois dias (14/11 e 15/11), num total de 16 linhas (Bar Central 16h - 18h = R$ 5.665,44, como na conferência). Depois calculamos a variação de cada faixa em relação à faixa anterior do mesmo local.
4. **Mapas de calor.** Um de vendas e um de relatos de problema, com local nas linhas e faixa horária nas colunas.
5. **Ponto crítico.** Entre as combinações em que as vendas caíram em relação à faixa anterior, escolhemos a que tem mais relatos de problema (roteiro "Do mapa ao ponto crítico").

## Mapas de calor

![Mapa de vendas](imagens/mapa_vendas.png)

![Mapa de relatos](imagens/mapa_relatos.png)

## Respostas às 3 perguntas

**1. Em qual horário e setor houve mais reclamação?**
Na **Praça de Alimentação entre 20h e 22h**, com **10** relatos de problema; nenhuma outra combinação passa de 5. A faixa **20h - 22h** concentra 22 dos 39 relatos de problema. Por local, o Bar Central tem 12 e a Praça de Alimentação 11.

**2. Qual foi o principal motivo das reclamações em cada local?**

| Local | Fila | Estoque | Pagamento | Principal motivo |
|---|---|---|---|---|
| Bar Central | **5** | 4 | 3 | Fila |
| Bar Lagoa | **3** | 1 | **3** | Fila e Pagamento (empate) |
| Bar Palco Principal | 3 | 2 | **4** | Pagamento |
| Praça de Alimentação | 3 | **5** | 3 | Estoque |

**3. Onde e quando as reclamações coincidem com a queda nas vendas?**
Na **Praça de Alimentação, 20h - 22h**: 10 relatos de problema e vendas **18,5% menores** que na faixa anterior (R$ 33.803,26 → R$ 27.538,66, R$ 6.264,60 a menos), justamente no maior ponto de venda do festival e na hora do jantar. Nos dados de meia em meia hora, o estoque aparece como zerado a partir das 20h nos dois dias e, às 21h, as transações recusadas sobem para 26 (14/11) e 25 (15/11) enquanto as vendas caem cerca de 75% em relação às 20h30.

A reclamação mais frequente no festival inteiro é **Fila** (14 relatos), mas o problema que mais custou dinheiro foi a **falta de estoque** na Praça de Alimentação, agravada por falhas no pagamento no mesmo horário.

| Local + faixa com queda nas vendas | Relatos de problema | Variação |
|---|---|---|
| **Praça de Alimentação, 20h - 22h** | **10** | **-18,5%** |
| Bar Central, 22h - 00h | 5 | -33,9% |
| Bar Palco Principal, 22h - 00h | 3 | -20,0% |
| Praça de Alimentação, 22h - 00h | 1 | -21,0% |
| Bar Lagoa, 22h - 00h | 1 | -13,7% |

## Resumo (contrato de saída)

| Campo | Valor |
|---|---|
| ponto_critico | Praça de Alimentação, 20h - 22h |
| principal_motivo | Estoque |
| qtd_relatos_ponto_critico | 10 |
| variacao_vendas | -18,5% |
| recomendacoes | as 3 abaixo |

## Recomendações para a diretoria

1. **Reabastecer a Praça de Alimentação antes do jantar:** dimensionar o estoque pelo pico de 18h-20h (R$ 33,8 mil nos dois dias) e programar uma reposição às 19h30, pois o estoque zerou a partir das 20h e as vendas caíram 18,5% entre 20h e 22h.
2. **Criar contingência de pagamento nos horários de show (20h-22h):** internet dedicada e redundante para maquininhas, fichas e pulseiras, maquininhas reserva com modo offline e um ponto de recarga extra; às 21h a Praça teve 26 e 25 transações recusadas e vendeu cerca de 75% menos que meia hora antes.
3. **Manter todos os caixas abertos e separar compra de retirada entre 18h e 22h nos bares:** começar pelo Bar Central, que operou com só 2 caixas na maior parte de 18h-20h e concentra 5 dos 14 relatos de fila do festival.

## Bônus

- **Média de estrelas por local e horário:** `imagens/mapa_estrelas.png`. A Praça de Alimentação em 20h - 22h tem média 1,6 estrela.
- **Autores:** 49 autores diferentes em 49 relatos, então as reclamações não vêm de um grupo pequeno de pessoas.
- **Gráfico da noite:** `imagens/grafico_noite.png`, com as vendas por meia hora nos dois dias. Ele mostra o colapso da Praça às 21h.
- **Correlação:** entre relatos de problema e variação das vendas, r = -0,35 (n = 12); com transações recusadas, r = -0,29. Com tão poucos pontos é só uma indicação: a evidência mais forte está no detalhe de meia em meia hora.

![Gráfico da noite](imagens/grafico_noite.png)
