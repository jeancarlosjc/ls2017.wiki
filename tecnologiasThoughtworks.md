* 21 - CI theatre <p>
Utilizada para análise de integração entre componentes de um software, visando a integração continua, o servidor CI constrói o projeto e executa testes para garantir que todo o sistema de software realmente esteja integrado e esteja em um estado sempre liberável, satisfazendo assim os princípios da entrega contínua. Porém nem todos os desenvolvedores seguem conforme esperado, realizando uma "integração" menos real e detalhada do software.
Artigo referente a integração continua e práticas : https://martinfowler.com/articles/continuousIntegration.html

* 25 - Linux Security Modules <p>
O Linux Security Modules ( LSM ) é uma estrutura que permite que o kernel do Linux ofereça suporte a uma variedade de modelos de segurança do computador, evitando a escolha de somente um modelo a qualquer implementação de segurança. A estrutura está licenciada nos termos da GNU General Public License e é parte padrão do kernel do Linux desde o Linux 2.6. Apparmor , SELinux , Smack e TOMOYO Linux são os módulos atualmente aceitos no kernel oficial.
http://www.kroah.com/linux/talks/usenix_security_2002_lsm_paper/lsm.pdf

* 26 - Apache Mesos foi criado com os mesmos principios do kernel Linux, mas a diferença é que é em outro nível de abstração. O Mesos roda em todos os nós de cluster e prove a frameworks como Apache Spark, Hadoop, Cassandra, Kafka, Elastic Search e outros uma API para alocar recursos e rodarem suas tasks através de todo o cluster ou cloud. Em um Mesos cluster, CPU, memória, disco e outros recursos computacionais de todas as máquinas, virtuais ou físicas, são abstraídos em um único pool de recursos. Facilitando a criação e otimizando a utilização de sistemas distribuídos.
http://mesos.apache.org/

* 58 - Cake and Fake <p>
Foi reconhecido quando a comunidade .NET começou a desenvolver alternativas para o MSBuild que são mais fáceis de manter e mais flexíveis, e evoluem de forma mais fluida à medida que um projeto cresce. Duas dessas alternativas são Cake and Fake. Cake usa uma DSL construída em C #, enquanto Fake usa F #. Cada um viu um crescimento significativo ao longo do ano passado e provou ser uma alternativa viável para o MSBuild para orquestrar tarefas comuns de compilação em projetos .NET.
https://cakebuild.net/

* 64 - Talisma <p>
Com a evolução das ferramentas que gerenciam senhas e segredos em códigos desenvolvidos, Talisma é uma ferramenta de análise de repositório, como o Gitrob, porém mais pró-ativas, Talisma faz um scanner no código gerando combinações de padrões predefinidos.
https://github.com/thoughtworks/talisman

* 68 - Boottlewater <p> 
Essa ferramenta é utilizada para quem utiliza vários dados que seguem um fluxo e durante esse fluxo há mudanças. Convertendo as mudanças no log escrito da PostgreSQL em eventos Kafka, o que se torna uma desvantagem da ferramenta, no entanto, é que você está vinculado a eventos de banco de dados de baixo nível em vez de eventos de negócios de nível superior, que é recomendado como base para uma arquitetura orientada a eventos. https://github.com/confluentinc/bottledwater-pg

* 75 - Spinnaker <p>
Spinnaker é uma plataforma de entrega (criada pela NetFlix) contínua multi-nuvem de fonte aberta para liberar mudanças de software com alta velocidade e confiança, possui também pipelines de evolução que executam testes, utilizam várias bibliotecas e ferramentas, por exemplo, git events, Jenkins, Travis CI, Docker, CRON, etc.
Criado na Netflix, foi testado em várias partes em milhões de implementações. Ele combina um poderoso e flexível sistema de gerenciamento de pipeline com integrações para os principais provedores de nuvem.
https://www.spinnaker.io/

* 81 - Redux <p>
Uma ferramenta que traz muitas funcionalidades, bibliotecas, auxiliando no desenvolvimento de códigos em JavaScript de maneira mais fácil. O que mais atrai na ferramenta, é devido podermos verificar as mudanças em tempo real do código, combinada com um depurador de viagem no tempo do projeto. Quem é acostumado a utilizar o WordPress, pode conhecer a ferramenta Redux Framework.
http://redux.js.org/

* 91 - Caffe <p>
Um framework deep learning com foco em visões de telas, possui uma arquitetura expressiva na qual modelos e otimização são definidos por configuração sem codificação rígida. O código extensível promove o desenvolvimento ativo. No primeiro ano de Caffe, foi conquistado por mais de 1.000 desenvolvedores e muitas contribuições importantes contribuíram. Graças a esses contribuintes, o framework acompanha o estado da arte tanto no código como nos modelos. Esse framework Caffe já possui projetos de pesquisa acadêmica, protótipos de inicialização e até mesmo aplicações industriais em larga escala em visão, fala e multimídia. 
http://caffe.berkeleyvision.org/

* 94 - Instana <p>
Um gerenciador de desempenho de aplicativos, o foco dessa aplicação é o fato de que atualmente a infra estrutura dos aplicativos mudam conforme a tecnologia avança, então é necessário ter uma aplicação automatizada que mapeia as mudanças e reeloca cada aplicação mantendo um desempenho melhor conforme suas mudanças. Possui gráficos, alertas de desempenho, tabelas com vários dados referente a desempenho, etc.
https://www.instana.com/