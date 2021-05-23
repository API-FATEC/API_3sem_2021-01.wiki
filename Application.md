# Camada de aplicação
Aqui estão todos os controladores REST especificados no Spring Boot, bem como a definição de seus endpoints.

Cada controlador tem pelo menos uma dependência, que deve representar a camada de serviço para determinada operação (@Service), estas dependências deverão ser inseridas via método construtor ou anotadas com @Autowired de acordo com a especificação do Spring Boot.

O tipo de retorno padrão é ResponseEntity<> que representa um retorno do sistema e deve conter o tipo de retorno de acordo com a operação.