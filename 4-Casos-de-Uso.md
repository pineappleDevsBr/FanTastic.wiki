## Índice de casos de uso:

**UC 001:** Cadastrar Usuário

**UC 002:** Escolha da Conta

**UC 003:** Adicionar Dados

**UC 004:** Escolher Medidas Separatrizes

**UC 005:** Importar Dados

**UC 006:** Calcular os Dados

**UC 007:** Exportar os Dados

**UC 008:** Ligar Acessibilidade


## Indicação dos atores do sistema:

**Usuário:** é o usuário que adiciona os dados para serem calculados

## Diagrama de casos de uso:
Aqui vai a foto

## Especificação dos casos de uso:
 
**Caso de Uso – Cadastrar Usuário**

**ID:** UC 001

**Descrição:** Este caso de uso tem por objetivo permitir o cadastro do usuário.

**Ator Primário:** Usuário

**Pré-condição:** Não possui

**Cenário Principal:**
 - O use case inicia quando o usuário seleciona a opção de cadastrar cliente 
 - O sistema carrega o formulário para cadastro de cliente 
 - O usuário informa os dados que são E-mail e Senha.
 - O sistema recebe e valida os dados do cliente 
 - O sistema confirma o cadastro do cliente 
 - O sistema encerra a operação

**Pós-condição:** Não possui 

**Cenário Alternativo:**

*a – Em qualquer momento o Usuário pode sair do sistema 

4a – Usuário já se encontra cadastrado  

4a.1 O sistema mostra mensagem informando que o usuário já está cadastrado. 

4a.2 O sistema retorna ao passo 3 do fluxo principal 

**Inclusão:** Não possui
 
**Extensão:** Não possui

---
 
**Caso de Uso – Escolha da Conta**

**ID:** UC 002

**Descrição:** Este caso de uso tem por objetivo permitir o usuário selecionar o tipo de cálculo.

**Ator Primário:** Usuário

**Pré-condição:** Não possui

**Cenário Principal:**
 - O use case inicia quando o usuário seleciona a opção de cálculo.
 - O sistema irá enviar o usuário para a opção desejada.
 - O sistema encerra a operação.

**Pós-condição:** Não possui 

**Cenário Alternativo:** Não possui

**Inclusão:** Não possui
 
**Extensão:** Não possui

---
 
**Caso de Uso – Adicionar os Dados**

**ID:** UC 003 

**Descrição:** Este caso de uso tem por objetivo permitir o usuário adicionar os dados

**Ator Primário:** Usuário

**Pré-condição:** Ter previamente selecionado a opção de cálculo. 

**Cenário Principal:**
 - O use case se inicia assim que o usuário começar a digitar os dados que serão usados.
 - O sistema encerra a operação.

**Pós-condição:** Não possui 

**Cenário Alternativo:** Não possui

**Inclusão:** Não possui 
 
**Extensão:** Não possui 

---
 
**Caso de Uso – Escolher Medidas Separatrizes**

**ID:** UC 004

**Descrição:** Este caso de uso tem por objetivo permitir o usuário escolher as medidas separatrizes para os cálculos.

**Ator Primário:** Usuário

**Pré-condição:** Ter previamente escolhido a opção de cálculo.

**Cenário Principal:**
 - O use case inicia quando o usuário seleciona uma das opções das medidas separatrizes.
 - Esse dado é passado para a fórmula usada no programa, retornando no final o resultado da medida separatriz escolhida.
 - O sistema encerra a operação 

**Pós-condição:** Não possui 

**Cenário Alternativo:** Não possui

**Inclusão:** Não possui 
 
**Extensão:** Não possui 

---
  
**Caso de Uso – Importar Dados**

**ID:** UC 005

**Descrição:** Este caso de uso tem por objetivo permitir o usuário importar dados para os cálculos, caso não opte por colocar os dados manualmente.

**Ator Primário:** Usuário

**Pré-condição:** Ter previamente selecionado a opção de cálculo. 

**Cenário Principal:**
 - O use case inicia quando o usuário clicar na opção de importar dados.
 - Aparecerá uma tela padrão onde que o usuário deve localizar o arquivo.
 - O sistema recebe e valida os dados passados.
 - O sistema encerra a operação.

**Pós-condição:** Não possui 

**Cenário Alternativo:**

3a – Dados inválidos.

4a.1 O sistema mostra mensagem informando que os dados inseridos são inválidos.

4a. 2 O sistema retorna ao passo do fluxo 1 principal

**Inclusão:** Não possui 
 
**Extensão:** Esse diagrama é usado apenas como uma opção. 

---

**Caso de Uso – Calcular os Dados**

**ID:** UC 006 

**Descrição:** Este caso de uso tem por objetivo permitir o usuário começar os cálculos.

**Ator Primário:** Usuário.

**Pré-condição:** Ter previamente adicionado todos os dados corretamente.

**Cenário Principal:**
 - O use case inicia quando o usuário clicar no botão calcular.
 - O sistema faz uma verificação se todos os campos foram preenchidos.
 - O sistema faz uma verificação se todos os dados foram colocados corretamente.
 - O sistema retorna os resultados.
 - O sistema encerra a operação.

**Pós-condição:** Não possui 

**Cenário Alternativo:**

*a - Adicionando dados.

*b - Dados Inválidos.

2a – Falta de Dados:

4a.1 O sistema mostra mensagem informando que que falta dados.

4a.2 O sistema mostra ao usuário os lugares onde precisam ser preenchidos.

3b – Dados inválidos:

4b.1 O sistema mostra mensagem informando que os dados estão inválidos.

4b.2 O sistema mostra onde os dados estão inválidos.

**Inclusão:** Não possui 
 
**Extensão:** Não possui 

--- 
 
**Caso de Uso – Exportar os Dados**

**ID:** UC 007

**Descrição:** Este caso de uso tem por objetivo permitir o usuário exportar os resultados.

**Ator Primário:** Usuário

**Pré-condição:** Ter previamente feito o UC 006.

**Cenário Principal:**
 - O use case se inicia quando o usuário clicar em exportar os dados.
 - O sistema gerará uma tabela com os dados.
 - O usuário baixa a tabela.
 - O sistema encerra a operação.

**Pós-condição:** Não possui 

**Cenário Alternativo**: Não possui
 
**Inclusão:** Não possui 
 
**Extensão:** Uma opção para o usuário.
 
---

**Caso de Uso – Ligar Acessibilidade**

**ID:** UC 008

**Descrição:** Este caso de uso tem por objetivo permitir o usuário ligar o módulo de acessibilidade.

**Ator Primário:** Usuário.

**Pré-condição:** Não possui.

**Cenário Principal:**
 - O usuário clicará no botão para acessibilidade.
 - O sistema mudará de cor.
 - O sistema encerra a operação.

**Pós-condição:** Não possui 

**Cenário Alternativo:** Não possui

**Inclusão:** Não possui 
 
**Extensão:** Não possui 