## Imersão

A fase de imersão identificou as necessidades do público-alvo e determinou o Produto Mínimo Viável (MVP), que incluirá:

- Cadastro de clientes e seus dados básicos.  
- Registro de pets vinculados aos clientes.  
- Agendamento de serviços de banho e tosa com datas e horários específicos.  
- Visualização dos agendamentos por cliente ou por dia.  

Essas funcionalidades mínimas são necessárias para resolver os problemas identificados e atender às necessidades do **UAU Dog**. A estrutura modular também permitirá expansão para outros serviços, como vacinação ou tratamentos médicos.

---

## Problemas que o Projeto Visa Resolver

- Falta de organização nos agendamentos de banho e tosa.  
- Dificuldade de rastrear histórico de serviços realizados para clientes e pets.  
- Ineficiência na comunicação com os clientes sobre horários disponíveis.  
- Inexistência de sistema para promover descontos ou recompensas para clientes fiéis.  
- Ausência de uma base tecnológica que permita integração de novos serviços no futuro.  

---

## Pessoas que o Projeto Visa Ajudar

O projeto tem como objetivo atender os seguintes tipos de pessoas:

- Donos de pets que desejam agendar serviços de banho e tosa de forma rápida e prática.  
- Funcionários do **UAU Dog** responsáveis por gerenciar os serviços de banho e tosa.  
- Administradores do **UAU Dog** que desejam melhorar a organização e aumentar a satisfação do cliente.  
- Clientes interessados em agendar serviços veterinários no futuro, como consultas e vacinação.  

## Benefícios do Projeto

A API para agendamento de banho e tosa do **UAU Dog** trará diversos benefícios, incluindo:

- **Agilidade no Atendimento:** O sistema automatiza a organização de horários, evitando conflitos e otimizando a gestão do tempo.  
- **Melhor Experiência do Cliente:** Com agendamentos organizados, os clientes terão seus pets atendidos pontualmente e com maior qualidade no serviço.  
- **Histórico de Clientes e Pets:** Registros detalhados de clientes e pets permitem um atendimento personalizado, fortalecendo o relacionamento com o consumidor.  
- **Aumento da Produtividade:** Funcionários não precisarão lidar com tarefas manuais de organização, concentrando-se no atendimento e execução dos serviços.  
- **Possibilidade de Expansão:** A estrutura modular da API permite que outros serviços, como vacinação e consultas, sejam integrados no futuro, atendendo a novas demandas do mercado.  

---

## Produtos Semelhantes

- **PetBooking:** Um sistema de agendamento específico para pet shops e clínicas veterinárias, destacando-se pela integração entre serviços.  
- **InBarberApp:** Voltado para barbearias, mostra como sistemas de agendamento podem ser adaptados a diferentes nichos, melhorando o atendimento e a organização.  

Assim como os exemplos acima, a API de agendamentos para pets trará benefícios ao setor, preenchendo uma lacuna essencial na gestão de serviços para banho e tosa.

---

## Personas

### **Cliente: Gerson Rodrigues, 32 anos**  
- **Perfil:** Dono do Floquinho, um poodle de 3 anos. Gerson é um cliente fiel do UAU Dog, mas sempre encontra dificuldades para agendar o banho e tosa, perdendo tempo ligando para a loja.  
- **Benefícios da API:** Com o novo sistema, Gerson pode agendar serviços rapidamente pelo site ou aplicativo, visualizando horários disponíveis e recebendo lembretes automáticos. Isso facilita sua rotina e garante um atendimento pontual para o Floquinho.  

### **Funcionário: Ana Clara, 28 anos**  
- **Perfil:** Funcionária do UAU Dog, Ana trabalha no banho e tosa, sendo responsável por atender cerca de 10 pets por dia. Atualmente, gasta tempo desnecessário com ligações e organização manual de horários.  
- **Benefícios da API:** A automação do agendamento libera Ana para se concentrar no atendimento dos pets. Ela também tem acesso à agenda digital, sabendo exatamente quais serviços deve realizar a cada horário.  

### **Administrador: Rafael Almeida, 40 anos**  
- **Perfil:** Proprietário do UAU Dog, Rafael busca otimizar as operações do negócio para atender mais clientes sem aumentar os custos fixos.  
- **Benefícios da API:** Rafael tem acesso a relatórios detalhados sobre agendamentos, clientes e receitas, o que o ajuda a planejar promoções e identificar padrões de comportamento dos clientes. Além disso, ele pode expandir os serviços da API para incluir vacinação e consultas no futuro.  


## Soluções Encontradas

As principais soluções implementadas no projeto incluem:

- **Automação dos Agendamentos:** Redução de erros manuais ao automatizar o controle de horários.  
- **Cadastro Centralizado de Clientes e Pets:** Criação de um banco de dados unificado para facilitar o acesso a informações.  
- **Relacionamento entre Entidades:** Utilização de relações no banco de dados (como cliente, pet, e serviço) para garantir integridade e clareza nos registros.  
- **Estrutura Modular e Escalável:** O sistema foi projetado para permitir a expansão para outros serviços, como consultas veterinárias e vacinação.  

---

## Diferencial do Projeto

O principal diferencial do projeto é sua **modularidade** e foco em **integração futura**. Além de atender às necessidades de banho e tosa, a API está preparada para incorporar novos serviços, como agendamentos para vacinação e tratamentos veterinários, trazendo uma solução completa para gestão de pet shops e clínicas. 

A estrutura **RESTful** facilita a integração com aplicativos e plataformas web, oferecendo uma experiência moderna para usuários e funcionários.

---

## Backlog do Projeto

| **ID** | **História do Usuário**                                                                 | **MoSCoW**  | **Importância** | **Roadmap** |
|--------|-----------------------------------------------------------------------------------------|-------------|-----------------|-------------|
| 01     | Como cliente, quero agendar um banho e tosa para meu pet, escolhendo um horário disponível. | Must Have   | Alta            | Sprint 1    |
| 02     | Como administrador, quero acessar relatórios de agendamentos para identificar os horários mais procurados. | Should Have | Média           | Sprint 2    |
| 03     | Como funcionário, quero visualizar minha agenda diária para organizar meu trabalho.         | Must Have   | Alta            | Sprint 1    |
| 04     | Como cliente, quero receber lembretes de agendamentos para não esquecer meus horários.      | Could Have  | Baixa           | Sprint 3    |
| 05     | Como administrador, quero cadastrar novos serviços além de banho e tosa.                   | Should Have | Média           | Sprint 2    |
| 06     | Como cliente, quero consultar o histórico de serviços realizados para o meu pet.           | Could Have  | Baixa           | Sprint 3    |
