# 🏆 Oscar — Exercícios Práticos em MongoDB

Bem-vindo ao repositório de resoluções do banco de dados do Oscar! Este projeto contém uma análise histórica completa de quase 100 anos de história do cinema (desde 1929), explorando dados de indicados e vencedores da maior premiação da Academia através do **MongoDB Aggregation Framework**.

---

## 🚀 Objetivo do Aprendizado

O objetivo desta atividade é dominar consultas complexas, manipulação de strings/valores, pipelines de agregação avançados (`$facet`, `$group`, `$project`, `$unwind`) e reestruturação de dados no ecossistema NoSQL.

---

## 🛠️ Como Executar as Queries

1. Certifique-se de ter o banco de dados carregado na sua instância do MongoDB.
2. Certifique-se de que a sua coleção se chama `oscar_indicados`.
3. Abra o **MongoDB Compass** (no terminal do Git Bash ou mongosh) ou utilize a aba de queries do **VS Code**.
4. Copie os códigos encontrados no arquivo [Exercicios_Resolvidos.md](./Exercicios_Resolvidos.md) e execute-os no console.

---

## 📊 Dashboard Executivo Final (Nível 14)

Para extrair um overview estatístico completo do banco de dados em **uma única requisição**, execute a agregação abaixo:

```javascript
db.oscar_indicados.aggregate([
  {
    $facet: {
      "Métricas Gerais": [
        {
          $group: {
            _id: null,
            totalIndicacoes: { $sum: 1 },
            totalVencedores: { $sum: { $cond: [ "$vencedor", 1, 0 ] } },
            cerimonias: { $addToSet: "$ano_cerimonia" },
            categoriasUnicas: { $addToSet: "$categoria" }
          }
        },
        {
          $project: {
            total_indicaçoes: "$totalIndicacoes",
            total_vencedores: "$totalVencedores",
            total_cerimonias: { $size: "$cerimonias" },
            total_categorias_unicas: { $size: "$categoriasUnicas" },
            _id: 0
          }
        }
      ],
      "Categoria com mais Indicações": [
        { $group: { _id: "$categoria", total: { $sum: 1 } } },
        { $sort: { total: -1 } },
        { $limit: 1 },
        { $project: { categoria: "$_id", total_indicacoes: "$total", _id: 0 } }
      ],
      "Filme mais Premiado": [
        { $match: { vencedor: true } },
        { $group: { _id: "$filme", total: { $sum: 1 } } },
        { $sort: { total: -1 } },
        { $limit: 1 },
        { $project: { filme: "$_id", total_oscars: "$total", _id: 0 } }
      ],
      "Ator/Atriz mais Indicado(a)": [
        { $group: { _id: "$nome", total: { $sum: 1 } } },
        { $sort: { total: -1 } },
        { $limit: 1 },
        { $project: { nome: "$_id", total_indicacoes: "$total", _id: 0 } }
      ],
      "Década com mais Premiações": [
        { $match: { vencedor: true } },
        { $project: { decada: { $concat: [ { $toString: { $subtract: [ "$ano_cerimonia", { $mod: [ "$ano_cerimonia", 10 ] } ] } }, "s" ] } } },
        { $group: { _id: "$decada", total: { $sum: 1 } } },
        { $sort: { total: -1 } },
        { $limit: 1 },
        { $project: { decada: "$_id", total_premios: "$total", _id: 0 } }
      ]
    }
  }
]);
