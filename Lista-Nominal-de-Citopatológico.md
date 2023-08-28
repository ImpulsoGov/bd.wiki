# [Código atualizado]()

# Links Importantes:*

[One Page - Citopatológico](https://www.notion.so/One-Page-Citopatol-gico-892d2aa6ae5d4f4783317866b233d55e?pvs=21)

[Pipeline de dados Lista de Citopatológico](https://www.notion.so/Pipeline-de-dados-Lista-de-Citopatol-gico-70e3afde6b5b40bdb8a2a66fc69368da?pvs=21)

[Validação dos dados da Lista de Citopatológico](https://www.notion.so/Valida-o-dos-dados-da-Lista-de-Citopatol-gico-2e906685d71c44bebe8e1128100f39db?pvs=21)

## Estrutura do código

### **Denominador**

A seleção do denominador abrange os dados de todas as mulheres do município que façam parte da faixa etárea do indicador durante o quadrimestre, ou seja, as mulheres cuja idade no final do quadrimestre esteja compreendida entre 25 e 64 anos.

Para isso calculamos a idade atual da paciente e a idade que ela terá no final do quadri atual

- **Campo identificador de cada mulher:**
    
    O identificador de cada mulher é formado pela concatenação do nome (sem espaçamento) e a data de nascimento (`chave_mulher`)
    

### **Histórico de exames citopatológico**

Consulta que trás todos os exames citopatológicos realizados pelas mulheres do município.

- **Filtros:**
    
    **Famílias CBO consideradas para o procedimento:**
    
    - enfermeiro (2235);
    - médico (2251, 2252, 2253, 2231)
    
    **Código para o registro do procedimento:**
    
    - SIGTAP 02.01.02.003 -3 – Coleta de Material p/ exame citopatológico do colo uterino
    - **Código Rápido** = ABPG010

### Numerador

A partir do histórico de exames é feita a seleção do último exame realizado por cada mulher. O numerador considera as **mulheres que** **realizaram o exame nos últimos 36 meses**. 
Também são trazidos dados sobre o estabelecimento, equipe e profissional que realizou o último exame.

## Regras de negócio

- **Data projetada do próximo exame:**
    
    Projeção da data limite de realização do próximo exame, considerando que o mesmo tem validade de 36 meses. Retorna a data de realização do último exame, somados os 36 meses.
    
    Exemplo:
    
    - Data de realização do último exame: 2022-12-05
    - Acrescentando 36 meses: 2025-12-04
    
- **Status do exame:**
    
    Indica o status atual em relação à realização do exame da mulher:
    
    - `exame_nunca_realizado`: se a mulher nunca realizou o exame
    - `exame_em_dia`: se a mulher realizou o exame nos últimos 36 meses
    - `exame_vencido`: se a mulher realizou o último exame há mais de 36 meses
    - `exame_vence_no_quadrimestre_atual`: se a mulher está com o exame em dia mas se o mesmo perde a validade no quadrimestre corrente

- **Data limite a realizar próximo exame:**
    - Caso a mulher **nunca tenha realizado o exame**: data limite é igual ao último dia do quadrimestre atual
    - Caso a mulher esteja com o **exame vencido**: data limite é igual ao último dia do quadrimestre atual
    - Caso a mulher esteja com o **exame em dia**: data limite é a data do último exame acrescidos 36 meses
    - Caso a mulher esteja com o **exame em dia** mas o exame vença durante o quadrimestre atual: data limite é igual ao último dia do quadrimestre atual

- **Dias para data limite para realizar próximo exame:**
    - Contagem de dias que faltam para a data limite de realização do próximo exame. É o resultado da subtração da data limite e a data atual)

- **Faixa etárea prioritária:**
    
    Definição de faixas etárias prioritárias de acordo com as faixas de idade em que há maior mortalidade em decorrência do câncer de colo do útero:
    
    - Idade atual da paciente entre 25 a 39: baixa
    - Idade atual da paciente entre 40 a 49: alta
    - Idade atual da paciente entre50 a 64: média
    
- **Alocação de equipe e estabelecimento:**
    
    Há duas fontes de informação para atribuição de equipe da gestante:
    
    1. Estabelecimento/equipe registrados no no **cadastro individual** mais recente
    2. Estabelecimento/equipe registrados no no **atendimento** mais recente (qualquer tipo de atendimento) 
    
    Regra: 
    
    - Se a mulher possui informações na ficha de cadastro individual → equipe e estabelecimento do *último cadastro*
    - Se não há informações no cadastro → equipe e estabelecimento do *último atendimento*
    - Se não informações nas duas fontes → paciente ‘SEM EQUIPE’
    
- **Alocação de ACS responsável:**
    
    Temos duas fontes de informação para atribuição de ACS responsável
    
    1. ACS que realizou a última visita domiciliar 
    2. ACS que realizou o último cadastro individual mais recente
    
    Regra: 
    
    - Se a mulher tem visita domiciliar → ACS responsável pela última visita
    - Se não há informações de visita domiciliar → ACS responsável pelo último cadastro
    - Se não informações nas duas fontes → paciente ‘SEM ACS’
    
- **Informações de realização do último exame:**
    
    Para as mulheres que realizaram o exame alguma vez trazemos os dados de realização do último exame:
    
    - Estabelecimento
    - Equipe
    - Profissional
    
    Ajustes a realizar após reunião de UX:
    
    Para as mulheres que realizaram o exame antes dos 25 anos e que a coleta foi feita há menos de 36 meses:
    
    - Satus: exame_realizado_antes_dos_25
    - Data de vencimento da coleta