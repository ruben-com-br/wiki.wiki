[Java source file organization](https://github.com/spring-projects/spring-framework/wiki/Code-Style#java-source-file-organization)
The following governs how the elements of a source file are organized:

static fields
normal fields
constructors
(private) methods called from constructors
static factory methods
JavaBean properties (i.e., getters and setters)
method implementations coming from interfaces
private or protected templates that get called from method implementations coming from interfaces
other methods
equals, hashCode, and toString
Note that private or protected methods called from method implementations should be placed immediately below the methods where they're used. In other words if there 3 interface method implementations with 3 private methods (one used from each), then the order of methods should include 1 interface and 1 private method in sequence, not 3 interface and then 3 private methods at the bottom.

Above all, the organization of the code should feel natural.

***
```java
public class ExemploOrganizacao {

    // Campos estáticos
    private static int campoEstatico;

    // Campos normais
    private int campoNormal;

    // Construtores
    public ExemploOrganizacao(int campoNormal) {
        this.campoNormal = campoNormal;
        metodoPrivadoConstrutor();
    }

    // Métodos (privados) chamados a partir de construtores
    private void metodoPrivadoConstrutor() {
        // Lógica do método
    }

    // Métodos de fábrica estáticos
    public static ExemploOrganizacao criarExemplo(int campoNormal) {
        return new ExemploOrganizacao(campoNormal);
    }

    // Propriedades JavaBean (getters e setters)
    public int getCampoNormal() {
        return campoNormal;
    }

    public void setCampoNormal(int campoNormal) {
        this.campoNormal = campoNormal;
    }

    // Implementações de métodos provenientes de interfaces
    @Override
    public String toString() {
        return "ExemploOrganizacao{" +
                "campoNormal=" + campoNormal +
                '}';
    }

    // Métodos privados ou protegidos que são chamados a partir de implementações de métodos provenientes de interfaces
    private void metodoPrivadoInterface() {
        // Lógica do método
    }

    // Outros métodos
    public void outroMetodo() {
        // Lógica do método
    }

    // equals e hashCode
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        ExemploOrganizacao that = (ExemploOrganizacao) o;
        return campoNormal == that.campoNormal;
    }

    @Override
    public int hashCode() {
        return Objects.hash(campoNormal);
    }
}

```
***
Link https://github.com/spring-projects/spring-framework/wiki/Code-Style

***

