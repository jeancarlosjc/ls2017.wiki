* Quantas linhas de código possui o projeto?<P>
65 651 linhas no código
* Quantos “bugs” conhecidos? <p>
0
* Há “code smells”? <p>
sim, 184 "code smells"
* Quantos testes fazem parte do projeto?<p>
2322 (unitários)
* Há muito código duplicado? <p>
61 blocos
45 arquivos
1433 linhas
* Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade.
```
public enum ObjectConstraint implements Constraint {
       NULL,
       NOT_NULL;
public boolean isNull() {
       return this == NULL;
   }
   @Override
public boolean hasPreciseValue() {
       return this == NULL;
  } this == NULL;
}
```
Poderia ser utilizada o método criado, retornando NULL para todos os outros métodos que possui esse tipo de retorno.

* Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?

src/main/java/org/sonar/plugins/java/api/tree/BaseTreeVisitor.java 99.5%