# NLP em avaliações: ler 30% dos comentários e achar 94% dos clientes insatisfeitos

Analisei cerca de 38 mil comentários reais, em português, de clientes de um marketplace brasileiro. O modelo põe na frente da fila quem precisa de resposta, e o agrupamento mostra de que área é o problema: **36% das reclamações são de entrega**.

![Resultado](images/hero.png)

## Problema
Ninguém consegue ler milhares de comentários por dia. **Dá para achar quem precisa de resposta agora e saber de que área é o problema?**

## Dados
- **Fonte:** [olist/work-at-olist-data](https://github.com/olist/work-at-olist-data), publicada pela própria empresa. **Dados reais**, anonimizados, de 2016 a 2018.
- 99.224 avaliações, 40.977 com comentário. Usei **38.180**: tirei textos de uma palavra só e repetidos.

| Coluna | Significado |
|---|---|
| review_score | Nota de 1 a 5 |
| review_comment_message | Texto do cliente |
| review_creation_date | Data da avaliação |
| order_delivered / estimated | Entrega real e prometida, da tabela de pedidos |

**Termos:** *TF-IDF* transforma texto em número dando mais peso à palavra que diferencia um comentário dos outros. *NMF* agrupa palavras que costumam aparecer juntas, sem resposta pronta.

## Abordagem
1. **Limpeza:** minúsculas, sem acento e sem pontuação. O "não" ficou, porque muda tudo.
2. **Classificação:** insatisfeito (nota 1 e 2) contra satisfeito (4 e 5), com TF-IDF e regressão logística. Treino nos 80% mais antigos, teste nos 20% mais recentes.
3. **Comparação** com uma lista de palavras negativas, a solução que qualquer equipe faria no Excel.
4. **Agrupamento** das reclamações com NMF. Eu dei nome aos grupos lendo os comentários.
5. **Conferência** com a tabela de pedidos: quem reclama de entrega teve mesmo atraso?

## Resultados
| | Insatisfeitos achados | Acerto do alerta |
|---|---|---|
| Lista de palavras negativas | 72% | 72% |
| Naive Bayes | 93% | 81% |
| **Regressão logística** | **94%** | **82%** |

| Reclamação | % | Atrasou ou não consta entregue |
|---|---|---|
| Entrega | 36% | 63% |
| Pós-venda e dinheiro de volta | 27% | 43% |
| Veio faltando ou diferente | 14% | 16% |
| Defeito ou produto errado | 13% | 24% |
| Qualidade | 10% | 15% |

- **A nota engana:** 74 clientes do teste deram nota 4 ou 5 e escreveram coisas como "Não recebi".
- Entre os satisfeitos, só 4% dos pedidos atrasaram.

## Conclusão
O comentário diz o que a nota esconde. Com uma fila ordenada, a mesma equipe responde primeiro quem está com problema, e entrega, qualidade e pós-venda recebem cada uma a sua parte.

## Limitações
- O modelo não entende ironia nem contexto: aprende palavras e pares de palavras.
- Os nomes dos grupos são interpretação minha, e o de pós-venda é o mais misturado.
- Os dados vão até 2018. Antes de usar hoje, eu treinaria de novo com textos recentes.

## Próximos passos
- Comparar com um modelo de linguagem já treinado em português
- Medir o tempo de resposta antes e depois da fila ordenada

## Tecnologias
Python (pandas, scikit-learn, matplotlib) · NLP (TF-IDF, NMF) · IA

## Como rodar
Abra `reviews_nlp.ipynb` no Google Colab e clique em "Executar tudo". Os dados são baixados na primeira execução.

---
*Construído com apoio de IA; a pergunta de negócio, as decisões e as conclusões são minhas.*
