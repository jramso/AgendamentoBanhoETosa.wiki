## Construção

## Tecnologia Utilizada

- **.NET (C#):**  
 > A escolha do .NET como framework principal se deve à sua robustez e suporte para construção de APIs RESTful, além de ser amplamente utilizado no mercado para aplicações empresariais. O C# fornece uma sintaxe limpa e recursos modernos para desenvolvimento.  

- **PostgreSQL:**  
 > O PostgreSQL foi escolhido como banco de dados relacional por sua confiabilidade, suporte a transações complexas e facilidade de integração com o Entity Framework. É uma solução madura, ideal para sistemas que precisam de escalabilidade e integridade de dados.  

- **Entity Framework Core:**  
 > O Entity Framework Core é utilizado como ORM (Object-Relational Mapping), o que facilita a manipulação dos dados de forma orientada a objetos, reduzindo a complexidade no acesso e na manipulação do banco.  

- **Swagger:**  
 > Implementado para documentar a API, o Swagger simplifica a comunicação com desenvolvedores e facilita o teste dos endpoints, garantindo que a API seja facilmente compreendida e utilizada.  


## Diagrama de Projeto

### Diagrama de Entidades

```mermaid
classDiagram
    class Cliente {
        +int Id
        +string Nome
        +string Telefone
        +string Endereco
        +List~Agendamento~ Agendamentos
    }

    class Pet {
        +int Id
        +string Nome
        +string Raca
        +int Idade
        +int ClienteId
        +Cliente Cliente
        +List~Agendamento~ Agendamentos
    }

    class Servico {
        +int Id
        +string Nome
        +decimal Preco
        +List~Agendamento~ Agendamentos
    }

    class Agendamento {
        +int Id
        +DateTime DataHora
        +int ClienteId
        +int PetId
        +int ServicoId
        +Cliente Cliente
        +Pet Pet
        +Servico Servico
    }

    Cliente "1" --> "0..*" Pet : possui
    Cliente "1" --> "0..*" Agendamento : agenda
    Pet "1" --> "0..*" Agendamento : está incluído em
    Servico "1" --> "0..*" Agendamento : está associado a
```

## Diagrama de Classes do Domínio

```mermaid
classDiagram
    class Cliente {
        +int Id
        +string Nome
        +string Telefone
        +string Email
        +List~Agendamento~ Agendamentos
    }
    
    class Pet {
        +int Id
        +string Nome
        +string Tipo
        +int ClienteId
        +Cliente Cliente
        +List~Agendamento~ Agendamentos
    }
    
    class Servico {
        +int Id
        +string Nome
        +decimal Preco
        +List~Agendamento~ Agendamentos
    }
    
    class Agendamento {
        +int Id
        +DateTime DataHora
        +int ClienteId
        +Cliente Cliente
        +int PetId
        +Pet Pet
        +int ServicoId
        +Servico Servico
    }
    
    Cliente "1" --> "0..*" Agendamento
    Pet "1" --> "0..*" Agendamento
    Servico "1" --> "0..*" Agendamento
    Agendamento --> Cliente
    Agendamento --> Pet
    Agendamento --> Servico
```
> O diagrama de classes representa as entidades do domínio da aplicação e seus relacionamentos. A classe Cliente está associada a múltiplos Agendamentos, enquanto cada Pet também pode participar de vários Agendamentos. A classe Servico lista os serviços disponíveis (banho, tosa etc.) e também se relaciona com Agendamento.

## Diagrama de Caso de Uso

```mermaid
usecaseDiagram
    actor Cliente as "Cliente"
    actor Administrador as "Administrador"
    actor Funcionario as "Funcionário"
    
    Cliente --> (Agendar Banho e Tosa)
    Cliente --> (Consultar Agendamentos)
    
    Funcionario --> (Gerenciar Agendamentos)
    Funcionario --> (Consultar Histórico de Serviços)
    
    Administrador --> (Adicionar Serviços)
    Administrador --> (Gerenciar Clientes)
    Administrador --> (Consultar Relatórios)
```

O diagrama de caso de uso identifica as interações entre os diferentes atores do sistema e as funcionalidades disponíveis.

O Cliente pode agendar serviços e consultar seus agendamentos.
O Funcionário gerencia os agendamentos e consulta históricos de serviços.
O Administrador realiza ações administrativas, como adicionar novos serviços, gerenciar clientes e consultar relatórios.