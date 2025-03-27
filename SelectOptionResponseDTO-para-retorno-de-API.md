### SelectOptionResponseDTO
```java
public record SelectOptionResponseDTO(Long value, String text) {
}
```

### Mapper
```java
    @Mapping(source = "codSetor", target = "value")
    @Mapping(source = "nomeSetor", target = "text")
    SelectOptionResponseDTO toDTO(Setor setor);

    List<SelectOptionResponseDTO> toDTOList(List<Setor> setores);
```

### Repository
```java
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
    }
```