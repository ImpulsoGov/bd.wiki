🔗**Links importantes:**

- **Indicador 7:** Proporção de pessoas com diabetes, com consulta e hemoglobina glicada solicitada no semestre. [NOTA TÉCNICA Nº 23/2022-SAPS/MS](http://189.28.128.100/dab/docs/portaldab/documentos/nota_tecnica_23.pdf)

O fluxo atual para disponibilização da **Lista Nominal de Pessoas com Diabetes** é representado pelo fluxograma abaixo:

![image](https://github.com/ImpulsoGov/bd/assets/65468904/f9649175-3222-49b7-ab6a-071572bdfd40)

<h1>1. Código Transmissão</h1>

[Código de Transmissão](https://github.com/ImpulsoGov/bd/blob/main/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql)

<h2>Estrutura do código:</h2>
<h3>Denominador</h3>
<p>A seleção do denominador de pessoas diabeticas é feita com base em duas subconsultas:</p>
<ol>
<li>
<p><strong>Cidadãos que possuem diabetes autorreferida (<a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L2C1-L23C2">link</a>)</strong></p>
<p>Traz os cidadãos que possuem diabetes <strong>autorreferida</strong> indicada pelo campo <code>st_diabete = 1</code> da tabela que agrega os dados de <strong>Cadastro Individual</strong> (<code>tb_fat_cad_individual</code>)</p>
</li>
<li>
<p><strong>Cidadãos que possuem diabetes diagnosticada (<a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L24C2-L47C2">link</a>)</strong></p>
<p>Traz os cidadãos que possuem diabetes diagnósticada a partir dos <strong>Atendimentos Individuais</strong> presentes na tabela (<code>tb_fat_atendimento_individual</code>) cujos códigos CID/CIAP (<code>nu_cid</code> e <code>nu_ciap</code> ) registrados sejam os códigos considerados para identificação da pessoa com diabetes conforme nota técnica do indicador. O mesmo vale para as famílias de CBOS dos profissionais (<code>nu_cbo</code>)</p>
</li>
</ol>
<p>Essas duas subconsultas são utilizadas para construir a <a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L48C1-L72C2"><strong>consulta</strong></a> que traz o denominador utilizado na lista nominal, trazendo para cada cidadão suas informações de cadastros e se possuem ou não diabetes diagnosticada ou autorreferida</p>

🗨️A idenficação de cada cidadão e feita pelo campo criado <code>chave_paciente</code> que agrega o nome do cidadao (<code>no_cidadao</code>) e sua data de nascimento (<code>co_dim_tempo_nascimento</code>) presentes na tabela <code>tb_fat_cidadao_pec</code></p>

<h3>Numerador:</h3>
<p>A seleção dos cidadãos que irão compor o numerador é feita com base nas subconsultas:</p>
<ol>
<li>
<p><strong>Hemoglobina glicada (<a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L74C2-L93C2">link</a>)</strong></p>
<p>Traz para os cidadãos presentes no denominador definido anteriormente a <strong>data de solicitação de hemoglobina glicada mais recente</strong>, presente na tabela que registra os procedimentos solicitados nos atendimentos individuais (<code>tb_fat_atd_ind_procedimentos</code>).</p>
<p>É aplicado um filtro para trazer apenas os registros cujos códigos de procedimentos (<code>co_proced</code>) sejam referentes ao registro individualizado da solicitação da Dosagem de Hemoglobina Glicosilada ****através do código <strong>SIGTAP 02.02.01.050-3</strong> (conforme infomado na nota técnica) ou código rápido <strong>ABEX008</strong> referente ao código ativado quando o campo rápido da Ficha CDS é preenchido (conforme <a href="http://189.28.128.100/dab/docs/portaldab/documentos/guia_qualificacao_thrift.pdf">Guia de Qualificação Thrift</a>). Também são filtradas somente as famílias de CBO consideradas para o atendimento individual.</p>
</li>
<li>
<p><strong>Consulta Diabetes (<a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L94C3-L118C2">link</a>)</strong></p>
<p>Traz para os cidadãos presentes no denominador a <strong>data de consulta mais recente para a condição diabetes</strong> a partir dos atendimentos individuais (<code>tb_fat_atendimento_individual</code>) cujos CID/CIAP registrados sejam os códigos considerados para identificação da pessoa com diabetes, assim como as famílias de CBOs consideradas pela nota técnica do indicador.</p>

🗨️ As datas de solicitação de consulta glicada mais recente e a data de consulta mais recente para a condição de diabetes são validadas na <a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L217C2-L298C36">última consulta</a> do código, para verificar se foram realizadas na janela dos <strong>6 meses anteriores ao último dia do quadrimestre analisado</strong>.</p>

</li>
</ol>
<h3><strong>Vinculação:</strong></h3>
<p>Quatro subconsultas são utilizadas para trazer os dados de vinculação dos pacientes:</p>
<ol>
<li>
<p><strong>Cadastro individual recente (<a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L120C3-L148C3">link</a>)</strong></p>
<p>Traz para os cidadãos presentes no denominador os dados do cadastro individual mais recente presentes na tabela <code>tb_fat_cad_individual</code>: microárea, data do último cadastro individual, dados do estabelecimento, equipe e ACS de cadastro.</p>
</li>
<li>
<p><strong>Visita domiciliar recente (<a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L149C3-L166C4">link</a>)</strong></p>
<p>Traz para os cidadãos presentes no denominador os dados da visita domiciliar mais recente presentes na tabela <code>tb_fat_visita_domiciliar</code>:  data da última visita e nome do ACS que a realizou.</p>
</li>
<li>
<p><strong>Cadastro domiciliar recente</strong> <strong>(<a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L167C3-L195C2">link</a>)</strong></p>
<p>Traz para os cidadãos presentes no denominador os dados do cadastro da família e domicílio  mais recente presentes na tabela <code>tb_fat_cad_dom_familia</code>:  microárea do domicílio, endereço do paciente, data do último cadastro domiciliar, dados do estabelecimento, equipe e ACS de cadastro.</p>
</li>
<li>
<p><strong>Atendimento recente (<a href="https://github.com/ImpulsoGov/bd/blob/b31aa6dcc2dc6f70288e91710579f3645c6eb938/Scripts/transmissor_impulso_esus/lista_nominal_diabeticos.sql#L196C3-L216C2">link</a>)</strong></p>
<p>Traz os dados de atendimento individual mais recente, presentes na tabela <code>tb_fat_atendimento_individual</code> para cada cidadão do denominador: Data da última consulta, dados de estabelecimento e equipe que realizou o último atendimento</p>
</li>
</ol>
<h2>Tabela Transmitida</h2>
<p>Os dados transmitidos são armazenados na tabela <code>lista_nominal_diabeticos</code> que apresenta a segiunte estrutura</p>


coluna | tipo de dado | descrição
-- | -- | --
municipio_id_sus | varchar(6) | Identificador SUS do município
quadrimestre_atual | text | Quadrimestre atual. Formato YYYY.QQ
realizou_solicitacao_hemoglobina_ultimos_6_meses | bool | Indica a se realizou ou não a solicitação de hemoglobina glicada nos últimos 6 meses
dt_solicitacao_hemoglobina_glicada_mais_recente | varchar(11) | Traz a data de solicitação de hemolgobina glicada mais recente
realizou_consulta_ultimos_6_meses | bool | Indica se realizou consulta para avaliar a condição de diabetes nos últimos 6 meses
dt_consulta_mais_recente | date | Traz a data de consulta para avaliar a condição diabetes mais recente
co_seq_fat_cidadao_pec | int8 | Chave da tabela tb_fat_cidadao_pec do paciente
cidadao_cpf | varchar(11) | CPF do cidadão
cidadao_cns | varchar(15) | CNS do cidadão
cidadao_nome | varchar(500) | Nome do cidadão
cidadao_nome_social | varchar(500) | Nome social do cidadão
cidadao_sexo | text | Sexo do cidadão
dt_nascimento | date | Data de nascimento do cidadão
estabelecimento_cnes_atendimento | text | CNES do estabelecimento onde foi realizado o último atendimento individual do cidadão
estabelecimento_cnes_cadastro | text | CNES do estabelecimento do último cadastro individual do cidadão
estabelecimento_nome_atendimento | text | Nome do estabelecimento do último atendimento indivisual
estabelecimento_nome_cadastro | text | Nome do estabelecimento do último cadastro individual
equipe_ine_atendimento | text | INE da equipe do último atendimento individual
equipe_ine_cadastro | text | INE da equipe do último cadastro individual
equipe_nome_atendimento | text | Nome da equipe do último atendimento individual
equipe_nome_cadastro | text | Nome da equipe do último cadastro individual
acs_nome_cadastro | text | Nome do ACS do último cadastro individual
acs_nome_visita | text | Nome do ACS da última visita domiciliar
possui_diabetes_autoreferida | bool | Indica se o paciente possui ou nao diabetes autorreferida
possui_diabetes_diagnosticada | bool | indica se o paciente possui ou não diabetes diagnosticada
data_ultimo_cadastro | date | Data do último cadastro individual
dt_ultima_consulta | date | Data do atendimento individual mais recente
se_faleceu | int8 | Indica se o paciente faleceu
se_mudou | int8 | Indica se o paciente se mudou
criacao_data | timestamptz | Data de criação do registro
atualizacao_data | timestamptz | Data de atualização dos registros


# 2. Unificação das transmissões por município

A [view ](https://github.com/ImpulsoGov/bd/blob/main/Scripts/impulso_previne_dados_nominais/lista_nominal_diabeticos_unificada.sql) `lista_nominal_diabeticos_unificada` unifica todas as tabelas de `lista_nominal_diabeticos` por municipio


# 3. Lista final consumida no painel

O [código da view](https://github.com/ImpulsoGov/bd/blob/main/Scripts/impulso_previne_dados_nominais/painel_enfermeiras_lista_nominal_diabeticos.sql)`painel_enfermeiras_lista_nominal_diabeticos` traz a estrutura da tabela final que é consumida no painel da Lista Nominal de Pessoas com Diabetes (armazenada na tabela de mesmo nome em nosso banco de produção). 

A tabela apresenta a seguinte estrutura:

| coluna | tipo | descrição |
| --- | --- | --- |
| municipio_id_sus | varchar | Identificador SUS do município |
| municipio_uf | text | Município e UF |
| quadrimestre_atual | text | Quadrimestre atual. Formato YYYY.QQ |
| realizou_solicitacao_hemoglobina_ultimos_6_meses | bool | Indica a se realizou ou não a solicitação de hemoglobina glicada nos últimos 6 meses |
| dt_solicitacao_hemoglobina_glicada_mais_recente | varchar | Traz a data de solicitação de hemolgobina glicada mais recente |
| realizou_consulta_ultimos_6_meses | bool | Indica se realizou consulta para avaliar a condição de diabetes nos últimos 6 meses |
| dt_consulta_mais_recente | date | Traz a data de consulta para avaliar a condição diabetes mais recente |
| prazo_proxima_solicitacao_hemoglobina | text | Indicao o prazo para solicitação de hemoglobina glicada |
| prazo_proxima_consulta | text | Indica o prazo para realizar consulta para avaliar a condição diabetes |
| consulta_e_solicitacao_hemoglobina_em_dia | int4 | Indica se o paciente possui ambas consulta e solicitação de hemoglobina em dia |
| status_em_dia | text | Indica se o paciente está em dia ou não |
| status_usuario | text | Indica para quais critérios o paciente está ou não em dia |
| identificacao_condicao_diabetes | text | Indica qual o tipo de identificação da diabetes  |
| cidadao_cpf | text | CPF do cidadão |
| cidadao_cpf_dt_nascimento | text | CPF ou data de nascimento do cidadão |
| cidadao_cns | text | CNS do cidadão |
| cidadao_nome | text | Nome do cidadão |
| cidadao_nome_social | varchar | Nome social do cidadão |
| cidadao_sexo | varchar | Sexo do cidadão  |
| dt_nascimento | date | Data de nascimento do cidadão |
| cidadao_idade | int4 | Idade do cidadão |
| cidadao_faixa_etaria | text | Faixa etária do cidadão |
| estabelecimento_cnes_atendimento | text | CNES do estabelecimento onde foi realizado o último atendimento individual do cidadão |
| estabelecimento_cnes_cadastro | text | CNES do estabelecimento do último cadastro individual do cidadão |
| estabelecimento_nome_atendimento | text | Nome do estabelecimento do último atendimento indivisual |
| estabelecimento_nome_cadastro | text | Nome do estabelecimento do último cadastro individual |
| equipe_ine_atendimento | text | INE da equipe do último atendimento individual |
| equipe_ine_cadastro | text | INE da equipe do último cadastro individual |
| equipe_nome_atendimento | text | Nome da equipe do último atendimento individual |
| equipe_nome_cadastro | text | Nome da equipe do último cadastro individual |
| acs_nome_cadastro | text | Nome do ACS do último cadastro individual |
| acs_nome_visita | text | Nome do ACS da última visita domiciliar |
| possui_diabetes_autorreferida | bool | Indica se o paciente possui ou nao diabetes autorreferida |
| possui_diabetes_diagnosticada | bool | indica se o paciente possui ou não diabetes diagnosticada |
| apenas_autorreferida | int4 | Indica se o paciente possui ou não apenas diabetes autorreferida |
| diagnostico_clinico | int4 | Inda se o paciente possui ou não diagnósptico clínico para diabetes |
| data_ultimo_cadastro | date | Data do último cadastro individual |
| dt_ultima_consulta | date | Data do atendimento individual mais recente |
| se_faleceu | int4 | Indica se o paciente faleceu |
| se_mudou | int4 | Indica se o paciente se mudou |
| criacao_data | timestamptz | Data de criação do registro |
| atualizacao_data | timestamptz | Data de atualização dos registros |

