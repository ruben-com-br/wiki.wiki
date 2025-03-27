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
    // Setor -> SelectOptionResponseDTO, ordenado por nomeSetor
        public List<SelectOptionResponseDTO> buscarNucleosRegionais() {
        CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();
        CriteriaQuery<SelectOptionResponseDTO> criteriaQuery = criteriaBuilder.createQuery(SelectOptionResponseDTO.class);
        Root<Setor> setorRoot = criteriaQuery.from(Setor.class);

        var select = criteriaBuilder.construct(
                SelectOptionResponseDTO.class,
                setorRoot.get(COD_SETOR),
                setorRoot.get(NOME_SETOR)
        );

        var where = criteriaBuilder.equal(
                setorRoot.get(ORGAO_UNIDADE)
                         .get(COD_ORGAO_UNIDADE), COD_ORGAO_UNIDADE_NUCLEO_REGIONAL
        );

        var orderBy = criteriaBuilder.asc(setorRoot.get(NOME_SETOR));

        criteriaQuery.select(select)
                     .where(where)
                     .orderBy(orderBy);

        return entityManager.createQuery(criteriaQuery).getResultList();
    }
    }
```