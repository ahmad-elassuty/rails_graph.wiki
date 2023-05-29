## Dependencies of a specific Model

```cypher
MATCH (n:Model { name: 'Project' })-[r]->(m)  RETURN *;
```
![project_associations](https://github.com/ahmad-elassuty/rails_graph/assets/4674035/2a26bde2-211a-4132-826b-0856591981ee)


## Cross Databases Dependencies

```cypher
MATCH 
(n1:Model)-[r1]->(m1:Table)-[:PersistedIn]->(d1:Database),
(n2:Model)-[r2]->(m2:Table)-[:PersistedIn]->(d2:Database),
(n1)-[r]->(n2)
WHERE d1.name <> d2.name
RETURN *;
```
![cross_database](https://github.com/ahmad-elassuty/rails_graph/assets/4674035/4667c973-faf5-46e4-9720-00694e16ea34)

## Get all entities

```cypher
MATCH (n) RETURN n;
```

![all_nodes](https://github.com/ahmad-elassuty/rails_graph/assets/4674035/41761b6e-e51e-4ca5-b985-55658a39c426)
