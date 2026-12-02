# Comparação de LLMs com Hugging Face

Atividade prática de comparação de modelos de linguagem em Python.

**Integrantes:** Rafael Consoleti e Ana Clara Lazzaro Gastão  
**Tema escolhido:** 3 - Comparação de Modelos.

<!-- Integrantes: Rafael Consoleti; Ana Clara Lazzaro Gastão. -->

## Problema

Qual dos dois modelos compactos atende melhor a perguntas simples, considerando correção, cumprimento da instrução e tempo de geração?

## Solução desenvolvida

O notebook usa a biblioteca **Transformers, da Hugging Face**, para carregar dois modelos prontos, enviar as mesmas perguntas e apresentar respostas e tempos. Não há treinamento e não é necessário contratar uma API.

| Modelo | Tamanho nominal | Identificador no Hugging Face |
|---|---:|---|
| SmolLM2-135M-Instruct | 135 milhões de parâmetros | `HuggingFaceTB/SmolLM2-135M-Instruct` |
| SmolLM2-360M-Instruct | 360 milhões de parâmetros | `HuggingFaceTB/SmolLM2-360M-Instruct` |

São duas versões da mesma família, ajustadas para seguir instruções. Os testes usam inglês, idioma principal desses modelos, com documentação em português. São modelos de linguagem compactos, também chamados SLMs. Este projeto compara as duas versões, não dois provedores comerciais.

## Como executar

1. Acesse [Google Colab](https://colab.research.google.com/).
2. Selecione **Arquivo > Fazer upload de notebook** e envie `comparacao_llms.ipynb`. Também é possível abri-lo pela opção GitHub, depois da publicação.
3. Selecione **Ambiente de execução > Executar tudo**.
4. Aguarde a instalação e o download. A primeira execução precisa de internet e pode levar vários minutos.
5. Confira as respostas no notebook e os arquivos da pasta `resultados`.

É possível executar em CPU. O código usa GPU se disponível. Para comparar tempos, mantenha os dois modelos na mesma máquina. Nenhuma chave ou senha deve ser colocada no notebook.

## Metodologia

- Quatro perguntas: capital da França, multiplicação, extração de informação e definição de banco de dados.
- Mesmos prompts e parâmetros de geração para os dois modelos.
- Um aquecimento por modelo, fora da amostra.
- Três medições por pergunta, total de 24 gerações medidas quando ambos concluem os testes.
- Geração sem amostragem (`do_sample=False`) e limite de 64 tokens novos.
- Cronometragem somente de `generate()`, com sincronização de GPU quando necessário. Instalação, download, carregamento, tokenização e decodificação ficam fora do tempo.
- Mediana por pergunta e mediana geral. A taxa agregada usa a soma dos tokens dividida pela soma dos tempos.
- Avaliação qualitativa das respostas completas, separando correção de cumprimento da instrução.

A referência das três primeiras perguntas é, respectivamente, `Paris`, `56` e `3`. Na quarta, espera-se uma explicação de banco de dados como uma coleção organizada de dados que pode ser armazenada, consultada e gerenciada.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `comparacao_llms.ipynb` | Código, explicações e saídas da execução |
| `apresentacao.pdf` | Exatamente três slides: problema, solução e resultados |
| `README.md` | Descrição, reprodução, resultados e referências |

## Resultados da execução de 30/11/2026

Execução real em CPU, Python 3.12.14, PyTorch 2.5.1+cpu e Transformers 4.46.3. Foram registradas 8 respostas consolidadas, 24 medições e nenhum erro. As três repetições de cada pergunta produziram a mesma resposta. Os detalhes e as revisões dos pesos estão em `resultados/ambiente.json`.

| Critério | SmolLM2-135M-Instruct | SmolLM2-360M-Instruct |
|---|---|---|
| Capital da França | Correto, mas acrescentou uma frase | Correto, respondeu apenas Paris |
| 7 × 8 | Correto, mas acrescentou uma frase | Correto, mas acrescentou uma frase |
| Quantidade comprada por Ana | Incorreto: concluiu 8 | Correto: 3 |
| Definição de banco de dados | Adequada, em uma frase | Adequada, em uma frase |
| Acertos nas 3 perguntas objetivas | 2/3 | 3/3 |
| Mediana geral de geração | 0,671 s | 0,592 s |
| Taxa agregada de geração | 30.67 tokens/s | 12.57 tokens/s |

**Conclusão:** o 360M respondeu corretamente às três perguntas objetivas e seguiu melhor o pedido de resposta curta na capital e na extração. O 135M gerou mais tokens por segundo. Neste pequeno teste, o 360M foi a escolha mais adequada quando a prioridade era a correção das respostas.

A mediana geral menor do 360M não significa maior velocidade por token: ele gerou respostas muito mais curtas em duas perguntas. Na definição de banco de dados, ambos geraram 30 tokens e o 135M apresentou menor tempo. Compare também os resultados por pergunta em `resultados/respostas.csv`.

A avaliação de qualidade acima é qualitativa, feita pela leitura das saídas completas com apoio do ChatGPT. Ela separa correção e formato. A pergunta de conceito não entra no placar de três questões objetivas.

## Limitações

Quatro perguntas não representam todos os usos de um modelo. Três repetições ajudam a observar tempos, mas não acrescentam novas perguntas. O resultado depende do hardware, das versões, do idioma, dos prompts e do comprimento das saídas. Não medimos memória nem custo financeiro. Modelos dessa escala podem produzir erros factuais, como o observado na extração. Os resultados não demonstram que um dos modelos seja superior em geral.

## Referências

- Hugging Face. [SmolLM2-135M-Instruct: model card](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct).
- Hugging Face. [SmolLM2-360M-Instruct: model card](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct).
- Hugging Face. [Text generation, Transformers 4.46.3](https://huggingface.co/docs/transformers/v4.46.3/en/llm_tutorial).
- Hugging Face. [Chat templates, Transformers 4.46.3](https://huggingface.co/docs/transformers/v4.46.3/en/chat_templating).
- OpenAI. [ChatGPT](https://chatgpt.com/), utilizado como apoio na elaboração do código, da documentação, dos slides e da avaliação qualitativa das saídas.

Consulta às referências: 30/11/2026, horário de Brasília.
