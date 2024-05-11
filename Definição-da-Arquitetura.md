| | ANÁLISE | DESENHO | MECANISMO DE IMPLEMENTAÇÃO | JUSTIFICATIVA |
| --- | --- | --- | --- | --- |
| **ARQUITETURA** | | | | |
|| Persistência (armazenamento) | Banco de dados relacional | SQL Server | Escolhemos o SQL Server, por ser um banco de dados relacional, que garante robustez e eficiência no armazenamento de dados. |
|| Integração com sistemas (legados e mensageria) | Interfaces de integração | Não se Aplica | - |
|| Logs | Implementação dos recursos de log de exceções | Banco de dados (SQL Server) | A implementação de logs de defeitos através do SQL Server garante que os erros sejam registrados e monitorados adequadamente, facilitando a manutenção e o aprimoramento contínuo do sistema. |
|| Camada de acesso aos dados | Classe de comunicação com o banco, classe de persistência. | JPA | A adoção da JPA otimiza o acesso aos dados, oferecendo uma camada adicional de abstração que simplifica o gerenciamento dos dados. |
|| Agente de Coleta | Classe de comunicação com os sensores que rodará nos clientes (estação) | Não se Aplica | - |
|| Back-End | Classes de integração do Front End com a camada de acessos a dados e implentação de regras de negócios. | Java 17 / SpringBoot | O uso de Java 17 / SpringBoot permite o desenvolvimento ágil e eficiente do back-end, aproveitando um ecossistema rico em recursos. |
|| Front-End | Interface de comunicação com o usuário via Web | React, HTML, CSS, JS | A combinação de React, HTML, CSS, JS oferece flexibilidade no design da interface do usuário, garantindo uma experiência intuitiva e responsiva para os usuários finais. |
|| Build | Integração contínua | Azure DevOps | Utilizando Teste integrados. E o Azure DevOps é uma plataforma que facilita a integração contínua e o deploy automatizado, tornando o processo de build e deploy mais eficiente e confiável. |
|| Deploy | Configuração da IDE de deploy automatizado | Azure DevOps | Azure DevOps é escolhido por sua capacidade de facilitar processos contínuos de deploy automatizados. |
|| Segurança | Definição do modelo de autenticação | Token | Eles são usados para autenticar um usuário em um sistema, substituindo informações sensíveis (como uma senha) por um conjunto de caracteres, ou “token”, que representa essa informação sem revelá-la. Isso ajuda a proteger as informações do usuário contra acesso não autorizado. |
| **INFRA** | | | | |
|| Rede | Rede e dependências de rede para o funcionamento da aplicação | Wi-fi, 3G, 4G, 5G | O aplicativo necessita de conexões de rede estáveis, sendo compatível com Wi-Fi, 3G, 4G e 5G, para garantir o acesso eficiente dos usuários. |
|| Sistemas Operacionais (Servidor de Aplicação) | Sistemas operacionais necessários para todas as camadas do software | Windows | O uso do Windows Server é ideal para um sistema operacional robusto e confiável com suporte para recursos de servidor avançados. |
|| Softwares e Ferramentas para todas as camadas | Servidor de Aplicações, SDKs, Bibliotecas | Tomcat | O Tomcat é um servidor de aplicações web robusto e confiável. Ele é ideal para executar aplicações Java. |
|| Hardware/Provisionamento Cloud | Definição do ambiente de produção para a implantação da solução. | Azure | A escolha do Azure é motivada pela sua capacidade de fornecer recursos de computação escaláveis e confiáveis, permitindo um provisionamento eficiente de hardware e serviços em nuvem. |
|| Cliente (Notebook, Celular, Browser) | Definição do ambiente de produção para a utilização da solução | Windows, Chrome, Firefox, Edge, Safari | A compatibilidade com o Windows e vários navegadores (Chrome, Firefox, Edge, Safari) garante que a aplicação possua mais opções de escolha. |
| **PROCESSO** | | | | |
|| Processo | Processo de Trabalho deve utilizar metodologia ágil | SCRUM | O uso da metodologia ágil SCRUM garante flexibilidade e eficiência no desenvolvimento do software. |
|| Documentação | Definição de como o software será documentado e o que será documentado na solução | Wiki, Word | A documentação clara e concisa no Wiki e Word assegura que todos os membros da equipe compreendam as especificações e requisitos. |
|| Planejamento/Gerenciamento de Mudanças | Ferramenta para gestão do projeto, rastreabilidade, gestão de mudanças. | Microsoft Planner | Utilizando o Microsoft Planner, garantimos um gerenciamento eficaz das mudanças, mantendo a estabilidade do projeto. |
|| Edição | Diagrama de Classes, Desenho da Arquitetura | Canva, Powerpoint, Excel, Figma, Miro | As ferramentas como Canva e Powerpoint facilitam a criação de diagramas claros e arquitetura bem definida. |
|| IDE | Definição das ferramentas para o desenvolvimento | Visual Studio, IntelliJ | Visual Studio e IntelliJ oferecem um ambiente robusto para o desenvolvimento eficiente do código. |
|| Gestão de Configuração | Definição de como será realizado o Controle de Versão | Definido que deve ser o GITHUB da Faculdade, utilizar a hierarquia de branchs (Develop, Realease, Main) | O uso estratégico do GITHUB garante um controle rigoroso das versões, promovendo colaboração e consistência no código. |
|| Testes | Processo e ferramenta para realização dos Testes | Front-end - Localmente; Back-end - Insominia |



































