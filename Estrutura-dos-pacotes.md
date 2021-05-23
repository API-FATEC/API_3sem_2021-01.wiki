# Composição dos pacotes da aplicação
A arquitetura da aplicação segue o modelo Domain Driven Design (DDD), que separa a aplicação em camadas e concentrando a lógica do negócio na camada DOMAIN.

## Pacote [Application](https://github.com/API-FATEC/API_3sem_2021-01/wiki/Application)
Camada de aplicação, onde o usuário pode interagir com o sistema. Contém apenas os controladores REST, com seus devidos endpoints (documentado no Swagger).

## Pacote [Domain](https://github.com/API-FATEC/API_3sem_2021-01/wiki/Domain)
Camada de lógica e onde estão concentradas todas as regras de negócio. 
Aqui estão:
- Classes que representam as entidades do banco, bem como os enums que representam os valores constantes;
- Interfaces Repository que realizam as operações do banco e retornam os objetos de domínio (JPA);
- Classes Service que realizam todas as operações lógicas do sistema.

## Pacote [Infra](https://github.com/API-FATEC/API_3sem_2021-01/wiki/Infra)
Camada de infraestrutura que controla como o sistema funciona.
Aqui estão:
- Classes de configuração (qualquer classe marcada com @Configuration) que especificam como o sistema deve funcionar;
- Exceções personalizadas do sistema; 
- Processador de comandos git (commit, init, add, checkout,etc.) e o gerenciador de processos de comandos;
- Leitor de arquivos EXCEL;
- Gerador de arquivos PDF;
- Extrator de dados de arquivos PDF.