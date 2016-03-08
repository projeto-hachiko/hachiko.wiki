## Instalação no Wildfly
1º Baixar o arquivo keycloak-overlay-1.9.0.Final.tar.gz: http://www.redhat.com/j/elqNow/elqRedir.htm?ref=http://downloads.jboss.org/keycloak/1.9.0.Final/keycloak-overlay-1.9.0.Final.tar.gz

2º Descompactar na raiz de instalação do Wildfy (Atenção: tem que descompactar realmente o conteúdo na raíz).

3º No console, acessar a raíz do wildfly e digitar:
    bin/jboss-cli.sh --file=bin/keycloak-install.cli

4º Aguardar o resultado de sucesso (vários: "outcome" => "success")

## Configurando o Keycloak para acessar ao PostgreSQL
Por padrão, o Keycloak cria um datasource que acessa uma base de dados H2. Para alterar para o PostgreSQL:

1º Abra o arquivo /wildfly/standalone/configuration/standalone.xml

2º Localize as linhas:

    <datasource jndi-name="java:jboss/datasources/KeycloakDS" pool-name="KeycloakDS" use-java-context="true">
        <connection-url>jdbc:h2:${jboss.server.data.dir}/keycloak;AUTO_SERVER=TRUE</connection-url>
        <driver>h2</driver>
        <security>
            <user-name>sa</user-name>
            <password>sa</password>
        </security>    
    </datasource>    

3º Substitua Por:

    <datasource jndi-name="java:jboss/datasources/KeycloakDS" pool-name="KeycloakDS" enabled="true" use-java-context="true">
        <connection-url>jdbc:postgresql://localhost:5432/keycloak</connection-url>
        <driver-class>org.postgresql.Driver</driver-class>
        <driver>org.postgresql</driver>
        <security>
            <user-name>postgres</user-name>
            <password>postgres</password>
        </security>
        <validation>
            <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.postgres.PostgreSQLValidConnectionChecker"/>
            <background-validation>true</background-validation>
            <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.postgres.PostgreSQLExceptionSorter"/>
        </validation>
    </datasource>  

4º Crie um banco de dados no PostgreSQL chamado *keycloak*

## Criando o primeiro usuário
1º Inicie o Wildfly

2º Acesse [http://localhost:8080/auth/](http://localhost:8080/auth/)

3º Crie o usuário Admin

## Habilitando o adaptador cliente do Wildfly 10 (OpenID)
1º Baixar o adaptador *keycloak-wildfly-adapter-dist-1.9.0.Final.tar.gz* disponível em: http://keycloak.jboss.org/downloads.html?dir=0%3Dadapters/keycloak-oidc%3B

2º Descompactar na raíz do wildfly

3º Iniciar o Wildfly

4º No console, acessar a raíz do wildfly e digitar:

    bin/jboss-cli.sh --file=bin/adapter-install.cli