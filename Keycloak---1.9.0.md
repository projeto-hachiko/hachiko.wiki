### Instalação no Wildfly
1º Baixar o arquivo [keycloak-overlay-1.9.0.Final.tar.gz](http://www.redhat.com/j/elqNow/elqRedir.htm?ref=http://downloads.jboss.org/keycloak/1.9.0.Final/keycloak-overlay-1.9.0.Final.tar.gz)

2º Descompactar na raiz de instalação do Wildfy (Atenção: tem que descompactar realmente o conteúdo na raíz).

3º No console, acessar a raíz do wildfly e digitar:
`bin/jboss-cli.sh --file=bin/keycloak-install.cli`

4º Aguardar o resultado de sucesso (vários: "outcome" => "success")

***
