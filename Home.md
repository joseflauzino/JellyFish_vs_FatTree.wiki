# O Artigo
Em ambientes que necessitam continuamente efetuar transferências de grandes volumes de dados em altas taxas de transferência, como ocorre em data centers, é fundamental o uso de redes de alta capacidade que suportem a carga de trabalho exigida. Ao projetar redes desse tipo, diversos desafios são enfrentados. O artigo intitulado "Jellyfish: Networking Data Centers Randomly"[1], publicado no USENIX NSDI'12, trata a respeito de um problema crucial, a expanssão incremental da rede. Em redes que possuem essa característica é possível adicionar servidores e capacidade de rede (novas midleboxes, links, etc.) de forma incremental a medida que as demandas surgem, por exemplo, novos usuários ou aplicações.

No momento da publicação desse artigo (em 2012), já haviam diversas pesquisas que exploravam estruturas especiais para topologias e roteamento em redes de data centers como, por exemplo, a Fat-Tree. No entanto, nenhuma das soluções abordavam o problema de expanssão incremental. 

Embora a topologia Fat-Tree permita um certo nível de expanssão, para adicionar servidores é preciso substituir um grande número de elementos da rede e uma realizar extensiva configuração, o que pode tornar seu uso inviável ou pelo menos muito custoso (tanto em termos financeiros quanto operacional) em determinados casos.

A solução proposta pelos autores, denominada Jellyfish, é um novo método de interconexão de rede que adota uma topologia de grafo aleatório e possibilita naturalmente a expanssão incremental. No caso mais básico apresentado no trabalho, a rede possui switches com a mesma quantidade de portas e servidores, se tornando assim um grafo regular aleatório.

Todavia, ao empregar uma nova topologia, novos desafios podem surgir e um deles está relacionado ao roteamento. Isso porque, parte da proposta é que a topologia ofereça uma grande diversidade de caminhos para os nós se conectarem. Essa característica torna a Jellyfish uma rede de alta capacidade, pois o objetivo é que os dados fluam por diferentes caminhos de forma simultânea, utilizando assim a capacidade total da rede (evitando o desperdício de recurso). Sendo assim, é preciso que o protocolo de roteamento seja capaz de identificar a maior quantidade possível de caminhos (usando o maior número de links) para encaminhar o tráfego através desses caminhos. 

Ok (tentar melhorar) - Que problema a Jellyfish estava tentando resolver?
Ok (tentar melhorar) - Qual era o estado da arte no momento em que o artigo foi publicado?

## Experimentos do artigo
No intuito de apresentar algumas propriedades da Jellyfish, bem como comprovar alguns avanços providos pela mesma, são realizados diversos experimentos, muitos deles comparando a Jellyfish com a topologia Fat-Tree.

(falar mais sobre os experimentos)

Dois experimentos foram reproduzidos neste repositório, sendo eles a Figura 9 e a Tabela 1. Ambos estão relacionados à capacidade da topologia.
A Figura 9  apresenta o comportamento de alguns protocolos rodando em uma topologia Jellyfish. Os protocolos utilizados são o k-shortest-path com k=8 e o ECMP de 8 vias e até mesmo de 64.
Com os resultados apresentados por essaz figura é possível observar que o ECMP (com 8 ou 64 vias) não fornece uma quantidade interessante de caminhos em uma Jellyfish para que a maior capacidade possível da rede seja utilizada. Isso porque 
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