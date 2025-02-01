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

![Diagrama de Entidades](https://github.com/user-attachments/assets/1a7abbd4-2aea-4888-89ca-266484c4e2ec)



## Diagrama de Classes do Domínio
![Diagrama Dominio2_page-0001 (1)](https://github.com/user-attachments/assets/47b7ff01-246d-403d-af18-d3e002fc6c47)


> O diagrama de classes representa as entidades do domínio da aplicação e seus relacionamentos. A classe Cliente está associada a múltiplos Agendamentos, enquanto cada Pet também pode participar de vários Agendamentos. A classe Servico lista os serviços disponíveis (banho, tosa etc.) e também se relaciona com Agendamento.

As classes de controller recebem as informações da View, Passam para a camada de Serviço que faz os tratamentos lógicos quando cabe e lança as exceções em caso de erro, passando então para a camada de repositório que trata para o modelo de entidades e envia para o banco de dados.

### Imagem de exemplo:
![exemplo CSRM MVC](https://github.com/user-attachments/assets/5bdbcbf7-3112-4eca-8414-d00f5c8906fa)


