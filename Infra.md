# Camada de Infraestrutura

Contém as especificações e configurações de como o sistema deve funcionar.

## Classes de Configuração
Sempre anotadas com @Configuration. São classes que definem as Beans e suas configurações e criam objetos específicos que constroem o alicerce do sistema. 

Exemplos: 
- `JpaConfig` define as configurações de conexão e de mapeamento das entidades do banco utilizando o JPA.
- `SwaggerConfig` define as configurações para que o Swagger rode na aplicação.
- `CorsConfig` define as regras de CORS.

## Exceções personalizadas
Exceções que representam erros específicos do sistema e que precisam de sua própria assinatura e especificação.

## Processador de comandos GIT
Definido em `gitexecutor`, contém as classes que realizam as operações com Git:
- `GitExecutor` -> componente que abstrai as operações;
- `Git` -> interface que carrega os possíveis comandos a serem executados;
- `GitHrandler` -> classe que gerencia a execução e o retorno do comando;
- `commands`-> pacote que contém o adaptador de comandos e os possíveis comandos em si, bem como o `GitCommanResult` que armazena o resultado de cada comando.

Cada documento possui seu repositório específico, os comandos são executados dentro deles.

## Gerenciados de processos
Para as operações com Git, o sistema utiliza um gerenciador de processos onde é possível rodar comandos git através de processos do sistema.
A classe `ProccessManager` roda o processo de acordo com os comandos passados.

## Leitor de Excel
Definido em `codelist.reader`, contém a engine que realiza a leitura dos dados dos arquivos .xls enviados pelo usuário.

A classe principal é `DefaultCodelistReader` que implementa a interface `CodelistReader`. Esta é a responsável por iniciar o processo de leitura que é feito da seguinte forma:
1. O sistema identifica quantas abas o arquivos possui;
2. Para cada aba, o sistema primeiro extrai alguns metadados importantes (como o nome do documento e o part number), em seguida lê a planilha e armazena os dados obtidos na classe `SheetContentsHolder`;
3. Utiliza a classes `CodlistBuilderInvoker` para transformar os valores obtidos da planilha em entidades de domínio da aplicação.
4. Retorna uma lista com cada documento obtido na leitura, lembrando que cada Aba corresponde a um documento específico.

## Gerador de PDF **Em implementação**
Contém as classes que geram os documentos FULL, DELTA e a List of Effective Pages (LEP) para cada revisão.
O sistema lida com comandos Git pois os arquivos específicos para cada revisão são obtidos através da manipulação de branchs dentro dos repositórios.

## Extrator de dados de PDF
Definido em `file.extractor`, contém as classes que realizam a leitura e extração de dados do rodapé dos pdfs enviados para o sistema.

Utiliza a mesma arquitetura do leitor de Excel:
1. `FileExtractor` -> componente principal. Lê os dados do arquivo e armazena em `PageContentsHolder`.
> - `PageReader` -> componente responsável por ler o documento;
> - `retrievers` -> contém as classes responsáveis por extrair dados específicos do rodapé. Todas implementações de `DataRetriever`;
> - `MultiplePagesContentRetriever` -> obtém o conteúdo de todas as páginas
> - `SinglePageReader`-> contém todos os retrievers de dados especificados em `config.RetrieversConfig`. É responsável por obter todas as informações de uma página específica.

2. Em seguida, utiliza a classe `PageBuilderInvoker` para invocar o `PageBuilder` que é responsável por transformar os dados de cada uma das páginas em objetos de domínio do sistema.