# O Artigo
Em ambientes que necessitam continuamente efetuar transferências de grandes volumes de dados em altas taxas de transferência, como ocorre em data centers, é fundamental o uso de redes de alta capacidade que suportem a carga de trabalho exigida.  

Publicado no USENIX NSDI'12, o artigo intitulado "Jellyfish: Networking Data Centers Randomly"[1] trata a respeito de um problema crucial em projetos de data centers, a expanssão incremental da rede. Em redes que permitem esse tipo de expanssão é possível adicionar servidores e capacidade de rede (novas midleboxes, links, etc.) de forma incremental a medida que novas demandas surgem, por exemplo, novos usuários ou novas aplicações.

No momento da publicação desse artigo (em 2012), já haviam diversas pesquisas que exploravam estruturas especiais para topologias e roteamento de redes de data centers, porém nenhuma abordava o problema de expanssão incremental. Uma das abordagens é a Fat-Tree, que ..., mas para adicionar servidores é preciso substituir um grande número de elementos da rede e uma extensiva configuração.

A solução proposta pelos autores, denominada Jellyfish, é um novo método de interconexão de rede que adota uma topologia de grafo aleatório e possibilita naturalmente a expanssão incremental. 

Ok (tentar melhorar) - Que problema a Jellyfish estava tentando resolver?
Ok (tentar melhorar) - Qual era o estado da arte no momento em que o artigo foi publicado?

## Experimentos do artigo

- Um breve resumo dos métodos e resultados do artigo original (com foco especial na Figura 9 e na Tabela 1)

# Reproduzindo experimentos
## Figura 9
- Detalhe sobre sua abordagem para reproduzir a figura.
- Destaque as vantagens da sua abordagem
- Qual o resultado que você conseguiu? Correspondeu ao papel original?
- Você estendeu o experimento de alguma forma?

## Tabela 1

## Desafios encontrados

# Referências
[1] Ankit Singla, Chi-Yao Hong, Lucian Popa, and P. Brighten Godfrey. 2011. Jellyfish: networking data centers, randomly. In Proceedings of the 3rd USENIX conference on Hot topics in cloud computing (HotCloud'11). USENIX Association, Berkeley, CA, USA, 12-12.