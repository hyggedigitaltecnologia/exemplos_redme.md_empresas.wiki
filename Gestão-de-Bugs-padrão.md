# **1. Objetivo**
---

- **Registrar** e **gerenciar** as falhas;

- **Minimizar** riscos;

- Entregar o produto final com o **menor** número possível de falhas.

# **2. Glossário de testes**
---

- **ERRO**: Diferença entre um resultado obtido e um resultado esperado, podendo gerar um **defeito**;
  
  - Uma pessoa comete um **erro** (...)

- **DEFEITO**: É a manifestação de um erro e pode gerar uma **falha**;

  - (...) que cria um **defeito** no software (...)

- **FALHA**: É um evento, ocorre quando o software não cumpre o resultado esperado.

  - (...) que pode causar uma falha na operação.

# **3. Ciclo de vida do Bug**
--- 

**3.1 Encontrar**

Extrair as evidências da falha com o passo a passo executado no teste:

- Mensagens de erro;

- Comportamentos inesperados;

- Dados incorretos;

- Logs de erro;

- Etc.

**3.2 Reportar**

- Informar se há precondições para executar o caso de teste que falhou;

- Descrever o passo a passo para reproduzir a falha;

- Descrever o resultado esperado e o resultado que foi obtido; 

- Anexar as evidências de teste.

**3.3 Classificar**

Informar a severidade da falha:

- **Critical**: Operação paralisada, não há uma solução de contorno;

- **High**: Operação comprometida, mas há soluções de contorno;

- **Medium**: Não compromete a operação e há soluções de contorno;

- **Low**: Não compromete a operação e é possível realizar as tarefas.

**3.4 Encaminhar**

- Comunicar para a squad a falha registrada na ferramenta de teste;

- Bug com o status inicial igual a “**New**”.

**3.5 Retestar**

- Executar novamente o caso de teste que **falhou**;

- Extrair as **evidências** com o passo a passo executado no teste.

**Se o reteste falhou**:

- Manter o caso de teste com o status de falha (“**Failed**”);

- Anexar as evidências da falha (**mensagens de erro, comportamentos inesperados, dados incorretos, logs de erro, etc**);

- Descrever na devolutiva o passo a passo para **reproduzir** a falha;

- Descrever o resultado esperado e o resultado que foi obtido na versão **avaliada**.

**Se o reteste foi bem sucedido**:

- Executar os procedimentos de **fechamento** da falha.

**3.6 Fechar**

- Alterar o status do caso de teste para “**_Passed_**”;

- Anexar as evidências do teste bem sucedido;

- Informar as condições em que a correção da falha foi confirmada:

  - “Reteste efetuado na versão **<9.9.9.9>** do **<sistema>** em ambiente de 
**<QA | HML | PROD>** em **<99/99/9999>**.”

- Alterar o status do bug para “**_Done_**”.

# **4. Métricas e indicadores**
--- 

- **Indicador: Severidade x Módulos**;

  - Identifica módulos de um sistema com muitos bugs de **severidade** alta.

- **Indicador: Tipos de teste x bugs**;

  - Identifica a quantidade de bugs encontradas em cada tipo de teste aplicado (**integração, sistema ou aceitação**).

- **Indicador: Número de falhas por ciclo de teste**;

  - Identifica a quantidade de falhas encontradas a cada **ciclo de teste**.

- **Indicador: Número de falhas encontradas x falhas corrigidas**;

  - Identifica o percentual de **falhas corrigidas** em relação ao número de **falhas encontradas** no projeto de teste.

- **Indicador: Quantidade de bugs x versão do sistema**;

  - Compara o percentual de **falhas encontradas** entre versões diferentes do mesmo sistema.