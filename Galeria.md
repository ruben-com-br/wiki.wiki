
Repository SelectOption
```java
    private static final String ATIVO = Setor.Fields.ativo;
    private static final String COD_SETOR = Setor.Fields.codSetor;
    private static final String NOME_SETOR = Setor.Fields.nomeSetor;

    // Setor -> SelectOptionResponseDTO, ordenado por nome
        public List<SelectOptionResponseDTO> listar() {
        CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();
        CriteriaQuery<SelectOptionResponseDTO> criteriaQuery = criteriaBuilder.createQuery(SelectOptionResponseDTO.class);
        Root<Setor> setorRoot = criteriaQuery.from(Setor.class);

        var select = criteriaBuilder.construct(
                SelectOptionResponseDTO.class,
                setorRoot.get(ID),
                setorRoot.get(NOME)
        );

        var where = criteriaBuilder.equal(
                setorRoot.get(UNIDADE)
                         .get(COD_UNIDADE), COD_UNIDADE_CENTRAL
        );

        var orderBy = criteriaBuilder.asc(setorRoot.get(NOME));

        criteriaQuery.select(select)
                     .where(where)
                     .orderBy(orderBy);

        return entityManager.createQuery(criteriaQuery).getResultList();
    }
```

Repository to diagram -> https://editor.plantuml.com/
```md
@startuml

left to right direction
skinparam linetype ortho
skinparam nodesep 20
skinparam ranksep 30
hide circle

' Entidades organizadas em árvore
entity Servidor {
  + codServidor [PK]
  --
  nome: varchar(100)
}

entity Setor {
  + codSetor [PK]
  --
  nomeSetor: varchar(100)
}

entity SetorServidor {
  + codSetorServidor [PK]
  --
  + codServidor [FK]
  + codSetor [FK]
}

entity RegrasMotivoJustificativa {
  + codMotivoJustificativa [PK]
  --
  descricaoMotivo: varchar(100)
}

entity JustificativaServidor {
  + codJustificativaServidor [PK]
  --
  descricaoJustificativa: text
  arquivo: varchar(255)
  horaInicio: time
  horaFim: time
}

entity DataJustificativa {
  + idDataJustificativa [PK]
  --
  + codJustificativaServidor [FK]
  dataJustificada: date
}

entity Situacao {
  + codSituacao [PK]
  --
  descricaoSituacao: varchar(50)
}

entity SituacaoDataJustificativa {
  + idSituacaoDataJustificativa [PK]
  --
  + idDataJustificativa [FK]
  + codSituacao [FK]
}

' Relacionamentos em árvore
Servidor --> SetorServidor
Setor --> SetorServidor
SetorServidor --> JustificativaServidor
RegrasMotivoJustificativa --> JustificativaServidor
JustificativaServidor --> DataJustificativa
DataJustificativa --> SituacaoDataJustificativa
Situacao --> SituacaoDataJustificativa

' Layout improvements
Servidor -[hidden]-> Setor
RegrasMotivoJustificativa -[hidden]-> JustificativaServidor

@enduml
```


```md
`markdown
text
**COMANDO PADRONIZADO PARA DIAGRAMAS JPA**

Analise qualquer método JPA e gere um diagrama PlantUML com estas especificações:

plantuml
@startuml
right to left direction
skinparam linetype ortho
skinparam nodesep 20
skinparam ranksep 30
hide circle

' Padrão de entidade:
entity NomeEntidade {
  + id_entidade [PK]
  --
  campo_relevante1: tipo
  campo_relevante2: tipo
}

' Padrão de relacionamento:
EntidadeOrigem <-- EntidadeDestino
@enduml
```