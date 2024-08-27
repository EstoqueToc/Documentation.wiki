# Contexto de Negócio

A **EstoqueToc** é um sistema de gerenciamento de estocagem que tem como objetivo gerar funcionalidades tecnológicas que proporcionem agilidade, facilidade, praticidade para atender empresas de pequeno e médio porte.

Segundo dados da Associação Brasileira de Logística (ABRALOG), o custo médio do estoque no Brasil é de 12,6% do faturamento bruto das empresas, sendo que cerca de 30% desse valor corresponde a perdas por problemas de gestão. É um dos principais desafios enfrentados pelas empresas no cenário atual. A EstoqueToc veio como uma solução inovadora e eficaz para o gerenciamento de estoque de mercadorias em pequenas e médias empresas, gerando menor impacto financeiro causado devido a perdas frequentes de produtos.

Com a evolução da tecnologia e as necessidades emergentes das empresas, a EstoqueToc será atualizada para uma nova versão que incluirá não apenas uma aplicação web, mas também uma aplicação móvel, inicialmente para Android, desenvolvida em Kotlin. Esta nova versão será migrada para a nuvem, utilizando a infraestrutura da AWS, garantindo maior escalabilidade, segurança e disponibilidade. Além disso, novas funcionalidades serão implementadas, como o cadastro em lote de usuários e produtos, e a capacidade de cadastrar produtos utilizando um leitor de código de barras diretamente na aplicação Android.

***

# Visão Geral

O estoque é um dos ativos mais importantes de uma empresa, pois representa o seu capital investido em produtos ou materiais que serão utilizados na produção ou na venda.

Apesar de 92% dos varejistas afirmarem possuir um setor voltado para gestão de estoques, somente cerca de 1/3 deles investem em sistemas de gestão, conforme pesquisa realizada pela H2R Pesquisas Avançadas. Para pequenas e médias empresas, o investimento em tecnologias para gestão de estoques e processos logísticos ainda é um desafio. Isso é evidenciado pelo fato de que quase 30% dos pequenos negócios ainda não entraram no mercado digital, de acordo com o Sebrae e a FGV.

A EstoqueToc atende essa necessidade crítica ao fornecer um sistema de controle de estoque que evita desorganização nos processos, falta de produtos, mercadorias paradas por muito tempo, desperdícios, excessos e perdas, tudo isso impactando positivamente na rentabilidade e competitividade do negócio. Com a nova versão, que inclui uma aplicação móvel e funcionalidades avançadas como cadastro em lote e leitor de código de barras, a EstoqueToc se posiciona ainda mais como uma ferramenta essencial para a gestão eficiente de estoques.

***

# Escopo

O escopo do projeto define o que está incluído e o que está excluído do sistema de gerenciamento de estoque, delimitando o seu alcance e os seus limites. Em nosso escopo temos como inclusões:

* `Produtos`: são os itens que são armazenados, movimentados e vendidos pela empresa.

* `Estoque`: é o local onde os produtos são guardados, organizados e controlados pela empresa.

* `Setores`: são as áreas da empresa que se relacionam com o estoque, como compras, vendas, financeiro e logística.

* `Usuários`: são as pessoas que utilizam o sistema de gerenciamento de estoque, como gestores, colaboradores, clientes, fornecedores, etc.

* `Funcionalidades`: são as ações que o sistema de gerenciamento de estoque realiza, como cadastro, consulta, alteração, exclusão, movimentação, integração, geração de relatórios e indicadores, etc.

* `Requisitos`: são as especificações que o sistema de gerenciamento de estoque deve atender, como funcionais, não funcionais, de qualidade, de segurança, etc.

E como exclusões temos:

* `Outros produtos`: são os itens que não são armazenados, movimentados e vendidos pela empresa.

* `Outros estoques`: são os locais onde os produtos não são guardados, organizados e controlados pela empresa.

* `Outros setores`: são as áreas da empresa que não se relacionam com o estoque, como marketing, recursos humanos, jurídico, etc.

* `Outros usuários`: são as pessoas que não utilizam o sistema de gerenciamento de estoque, como concorrentes, fiscais, auditores, etc.

* `Outros requisitos`: são as especificações que o sistema de gerenciamento de estoque não precisa atender, como legais, regulatórios etc.

***

# Premissas e Restrições

