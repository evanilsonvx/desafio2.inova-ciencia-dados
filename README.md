# README

# Desafio 02 — Investigue uma pergunta com Python

**Equipe SuperTech**

Análise exploratória dos pedidos de uma loja de roupas online da Grande São Luís (agosto a outubro de 2026), feita para a trilha de Ciência de Dados.

## Integrantes

- Evanilson Alves dos Santos Ximenes
- Sarah Monteiro

## Estrutura do repositório

```
├── dados/
│   └── loja_roupas_online.csv    # base original, sem alterações
├── analise_loja_roupas.ipynb     # notebook executado e comentado
└── README.md
```

## Base de dados

`loja_roupas_online.csv`: 428 registros de pedidos com canal de venda, cidade, uso de cupom, quantidade de peças, valor total e avaliação do cliente. É uma base fictícia, fornecida pela trilha.

**Tratamentos feitos:** remoção de 8 linhas duplicadas; padronização de `canal`, `cidade` e `usou_cupom`; conversão de datas escritas em dois formatos; retirada de 2 valores com erro evidente de digitação (R$ 29.085 e R$ 4.457). Avaliações vazias foram mantidas. A base tratada tem 418 pedidos.

## Perguntas

1. **Clientes que usam cupom gastam mais por pedido?** (teste de hipótese)
2. **Qual canal vende mais?**
3. **Em que mês a loja vendeu mais?**

## Principais conclusões

1. **Cupom:** sim. O ticket médio com cupom é de ~R$ 192, contra ~R$ 168 sem cupom. O teste t de Welch deu **valor-p ≈ 0,02** (< 0,05), então a diferença é estatisticamente significativa. Os dois grupos compram a mesma quantidade de peças; quem usa cupom leva peças mais caras.
2. **Canal:** o **Instagram** lidera em pedidos (43%) e em faturamento. O **WhatsApp** tem menos pedidos, mas o maior ticket médio (~R$ 190).
3. **Mês:** **outubro** teve o maior faturamento total (~R$ 24,9 mil). Na média por dia, setembro fica à frente. A diferença entre os meses é de cerca de 3%, ou seja, as vendas estão estáveis.

## Como executar

```bash
pip install pandas matplotlib scipy jupyter
jupyter notebook analise_loja_roupas.ipynb
```

No Jupyter, use **Kernel → Reiniciar e executar tudo**. O notebook lê a base pelo caminho relativo `dados/loja_roupas_online.csv`.

## Arquivos
- `dados/loja_roupas_online.csv`: base original, sem alterações
- `dados/loja_roupas_online_tratado.csv`: base depois da limpeza (418 pedidos)
- `analise_loja_roupas.ipynb`: notebook com a análise completa, tabelas e gráficos
- `requirements.txt`: bibliotecas necessárias para rodar o notebook

## Como rodar
- **Só ver:** abra o notebook aqui no GitHub; as tabelas e os gráficos aparecem sem instalar nada.
- **No computador:** com Python 3.10+, baixe o repositório, rode `pip install -r requirements.txt`, abra o Jupyter e use "Reiniciar e executar tudo". O notebook precisa ficar na mesma pasta que `dados/`.
