# Resumo do Projeto

> O UAU Dog é um estabelecimento especializado em serviços para pets, oferecendo pet shop, banho e tosa, e clínica veterinária. No entanto, o serviço de banho e tosa ainda é gerenciado manualmente, o que causa uma série de problemas, como atrasos, dificuldade no controle de horários, ausência de um registro histórico de atendimentos e perda de oportunidades de fidelização de clientes. Para resolver essas questões, este projeto visa desenvolver uma API que automatize o processo de agendamento e gerenciamento dos serviços de banho e tosa, fornecendo um sistema organizado, eficiente e escalável.`

> A API permitirá o cadastro e gerenciamento de clientes, pets, serviços contratados e agendamentos. Cada cliente terá informações básicas cadastradas, como nome, telefone e endereço, permitindo um acompanhamento detalhado do perfil do consumidor. Os pets também serão cadastrados, com informações como nome, espécie, raça, idade e observações adicionais, garantindo que os atendimentos possam ser personalizados.`

> Os serviços de banho e tosa serão configuráveis, incluindo informações como tipo do serviço (banho simples, tosa higiênica, tosa completa, entre outros), tempo estimado de realização, e preço. O sistema de agendamento permitirá associar um cliente a um ou mais pets e selecionar o serviço desejado, além de informar a data e horário. Essas informações serão validadas para evitar conflitos de horário, garantindo um fluxo de trabalho eficiente para o estabelecimento.`

> Além disso, a arquitetura do sistema foi desenvolvida com uma separação modular por serviços, utilizando conceitos de boas práticas como a injeção de dependência e a abstração de camadas. Isso possibilita que, no futuro, a API seja expandida para incluir funcionalidades como:`

* > `Agendamento de serviços veterinários, como consultas, vacinação e tratamentos.`
* > `Integração de programas de fidelidade, permitindo descontos e promoções automáticas para clientes frequentes.`
* > `Geração de relatórios de histórico de atendimentos e faturamento.`
* > `Envio de notificações automáticas por e-mail ou SMS para lembrar os clientes dos seus agendamentos.`
* > `O projeto utiliza a arquitetura RESTful e será desenvolvido com o framework .NET em C#, garantindo robustez e desempenho. Para o armazenamento de dados, será utilizado o banco de dados PostgreSQL, configurado para gerenciar relacionamentos entre tabelas como Clientes, Pets, Serviços e Agendamentos.`

> `As principais variáveis e funcionalidades do sistema são:`

* > `Cliente: nome, telefone, endereço.`
* > `Pet: nome, espécie, raça, idade, observações.`
* > `Serviço: nome do serviço, descrição, duração, preço.`
* > `Agendamento: cliente, pet, serviço, data e hora do atendimento, status (agendado, concluído, cancelado).`
* > `Com este projeto, o UAU Dog terá uma solução tecnológica moderna para gerenciar o serviço de banho e tosa, promovendo eficiência operacional e melhor experiência para seus clientes. A modularidade do sistema garante flexibilidade para atender às necessidades atuais e futuras do estabelecimento.`