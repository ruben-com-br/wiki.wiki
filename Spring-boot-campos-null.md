Esconder ou mostrar campos em null

Esconder
@JsonInclude(JsonInclude.Include.NON_NULL)

spring:
  jackson:
    default-property-inclusion: NON_NULL


Mostrar
@JsonInclude(JsonInclude.Include.ALWAYS)

