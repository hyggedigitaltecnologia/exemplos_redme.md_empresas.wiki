# **1. Padrões e Boas Práticas**

## **1.1. Variáveis**
---
O nome das variáveis devem conter apenas letras _**minúsculas**_, podendo ser formado por letras e números, espaços entre as palavras devem ser preenchidos com **_underline_** respeitando o formato _**tipo_nome**_.

## **1.2. Pré-fixo tipo variáveis**
| **Prefixo** | **Tipo** | **Exemplo**       |
|--           |--        |--                 |
| str         | string   | ``${str_name}``   |
| int         | integer  | ``${int_year}``   |
| dbl         | double   | ``${dbl_coin}``   |
| flt         | float    | ``${str_number}`` |
| boo         | boolean  | ``${str_flag}``   |
| lst         | list     | ``${str_rooms}``  |

_**Exemplo:**_
```
${str_email}
```
# **2. Constantes**
---

O nome das variáveis devem conter apenas letras **_maiúsculas_**, podendo ser formado por letras e números, espaços entre as palavras devem ser preenchidos com **_underline_** respeitando o formato _**tipo_nome**_.
```
${STR_FRONT_ENV_HML}  https://app.souionica.com.br/
```
# **3. Comentários**
---
Adicione comentários para facilitar a compreensão do código. Mantenha o comentário simples e separe-os de tal forma que o código fique limpo e legível. Escreva também os comentários onde alguma explanação é necessária. Não escreva comentários para as coisas óbvias.

# **4. Use Linhas em Branco**
---
Forneça linhas em branco entre as seções do código para melhorar a legibilidade. Use uma linha em branco nas seguintes circunstâncias:

> - Para separar as definições de _**keywords**_;
> - Para separar as variáveis locais de um método;
> - Para separar blocos de código;
> - Para separar comentários das seções lógicas do código.

# **5. Keywords**
---
As _**keywords**_ devem ser criadas obedecendo os padrões estabelecidos pelo **_Robotframework_**.
Primeira letra de cada palavra deve ser _**maiúscula**_, sendo as palavras separas por um espaço. O nome da _**keyword**_ deve fazer sua funcionalidade.
```
Validate Login
```
## **5.1. Parâmetros**
Os parâmetros devem ser configurados para serem recebidos pela **_keyword_** utilizando a **_TAG_** ``[Arguments]``.

```
Validate Login
  [Arguments]  ${str_user}  ${str_pwd}
```

## **5.2. Documentation**
Toda **_keyword_** deve conter a _**TAG**_ <code>[Documentation]</code>, e uma breve descrição de sua funcionalidade.

**_Exemplo:_**
```
Validate Login
  [Documentation]  Author: Thiago Benites
  ...              Description: Realiza a validação todas as validações do login.
  ...              ${str_user}: Usuário do sistema.
  ...              ${str_pwd}: Senha do sistema.
  [Arguments]      ${str_user}  ${str_pwd}
```
# **6. Components**
Crie uma pasta com o nome do sistema alvo, utilizando apenas caracteres **_minúsculos_**, separando as palavras com **_underline_**.

