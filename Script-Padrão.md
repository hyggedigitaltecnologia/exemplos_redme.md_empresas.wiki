# **1. Objetivo**
---
Este **template** tem por objetivo o **auxílio** e **padronização** da automação com Robot Framework com Python. A correta utilização possibilita vantagens como:

- **Aumento da produtividade**;

  - Quando o tempo é aplicado e direcionado às ações corretas temos maior **rapidez** e **fluidez** na escrita do código, ao mesmo tempo, não perdemos a **qualidade** do processo.

- **Códigos sem erros**;

  - Ao utilizar um framework **padrão**, as chances que você tem de se deparar com erros frequentes são consideravelmente reduzidas. Isso porque todas as possíveis falhas deste código já foram **identificadas** e **resolvidas** pelos responsáveis pela criação do framework escolhido, cujo objetivo é justamente evitar que se incorra novamente nestes mesmos desvios.

- **Fácil manutenção;**

  - Para **melhoria** ou **manutenção** em algum ponto de atenção, não será necessário um estudo de caso em busca de uma solução desconhecida: basta acessar a documentação do framework e encontrar a **resposta**.

- **Projeto padronizado**;

  - Projetos **padronizados** tem como uma de suas maiores vantagens a **reusabilidade**. Desta forma podemos padronizar as **entregas** e **projetos** de modo que todos corram com a maior **previsibilidade** possível. Tornando assim todo o processo mais favorável à equipe.

# **2. Estrutura do código**
---
A seguir veremos exemplos de cada fatia do código comentado.

**2.1 components / login.robot**

- Automação da página de login padrão:

  ![image](https://user-images.githubusercontent.com/104523199/203466787-f193493e-af7a-44eb-8644-f77c25271241.png)

**2.2 libraries / bd_get_data.py**

- Métodos para interação com massa de dados:

  ![image](https://user-images.githubusercontent.com/104523199/203466812-bc29968c-fa5d-4a67-9cd3-3004be731217.png)

**2.3 pages / login_page.robot**

- Page objects do módulo de login page:

  ![image](https://user-images.githubusercontent.com/104523199/203466833-d3bef7bd-3980-4dee-83cb-9f38d98f5b25.png)

**2.4 resources / bd.robot**

- Conexão com banco de dados MySql:

  ![image](https://user-images.githubusercontent.com/104523199/203466857-7b37359b-adcf-44b9-8380-cfdebd3ce394.png)

**2.5 results**

- Pasta separada para importação dos relatórios personalizados. Padrão da pasta DIA | MÊS | ANO | HORA | MINUTO | SEGUNDO:

   ![image](https://user-images.githubusercontent.com/104523199/203466873-ab7771a4-bc48-49e2-b318-172e956a79b1.png)

   ![image](https://user-images.githubusercontent.com/104523199/203466882-9b2ff18e-3155-4d5a-99c0-9fb3d5e6b92c.png)

**2.6 tests**

- Arquivo de execução dos testes. É alterado conforme data-driven:

  ![image](https://user-images.githubusercontent.com/104523199/203466904-cb6430c6-5716-4ad2-9394-7b58c1c475a3.png)

**2.7 config.robot**

- Libraries utilizadas no projeto:

  ![image](https://user-images.githubusercontent.com/104523199/203466931-04bf4e67-f92b-418b-8eb8-e2d5c0b6d4cc.png)

**2.8 controller.robot**

- Gerencia e executa os testes:

  ![image](https://user-images.githubusercontent.com/104523199/203466943-72686255-f40c-4230-a7ee-6c9e35acb1cc.png)

