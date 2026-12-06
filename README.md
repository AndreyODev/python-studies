# Python Studies

Repositório de estudos de Python com exercícios e pequenos programas da faculdade, organizados em três pastas por tema. São scripts independentes, executados no terminal, e alguns notebooks Jupyter.

## Conteúdo

| Pasta | Arquivos | Tema |
|---|---|---|
| [`pensamento-computacional/`](pensamento-computacional) | 51 scripts `.py`, 5 notebooks | Lógica de programação: variáveis e tipos, condicionais, laços (`for`/`while`), listas, funções, geração de senhas, cálculos (IMC, média, tabuada, bônus e metas de vendas), FizzBuzz e tratamento de dados |
| [`algoritmos/`](algoritmos) | 51 scripts `.py`, 1 notebook | Algoritmos clássicos: ordenação (Bucket, Counting, Heap, Merge, Quick e Radix Sort), buscas sequencial e binária, recursão (fatorial, Fibonacci, contagem de dígitos), cifra de César, palíndromo e pequenos sistemas (reservas, entregas, estoque e tarefas) |
| [`poo/`](poo) | 19 scripts `.py` | Programação orientada a objetos: classes (`Animal`, `Carro`, `Pessoa`, `banco`), encapsulamento, herança e polimorfismo |

## Como executar

Não há arquivo de dependências. A maioria dos scripts usa apenas a biblioteca padrão (por exemplo, `random`, `string` e `time`); `pensamento-computacional/pandas.py` importa o pandas e os notebooks exigem Jupyter.

```bash
python3 "algoritmos/Fatorial.py"
```

Em `poo/`, alguns arquivos importam outros da mesma pasta (por exemplo, `main.py` usa `Carro`), então execute-os de dentro dela:

```bash
cd poo
python3 main.py
```

Os scripts são material de estudo e podem solicitar entrada pelo teclado.
