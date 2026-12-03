
# Sistema de Recomendação de Músicas com Grafos (Neo4j + Cypher)

Projeto do desafio: modelar usuários, músicas, artistas e gêneros como nós de um grafo, representar interações como relações com propriedades e usar consultas Cypher para gerar recomendações personalizadas.

## Modelo do grafo

**Nós**

| Label | Propriedades |
|---|---|
| `Usuario` | `id`, `nome` |
| `Musica` | `id`, `titulo` |
| `Artista` | `id`, `nome` |
| `Genero` | `nome` |

**Relações**

| Relação | Origem → Destino | Propriedades |
|---|---|---|
| `ESCUTOU` | Usuario → Musica | `vezes` |
| `SEGUE` | Usuario → Artista | `desde` |
| `LANCOU` | Artista → Musica | |
| `PERTENCE_A` | Musica → Genero | |

> O desenho do modelo foi feito no [Arrows](https://arrows.app).

<img width="2718" height="1940" alt="Modelo do grafo" src="https://github.com/user-attachments/assets/a7b6e97e-a0b8-4fcd-aea9-66cb8d40db28" />


## Criação dos dados

```cypher
MATCH (n) DETACH DELETE n;
```

```cypher
CREATE (ana:Usuario {nome:"Ana", id:1}),
       (bruno:Usuario {nome:"Bruno", id:2}),
       (marcelo:Usuario {nome:"Marcelo", id:3}),

       (mj:Artista {nome:"Michael Jackson", id:1}),
       (bee:Artista {nome:"Ludwig van Beethoven", id:2}),

       (bj:Musica {titulo:"Billie Jean", id:1}),
       (th:Musica {titulo:"Thriller", id:2}),
       (fe:Musica {titulo:"Für Elise", id:3}),

       (pop:Genero {nome:"Pop"}),
       (cla:Genero {nome:"Clássico"}),

       (mj)-[:LANCOU]->(bj),
       (mj)-[:LANCOU]->(th),
       (bee)-[:LANCOU]->(fe),

       (bj)-[:PERTENCE_A]->(pop),
       (th)-[:PERTENCE_A]->(pop),
       (fe)-[:PERTENCE_A]->(cla),

       (ana)-[:ESCUTOU {vezes:10}]->(bj),
       (bruno)-[:ESCUTOU {vezes:14}]->(bj),
       (bruno)-[:ESCUTOU {vezes:8}]->(th),
       (marcelo)-[:ESCUTOU {vezes:19}]->(bj),
       (marcelo)-[:ESCUTOU {vezes:12}]->(th),

       (ana)-[:SEGUE {desde:date("2010-10-01")}]->(mj),
       (ana)-[:SEGUE {desde:date("2022-03-15")}]->(bee),
       (bruno)-[:SEGUE {desde:date("2018-10-01")}]->(mj),
       (bruno)-[:SEGUE {desde:date("2026-01-19")}]->(bee),
       (marcelo)-[:SEGUE {desde:date("2020-08-06")}]->(mj);
```

### Conferência

```cypher
MATCH (n) RETURN count(n) AS nos;            // esperado: 10
MATCH ()-[r]->() RETURN count(r) AS relacoes; // esperado: 16
```

## Consultas de recomendação (exemplo: usuária Ana)

### a) Filtragem colaborativa
Músicas que usuários com gostos parecidos escutam e a Ana ainda não.

```cypher
MATCH (u:Usuario {nome:'Ana'})-[:ESCUTOU]->(m:Musica)<-[:ESCUTOU]-(outro:Usuario)
WHERE outro <> u
MATCH (outro)-[e:ESCUTOU]->(rec:Musica)
WHERE NOT (u)-[:ESCUTOU]->(rec)
RETURN rec.titulo AS recomendacao,
       count(DISTINCT outro) AS usuarios_similares,
       sum(e.vezes) AS total_escutas
ORDER BY usuarios_similares DESC, total_escutas DESC;
```

**Resultado:** Thriller, 2 usuários similares (Bruno e Marcelo), 20 escutas (8 + 12).

### b) Baseada em artistas seguidos

```cypher
MATCH (u:Usuario {nome:'Ana'})-[:SEGUE]->(a:Artista)-[:LANCOU]->(m:Musica)
WHERE NOT (u)-[:ESCUTOU]->(m)
RETURN m.titulo AS recomendacao, a.nome AS artista;
```

**Resultado:** Thriller (Michael Jackson) e Für Elise (Beethoven).

### c) Baseada no gênero favorito

```cypher
MATCH (u:Usuario {nome:'Ana'})-[e:ESCUTOU]->(:Musica)-[:PERTENCE_A]->(g:Genero)
WITH u, g, sum(e.vezes) AS peso
ORDER BY peso DESC LIMIT 1
MATCH (g)<-[:PERTENCE_A]-(rec:Musica)
WHERE NOT (u)-[:ESCUTOU]->(rec)
RETURN rec.titulo AS recomendacao, g.nome AS genero;
```

**Resultado:** Thriller (gênero favorito da Ana: Pop).

### d) Híbrida (combinação de sinais com pesos)
Peso 2 para cada usuário similar e peso 3 para artista seguido.

```cypher
MATCH (u:Usuario {nome:'Ana'})
MATCH (rec:Musica) WHERE NOT (u)-[:ESCUTOU]->(rec)
OPTIONAL MATCH (u)-[:ESCUTOU]->(:Musica)<-[:ESCUTOU]-(o:Usuario)-[:ESCUTOU]->(rec)
WITH u, rec, count(DISTINCT o) AS colab
OPTIONAL MATCH (u)-[:SEGUE]->(a:Artista)-[:LANCOU]->(rec)
WITH rec, colab, count(DISTINCT a) AS artista_seguido
RETURN rec.titulo AS recomendacao,
       colab * 2 + artista_seguido * 3 AS score
ORDER BY score DESC;
```

**Resultado:** Thriller (2×2 + 1×3 = 7) e Für Elise (0 + 3 = 3).

## Extensão opcional

Para que Für Elise também apareça na filtragem colaborativa, faça alguém escutá-la:

```cypher
MATCH (m:Usuario {nome:'Marcelo'}), (fe:Musica {titulo:'Für Elise'})
CREATE (m)-[:ESCUTOU {vezes:6}]->(fe);
```
## Como executar

1. Abra o Neo4j Browser, Desktop ou Aura.
2. Rode o script de criação dos dados.
3. Rode `MATCH (n) RETURN n` e confira o grafo com o desenho do Arrows.
4. Execute as consultas (a) a (d) e registre os resultados.
