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
    public List<SelectOptionResponseDTO> listarSetoresComoSelectOptions() {
        CriteriaBuilder criteriaBuilder = entityManager.getCriteriaBuilder();
        CriteriaQuery<SelectOptionResponseDTO> criteriaQuery = criteriaBuilder.createQuery(SelectOptionResponseDTO.class);
        Root<Setor> setorRoot = criteriaQuery.from(Setor.class);

        criteriaQuery.select(criteriaBuilder.construct(
                SelectOptionResponseDTO.class,
                setorRoot.get("codSetor"),
                setorRoot.get("nomeSetor")
        ));
        criteriaQuery.orderBy(criteriaBuilder.asc(setorRoot.get("nomeSetor")));

        return entityManager.createQuery(criteriaQuery).getResultList();
    }
```