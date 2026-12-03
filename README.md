# Demo DAO JDBC — Persistência de dados com Java e MySQL

![Java 23](https://img.shields.io/badge/Java-23-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JDBC](https://img.shields.io/badge/Persist%C3%AAncia-JDBC-136CA6?style=flat-square)

Projeto de estudos do curso **Java Completo: Programação Orientada a Objetos + Projetos**, ministrado por **Nélio Alves**, voltado ao acesso a bancos de dados relacionais utilizando JDBC e o padrão DAO (Data Access Object).

A aplicação demonstra a persistência de vendedores e departamentos no MySQL, separando o modelo de domínio da implementação de acesso aos dados, sem utilizar um ORM.

## Funcionalidades

- Inserção, consulta, atualização e exclusão de vendedores e departamentos.
- Consulta de vendedores por departamento e recuperação dos dados relacionados por meio de JOINs.
- Uso de `PreparedStatement` para parametrizar comandos SQL.
- Mapeamento de `ResultSet` para objetos Java e recuperação de identificadores gerados pelo banco.
- Gerenciamento de conexão, fechamento de recursos JDBC e tratamento de exceções de banco de dados.

## Organização do código

| Pacote | Responsabilidade |
| --- | --- |
| `application` | Programas de demonstração das operações de vendedores e departamentos. |
| `model.entities` | Entidades `Seller` e `Department`. |
| `model.dao` | Interfaces DAO e fábrica de implementações. |
| `model.dao.impl` | Implementações de persistência com JDBC e SQL. |
| `db` | Configuração da conexão, recursos JDBC e exceções. |

As interfaces `SellerDao` e `DepartmentDao` definem as operações de persistência. A classe `DaoFactory` disponibiliza suas implementações JDBC.

## Tecnologias

`Java 23` · `JDBC` · `MySQL` · `SQL` · `Maven` · `Padrão DAO`

## Como executar

1. Clone o repositório, configure um JDK 23 e importe o projeto Maven na IDE.
2. Prepare um banco MySQL local de estudos com as tabelas `department` e `seller` e registros de exemplo, de acordo com as consultas presentes nas implementações DAO. O repositório não inclui atualmente o script de criação e carga desse banco.
3. Configure localmente o arquivo `src/main/resources/db.properties` com os parâmetros `dburl`, `user` e `password`, usando credenciais exclusivas do ambiente de teste.
4. Execute `application.Program` para demonstrar as operações de vendedores ou `application.Program2` para departamentos.

Os programas de demonstração inserem, alteram e excluem registros. Utilize somente um banco descartável com dados fictícios.

## Contexto de aprendizado

Projeto educacional que permite compreender como o Java interage diretamente com um banco relacional antes da utilização de abstrações como JPA e Hibernate. Não é uma aplicação de produção.

**Victor Terrengui Brandi** · [GitHub](https://github.com/VictorTbrandi)
