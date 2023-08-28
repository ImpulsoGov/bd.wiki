Bem vindo a documentação do nosso repositório de códigos SQL da [Impulso Gov](https://impulsogov.org/) para consultas do banco [e-SUS](https://sisaps.saude.gov.br/esus/). Hoje nossos produtos de listas nominais funcionam a partir de um script SQL que gera relatórios com os dados do ESUS-PEC do município e envia para o banco de dados da ImpulsoGov, que mostramos numa interface construída em NextJS. 

Abaixo segue um esquema visual mais claro do nosso esquema de funcionamento de produtos de listas nominais. Nesse repositório você vê o código do transmissor em si e dos relatórios extraídos dos bancos. Para ter saber mais sobre os nossos produtos de dados públicos (Impulso Previne Público e Saúde Mental) você pode ver [aqui](https://github.com/ImpulsoGov/etl/wiki), você pode ver o código do frontend no Impulso Previne [aqui](https://github.com/ImpulsoGov/ImpulsoPrevine) e do Saúde Mental [aqui](https://github.com/ImpulsoGov/SaudeMental). 

![](https://github.com/ImpulsoGov/bd/blob/main/Untitled%20(2).png?raw=true)


## [Transmissor](https://github.com/ImpulsoGov/bd/wiki/C%C3%B3digo-do-transmissor)

Nosso modelo de extração de dados do banco eSUS municipio para o nosso banco.


## Listas nominais

Código das nossas listas nominais que são utilizados pelo nosso transmissor para puxar os dados que mostramos nas listas de nossas aplicações.
- [Lista nominal de Citopatológico](https://github.com/ImpulsoGov/bd/wiki/Lista-Nominal-de-Citopatol%C3%B3gico)
- [Lista nominal de Gestantes](https://github.com/ImpulsoGov/bd/wiki/Lista-Nominal-de-Gestantes)
- [Lista Nominal de Pessoas com Diabetes](https://github.com/ImpulsoGov/bd/wiki/Lista-Nominal-de-Pessoas-com-Diabetes)
- [Lista Nominal de Pessoas com Hipertensão](https://github.com/ImpulsoGov/bd/wiki/Lista-Nominal-de-Pessoas-com-Hipertens%C3%A3o)