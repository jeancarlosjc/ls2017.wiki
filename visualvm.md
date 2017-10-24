### Análise Ferramenta Visual VM

A ferramenta é muito simples e fácil de instalar, acessando o site https://visualvm.github.io/ realizei o download, em seguida executei o arquivo .exe do programa.
Para que fosse possível visualizar o projeto em tempo real, executei o projeto Locadora no Intellij, na qual foi utilizado na atividade anterior, ( mas pode ser utilizada outra IDE), assim o VisualVm identifica o projeto que está executando.

Após clicar no projeto, identifiquei que na primeira aba quando é executada, podemos clicar em OverView, onde conseguimos visualizar uma visão geral do software em execução, como a classe main, nome do diretório onde está o projeto, versão do Java, etc.

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/Imagens%20VisualVM/Detalhes.png?raw=true)

Em seguida, cliquei em monitor, uma aba muito interessante, onde nos informa dados que realmente são importantes no momento de criação e acompanhamento (manutenção) de um software. A aba monitor informa o desempenho da CPU, Threads, Memória, Classes...
Destaco aqui o gráfico da  “Heap”, que mostra o que a aplicação está consumindo e o tamanho reservado. Este gráfico em particular pode ser bastante útil quando estamos tentando ajustar os argumentos da JVM relacionados ao uso de memória.

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/Imagens%20VisualVM/Graficos.png?raw=true)

Ao clicar na aba Threads, visualizamos importantes informações referentes a Threads, na qual identifica o status de cada uma, quais estão executando, aguardando, parados...

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/Imagens%20VisualVM/Thread.png?raw=true)

É possível visualizar o desempenho das Threads na CPU em tempo real, na qual nos informa um gráfico que vai alterando na medida em que os dados mudam.

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/Imagens%20VisualVM/Thread%20CPU.png?raw=true)

Possui também uma funcionalidade importante, na qual é o monitoramento da utilização e desempenho da memória.

![](https://github.com/jeancarlosjc/ls2017/blob/master/Images/Imagens%20VisualVM/Mem%C3%B3ria.png?raw=true)

As funcionalidades não acabam aqui, podemos também inserir plugins como o TomCat. Em resumo geral, gostei muito da ferramenta, nos auxilia muito ao desenvolver um projeto, pois conseguimos mensurar  o desempenho do software em tempo real, assim diminuindo riscos e custos, na qual diminuirá o percentual de manutenções futuras, como ajuste de memória ou qualquer alteração que impacta no processamento da CPU, memória, etc. <p>
Esses prints podem ser visualizados no diretório : _ls2017/Images/Imagens VisualVM/_
