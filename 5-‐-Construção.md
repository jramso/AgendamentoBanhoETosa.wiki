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