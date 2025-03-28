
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