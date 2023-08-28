# O que é?

O Transmissor Impulso e-SUS é um programa utilizado para enviar dados consolidados do sistema PEC (Prontuário Eletrônico do Cidadão) de um município para a base de dados da ImpulsoGov. O objetivo principal é permitir o acesso às informações de cadastros, atendimentos e procedimentos das unidades de saúde, de forma a disponibilizar relatórios nominais às equipes de saúde por meio do acesso cadastrado em nossa [plataforma](https://www.impulsoprevine.org/). Esses relatórios têm como finalidade apoiar o aprimoramento da busca ativa da população cidadã em relação aos indicadores do Previne Brasil.

O programa é baseado em um script SQL que gera os relatórios nominais com os dados do PEC municipal e os envia para o banco de dados da ImpulsoGov. Esse script utiliza a extensão `postgres_fdw` do PostgreSQL, que permite acessar e consultar dados armazenados em servidores remotos do PostgreSQL. 

Veja mais sobre o funcionamento [aqui](https://www.canva.com/design/DAFoc8VtzV0/8n38KGe3KGHP7G4V0AzSlA/view?utm_content=DAFoc8VtzV0&utm_campaign=designshare&utm_medium=link&utm_source=publishsharelink).

# [Código atualizado](https://github.com/ImpulsoGov/bd/blob/main/Scripts/transmissor_impulso_esus/codigo_transmissor.sql)