# Configurando um banco de dados diferente

Por padrão, o projeto está configurado para utilizar o banco de dados PostgreSQL, porém é possível executá-lo utilizando qualquer outro banco relacional.

Para isso é necessário realizar as seguintes configurações no sistema.

## Exemplo migrando para o banco de dados Oracle


# Alterando o application.properties

Localizar o arquivo `src/main/resources/application.properties` e modificar os seguintes atributos:
```
spring.datasource.url=jdbc:oracle:thin:@//localhost:1521/xe
spring.datasource.username=mom
spring.datasource.password=mom
spring.datasource.driver-class-name=oracle.jdbc.OracleDriver

spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.Oracle10gDialect
```
***

# Alterando o pom.xml
Em seguida, localizar o arquivo `pom.xml` que encontra-se na raíz do projeto, e realizar as seguintes modificações:
1. Na linha 158, alterar o driver do Postgres para o driver desejado.

Antes:

```
        <!-- Database -->
        <!-- Postres Driver -->
	<dependency>
		<groupId>org.postgresql</groupId>
		<artifactId>postgresql</artifactId>
	</dependency>
```

Depois:

```
	<!-- Database -->
	<!-- Oracle Driver -->
	<dependency>
		<groupId>com.oracle.jdbc</groupId>
		<artifactId>ojdbc8</artifactId>
	</dependency>
```

2. Na linha 223, alterar os dados de conexão com o plugin do liquibase

Antes:

```
<plugin>
	<groupId>org.liquibase</groupId>
	<artifactId>liquibase-maven-plugin</artifactId>
	<version>3.5.3</version>
	<configuration>
		<skip>false</skip>
		<changeLogFile>${resources.folder}/${liquibase.scripts.folder}/${liquibase.changelog.file}</changeLogFile>
		<verbose>true</verbose>
		<promptOnNonLocalDatabase>true</promptOnNonLocalDatabase>
		<driver>org.postgresql.Driver</driver>
		<url>jdbc:postgresql://localhost:5432/mom</url>
		<username>mom</username>
		<password>mom</password>
	</configuration>
	<dependencies>
		<dependency>
			<groupId>org.liquibase</groupId>
			<artifactId>liquibase-core</artifactId>
			<version>3.5.3</version>
		</dependency>
	</dependencies>
</plugin>
```

Depois:

```
<plugin>
	<groupId>org.liquibase</groupId>
	<artifactId>liquibase-maven-plugin</artifactId>
	<version>3.5.3</version>
	<configuration>
		<skip>false</skip>
		<changeLogFile>${resources.folder}/${liquibase.scripts.folder}/${liquibase.changelog.file}</changeLogFile>
		<verbose>true</verbose>
		<promptOnNonLocalDatabase>true</promptOnNonLocalDatabase>
		<driver>oracle.jdbc.OracleDriver</driver>
		<url>jdbc:oracle:thin@//localhost:1521/mom</url>
		<username>mom</username>
		<password>mom</password>
	</configuration>
	<dependencies>
		<dependency>
			<groupId>org.liquibase</groupId>
			<artifactId>liquibase-core</artifactId>
			<version>3.5.3</version>
		</dependency>
	</dependencies>
</plugin>
```


# Alterando a configuração do Jpa

Localize o arquivo `src/main/java/com/fatec/mom/infra/config/DefaultJpaConfig` e altere os seguintes campos do método `jpaVendorAdapter`:

* adapter.setDatabase(Database.< banco escolhido >);
* adapter.setDatabasePlatform("< dialect escolhido >");

```
    @Bean
    public JpaVendorAdapter jpaVendorAdapter() {
        HibernateJpaVendorAdapter adapter = new HibernateJpaVendorAdapter();
        adapter.setDatabase(Database.ORACLE);  // Modifique o Database
        adapter.setShowSql(false);
        adapter.setDatabasePlatform("org.hibernate.dialect.Oracle10gDialect");  // Modifique o dialect
        return adapter;
    }
```

# Conclusão
Basta executar a aplicação e fazer um clean nas classes com o comando `mvn clean spring-boot:run -DskipTests`.

