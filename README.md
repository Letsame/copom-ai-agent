# Assistente de IA para as Atas do Copom

Projeto prático de Processamento de Linguagem Natural da UFABC. O assistente resume atas do Comitê de Política Monetária (Copom) e responde perguntas sobre decisões da Selic, inflação e atividade econômica. As respostas apontam para a reunião e o parágrafo de origem e incluem links para as atas oficiais. [Fonte dos dados no Banco Central do Brasil](https://dadosabertos.bcb.gov.br/dataset/atas-comunicados-copom)

O notebook trabalha com as reuniões **280, 281 e 282**, realizadas entre agosto e novembro de 2026. A execução registrada contém **79 trechos** das três atas.

## Como o projeto funciona

```mermaid
flowchart TD
    A["API de atas do Banco Central"] --> B["Extração do HTML com Requests e BeautifulSoup"]
    B --> C["Ata integral"]
    B --> D["Documentos e trechos com metadados"]
    C --> E["Gemini gera o resumo"]
    D --> F["Embeddings multilingual-e5-small"]
    F --> G["Índice FAISS"]
    G --> H["Recuperação dos trechos relevantes"]
    H --> I["Gemini responde com citações"]
```

- **Sumarização.** O Gemini recebe a ata integral e organiza o resumo por decisão sobre a Selic, justificativas, inflação, atividade econômica, riscos e próximos passos. A saída inclui o link da ata.
- **Perguntas e respostas com RAG.** O FAISS recupera trechos com base na pergunta. O filtro reconhece o número da reunião, o mês com ano opcional e pedidos pela ata mais recente da base. Em comparações, o sistema reformula a consulta de busca e recupera trechos de cada reunião citada. Para perguntas sobre a Selic com reunião identificada, prioriza o parágrafo que registra a decisão.
- **Agente.** O LangChain usa o Gemini para escolher entre `consultar_documentos` e `resumir_ata` de acordo com o pedido.

O projeto usa Python e Google Colab, LangChain com Gemini 3.5 Flash-Lite, Sentence Transformers com `intfloat/multilingual-e5-small` e FAISS. [Integração Gemini no LangChain](https://docs.langchain.com/oss/python/integrations/chat/google_generative_ai) · [Modelo de embeddings](https://huggingface.co/intfloat/multilingual-e5-small)

## Como executar no Google Colab

1. Abra o notebook [PLN_AGENTE_ATAS_COPOM.ipynb](PLN_AGENTE_ATAS_COPOM.ipynb) no Google Colab.
2. Crie uma chave da API Gemini no Google AI Studio. Na aba **Segredos** do Colab, salve a chave com o nome `GOOGLE_API_KEY` e habilite o acesso para o notebook. [Chaves da API Gemini](https://aistudio.google.com/app/apikey)
3. Execute as células em ordem, começando pela instalação das dependências. O notebook consulta a API do Banco Central, carrega o modelo de embeddings e prepara o índice FAISS.
4. Na célula que começa com `from langchain.agents import create_agent`, edite a lista `pedidos` e execute a célula para ver a resposta e a ferramenta escolhida.

A seção **Versões do ambiente**, no fim do notebook, registra as versões instaladas dos principais pacotes.

## Exemplos de uso

| Pedido | Resultado esperado |
| --- | --- |
| Qual foi a decisão sobre a Selic na reunião 281? | Redução para 13,75% a.a., com referência ao § 18. |
| Como mudou a decisão sobre a Selic entre as reuniões 280 e 281? | Comparação entre 14,00% a.a. e 13,75% a.a., com evidências das duas atas. |
| Resuma a ata de novembro de 2026. | Resumo da reunião 282, que manteve a Selic em 13,75% a.a. |
| Qual foi a decisão sobre a Selic na reunião 300? | Aviso de que a reunião está fora da base. |

## Validação e escopo

A rodada de avaliação registrada no notebook teve **seis de seis casos corretos** na revisão manual: dois factuais, dois comparativos e duas abstenções esperadas. Também foram executados os resumos das três atas e os dois testes de escolha da ferramenta pelo agente.

A avaliação cobre as três reuniões do projeto. Os resumos usam o texto completo das atas, que ficaram abaixo do limite operacional de 50 mil caracteres definido no notebook.

## Equipe

- Guilherme Prata Peres
- Leticia dos Santos Melo
- Luca Lourenço Contini
- Vitor Takeshi Saito Alves
