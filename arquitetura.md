### Análise Ferramenta JArchitect

Foi realizado o download da Ferramenta através do site https://www.jarchitect.com/ , a instalação não é complexa e possui 
portabilidade para vários Sistemas Operacionais.

Após a criação do projeto, utilizando o código de um projeto opensource de um sistema simples de uma locadora, que foi compilada no IntelliJ, é possível realizar análises na qual traz inúmeras informações referentes a métricas, padrões de arquitetura, refatoração, etc.

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/Diagnostico.png?raw=true)

A ferramenta também possui integração com outras importantes ferramentas, como Sonar, Jenkins, Hudson...

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/Integra%C3%A7%C3%A3o.png?raw=true)

Após executar e analisar a ferramenta,  identifiquei uma funcionalidade muito interessante dentre várias que ela possui, que é a capacidade de identificar "Code smell" no código de forma automatizada, identificando pontos que não estão incorretos, mas que podem ser melhorados e aperfeiçoados. Nesse print podemos identificar a ampla análise que pode ser realizada, métodos muito grandes e com maior complexidade, métodos com muitas variáveis locais, tipos com baixa coesão, etc.

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/CodeSmell.png?raw=true)

É possível visualizar a Complexidade Ciclomática através de um gráfico, onde a cor vermelha define uma maior complexidade no código e podemos acessar de forma interativa cada bloco do gráfico.

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/ComplexidadeCiclomatica.png?raw=true)

Não é uma boa prática códigos com inúmeros comentários, pois o mesmo precisa ser o mais legível possível sem essa forte dependência que geralmente é desnecessária, logo, essa ferramenta identifica a porcentagem em que comentários estão presentes no código analisado.

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/Coment%C3%A1rios.png?raw=true)

Há possibilidade de exportar relatórios em .html com informações e gráficos referente a análises realizadas pela ferramenta, foi inserido o .pdf do relatório, que está disponível no diretório jeancarlosjc/ls2017/images 

