# Camada de domínio
Contém toda a lógica da aplicação e as regras de negócio.
É dividida em pacotes que representam os objetos de domínio.

Dentro de cada pacote deve se encontrar 3 tipos de classes:
- Classes que representam as entidades do banco, anotadas com @Entity. São classes mapeadas utilizando o JPA de acordo com as especificações do banco de dados.
- Interfaces Repository que realizam as operações do banco e retornam as entidades. Essas interfaces estendem as operações de JpaRepository<> e não possuem implementações na aplicação.
- Classes de serviço que contém a lógica. Essas classes "detêm o conhecimento" da lógica e das regras de negócio da aplicação. São sempre anotadas com @Service, de acordo com a especificação do Spring Boot.