Premissas e as restrições são os fatores internos e externos que podem influenciar no desenvolvimento do projeto, afetando o seu escopo, o seu cronograma, o seu custo, o seu risco, etc.

1. As premissas do projeto são:
* A empresa possui um estoque físico, onde os produtos são armazenados, organizados e controlados.

* A empresa possui uma rede de internet, onde o sistema de gerenciamento de estoque pode ser acessado e utilizado pelos usuários.

* A empresa possui uma equipe de suporte, onde o sistema de gerenciamento de estoque pode ser instalado, configurado e mantido.

* A empresa possui uma equipe de treinamento, onde o sistema de gerenciamento de estoque pode ser ensinado, aprendido e utilizado pelos usuários.

2. As restrições do projeto são:
* O sistema de gerenciamento de estoque deve ser desenvolvido em um prazo de seis meses, a partir da data de início do projeto.

* O sistema de gerenciamento de estoque terá um orçamento limitado.

* O sistema de gerenciamento de estoque deve seguir a metodologia ágil Lean UX, que envolve ciclos curtos e iterativos de pesquisa, design, implementação e validação.

* O sistema de gerenciamento de estoque deve atender aos requisitos funcionais e não funcionais definidos no escopo do projeto, garantindo a qualidade, a segurança e a satisfação do cliente.

* O sistema de gerenciamento de estoque deve ser responsivo, adaptando-se aos diferentes dispositivos e plataformas de acesso dos usuários, como computadores, tablets, smartphones, etc.

***

# Métricas

Em nosso sistema, utilizamos métricas para monitorar o fluxo de produtos em estoque, garantindo assim que a pessoa responsável por esses produtos consiga ter as informações necessárias sobre o controle de estoque da empresa de maneira prática e ágil.

* `Abaixo`, destacamos as métricas chave que utilizamos para melhorar a visão que a empresa terá referente aos seus produtos

* `Dentro do esperado`: acima de 50%.

* `Alerta`: Consideramos uma métrica de alerta quando os produtos do estoque estiverem abaixo de 50%.

* `Crítico`: quando os produtos do estoque estiverem abaixo de 30%.

Essas métricas nos permitem avaliar se há uma quantidade mínima de produto no estoque, garantindo que nosso cliente evite futuros problemas de falta de produto para vendas.

***

# Especificação de APIs

`Slack`:
Para o envio de notificações para os clientes, foi utilizada a API do Slack, que está sendo chamada 
através do Java, que dispara notificações quando existe qualquer mudança de status máquina, mudança 
essa que é feita quando qualquer componente estiver com níveis acima do ideal, assim o Cliente Java 
envia notificações informando se o totem está ok, em alerta, ou em um nível crítico. Além disso, o Slack 
também faz o envio dos arquivos logs para o cliente diariamente.

`Acessibilidade em Libras `:
Essa API é fornecida pelo governo brasileiro e é projetada para fornecer acessibilidade em Libras (Língua Brasileira de Sinais) para pessoas surdas ou com deficiência auditiva. Essa API pode ser integrada em sites ou aplicativos governamentais para fornecer tradução de conteúdo para Libras em tempo real. Isso ajuda a garantir que o conteúdo online seja acessível para todos os cidadãos, independentemente de suas necessidades de acessibilidade.

`Leitor de Código de Barras`:
Essa API permite que um programa de software interprete e processe informações contidas em códigos de barras. Os códigos de barras são amplamente utilizados em diversos setores, como varejo, logística e saúde, para identificar produtos, rastrear inventário, registrar transações e muito mais. Com uma API de leitor de código de barras, você pode integrar essa funcionalidade em seu aplicativo para escanear e interpretar códigos de barras automaticamente, seja através da câmera de um dispositivo móvel ou de um scanner.

`E-mail`:
Uma API de e-mail é um conjunto de rotinas, protocolos e ferramentas que permitem que um programa de software acesse recursos ou serviços relacionados a e-mails. Essa API pode ser usada para enviar, receber, verificar e gerenciar e-mails de forma automatizada. Por exemplo, você pode usar uma API de e-mail para enviar e-mails de confirmação de registro em um site, para criar campanhas de e-mail marketing automatizadas, ou até mesmo para integrar funcionalidades de e-mail em um aplicativo móvel.

Essas APIs são ferramentas poderosas que adicionam funcionalidades em nosso aplicativo e sistema, melhorando a experiência de nossos usuários e ampliando o alcance e acessibilidade dos nossos serviços.