> ![image](https://user-images.githubusercontent.com/104523199/203467396-04359603-114d-4b16-ad4c-7c485fde4885.png)

O componente deve ter o nome de uma tela ou módulo e deve ser construído de forma que atenda todas as funcionalidades. Tente sempre manter uma lógica simples e _**"blindada"**_, sempre construindo **_métodos_** e **_keywords_** com tratamento de erros.

# **7. Libraries**
---
As bibliotecas **_Python_** devem ser criadas na pasta _**libraries**_ do projeto, somente com caracteres **_minúsculos_**, separando as palavras com **_underline_**. O nome deve fazer sentido levando em consideração os métodos que serão criados na biblioteca. Toda biblioteca deve ter ter um cabeçalho contendo **_"Autor"_** e **_"Descrição"_**.
``` python
"""
Author: Thiago Benites
Description: Métodos de interação via linha de comando.
"""
import os
```

## **7.1. Métodos Python**
O nome dos métodos devem ser criados utilizando somente com letras**_minúsculas_**, separando as palavras com **_underline_**. O nome deve fazer sentido levando em consideração a funcionalidade do método.
``` python
"""
Author: Thiago Benites
Description: Executa linha de comando.
str_cmd: Linha de comando que sera executada.
"""
def run_command_lines(str_cmd):
    directories = os.system(str_cmd)
    print(directories)
```
# **8. Pages**
---
Na pasta **_"pages"_** devem ser armazenados os arquivos de **_"page objects"_** com o mapeamento de todos os elementos dos **_components_**.
A estrutura segue o mesmo padrão da pasta **_components_**.

> ![image](https://user-images.githubusercontent.com/104523199/203467426-5ad0351d-0d98-4e24-9b94-f067687e14e8.png)

O nome do arquivo deve seguir o padrão ``componente_page.robot``.
> ![image](https://user-images.githubusercontent.com/104523199/203467446-21ad48d3-57da-4f94-b46a-26e7306b05d5.png)

## **8.1. Variáveis Page Objects**
A variável de elemento deve seguir o modelo ``sistema_componente_elemento_nome``.

**_Exemplos:_**

| **Elemento** | **HTML** | **Tipo** | **Exemplo**                          |
|--            |--        |--        |--                                    |
| lbl 	       | label    | -        | ``${ionica_cadastro_lbl_matricula}`` |
| txt          | input    | text	 | ``${ionica_login_txt_user}``         |
| chk          | input    | checkbox | ``${ionica_login_chk_esqueci_senha}``|
| rdo 	       | input    | radio    | ``${ionica_cadastro_rdo_sexo}``      |
| txa 	       | input    | textarea | ``${ionica_contato_txa_msg}``        |
| cbo 	       | select   | -        | ``${ionica_cadastro_cbo_estado}``    |
| btn 	       | button   | -        | ``${ionica_login_btn_entrar}``       |
| lnk 	       | a        | -        | ``${ionica_login_lnk_google}``       |
| spn          | span     | -        | ``${ionica_login_spn_msg_erro}``     |
| prg          | p        | -        | ``${ionica_home_prg_bem_vindo}``     |
| div          | div      | -        | ``${ionica_home_div_logo}``          |
| frm 	       | form     | -        | ``${ionica_cadastro_frm_aluno}``     |
| fra 	       | frame    | -        | ``${ionica_aula_fra_video}``         |
| lst          | ul       | -        | ``${ionica_consulta_lst_notas}``     |
| tbl 	       | table    | -        | ``${ionica_consulta_tbl_aluno}``     |
| etc...                                                                    |

# **9. Resources**
---
Todas as bibliotecas personalizadas devem ser criadas ser criadas nesta pasta, afim de manter uma estrutura organizada e simples.

## **9.1. Dependencies**
Bibliotecas, componentes e page objects, devem ser chamados no arquivo ``dependencies.robot``, afim facilitar eventual manutenção.

> ![image](https://user-images.githubusercontent.com/104523199/203467467-c9fefb5b-9d68-45f2-b80f-3cd2bbd576f8.png)

# **10. Config**
---
Bibliotecas Robotframework oficiais, personalizadas em Python, devem ser chamadas no arquivo ``config.robot``.

> ![image](https://user-images.githubusercontent.com/104523199/203467497-99073a2a-9baa-4cd1-9aa9-264a4da75fe0.png) 

## **10.1. Ambientes (ENV)**
As **URLs** de ambiente devem ser registradas na variável com padrão ``&{ENV_SISTEMA}``.

> ![image](https://user-images.githubusercontent.com/104523199/203467528-af7ad810-4997-4223-b9b7-f7175588d40a.png)

## **10.2. Browser capabilities**
Os capabilities do browser devem ser cadastrados na variavel ``${CAPABILITES}``.
> ![image](https://user-images.githubusercontent.com/104523199/203467539-53dbff9c-a913-4d7c-b6c3-3476ab468628.png)