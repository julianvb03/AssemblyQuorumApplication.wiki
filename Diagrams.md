## Entity Relationship Model

<div align="center">
  <img src="https://github.com/user-attachments/assets/14027642-fed9-47c2-b6b3-c1481e5e8c5c" 
       alt="Class Diagram" 
       width="800"/>
</div>

<details>
<summary> DBML code (dbdiagram.io)</summary>

```dbml
Table Degree {
  id integer [primary key]
  name varchar(250) [not null, unique]
  total_students integer [not null]
}

Table User {
  id integer [primary key]
  username varchar(50) [not null, unique]
  password varchar(50) [not null]
  role varchar [not null, note: 'Primario o Repre']
  assembly_id integer [note: 'NULL para Primarios, NOT NULL para Repres']
}

Table Assembly {
  id integer [primary key]
  degree_id integer [not null]
  current_quorum integer [not null, default: 0]
  min_quorum integer [not null, note: 'Calculado: total_students * 0.05']
  is_valid boolean [not null, default: false, note: 'true cuando alcance current_quorum >= min_quorum, solo se calcula una vez si pasa de true a false, es para saber a simple vista si la asamblea si tuvo el quorum minimo en algun momento']
}

Table InterventionType {
  id integer [primary key]
  name varchar(60) [not null, unique, note: 'Campus e Infraestructura, Pensum y Materias, Profesores']
}

Table Intervention {
  id integer [primary key]
  assembly_id integer [not null]
  intervention_type_id integer [not null]
  description varchar(300) [not null]
  people_agree_quantity integer [not null, default: 0]
  is_valid boolean [not null, note: 'Se considera valida para expresarla en instancias superiores si cumple la regla del quorum en el momento en el que se hablo de ella']
}

// Relaciones
Ref: Assembly.degree_id > Degree.id
Ref: User.assembly_id > Assembly.id
Ref: Intervention.assembly_id > Assembly.id [delete: cascade]
Ref: Intervention.intervention_type_id > InterventionType.id
```

</details>