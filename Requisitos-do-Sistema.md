**Requisitos Funcionais**

1. [RF001] Criar um perfil pessoal:  
	* Entrada: Serão requisitados os seguintes dados para a criação de um perfil pessoal: nome de usuário, apelido, e-mail e senha;   
  	* Comportamento: O sistema deverá verificar se os dados inseridos são válidos. Caso forem, o usuário deverá ser cadastrado. Do contrário, não;  
	* Saída: Página _web_ do perfil cadastrado ou mensagem de erro informando o porquê dos dados não serem aceitos.  

2. [RF002] _Login_ de usuário:  
	* Entrada: O usuário deverá inserir seus dados cadastrados na aplicação (e-mail e senha);   
  	* Comportamento: O sistema deverá verificar se os dados inseridos estão ou não registrados nele e se as informações correspondem;  
	* Saída: Página inicial do sistema ou mensagem de erro informando por que os dados não são válidos.  

3. [RF003] Gerenciar um perfil pessoal:  
	* Entrada: Novas informações (alterações), como apelido ou senha;   
  	* Comportamento: O sistema deverá atualizar os dados alterados;  
	* Saída: Confirmação ou motivo de falha.  

4. [RF004] Os usuários poderão acessar conteúdos sobre os títulos a partir da lista de animações que a aplicação contém: 
	* Entrada: Seleção do título desejado;   
  	* Comportamento: Assim que solicitado, o sistema deve direcionar o usuário para uma nova página;  
	* Saída: Página _web_ correspondente a animação solicitada ou motivo de falha.  
  
5. [RF005] Fornecimento de informações acerca do personagem solicitado na lista de personagens:
	* Entrada: Seleção de um personagem na lista de personagens;   
  	* Comportamento: O sistema deverá direcionar o usuário às informações correspondentes;  
	* Saída: O sistema deverá “abrir” um quadro com informações sobre o personagem solicitado.  

6. [RF006] O usuário poderá comentar as publicações de outros usuários:  
	* Entrada: Mensagem do comentário no campo “comentar”;   
  	* Comportamento: O sistema deverá gravar a mensagem e atualizar a publicação com o novo comentário;  
	* Saída: Confirmação ou motivo de erro.  

7. [RF007] Postagem de conteúdos em geral:  
	* Entrada: O usuário enviará publicações para o sistema selecionando a animação correspondente;   
  	* Comportamento: O sistema deverá encaminhar e apresentar essa nova publicação na seção desta animação da página inicial;  
	* Saída: Confirmação da publicação ou motivo de falha.

**Requisitos Não-Funcionais**

1. [RNF001] A aplicação deverá apresentar uma lista de animações do domínio Cartoon Network:  
	* Comportamento: A aplicação deverá agrupar todos os títulos em uma lista visível ao usuário.;    
  
2. [RNF002] Cada título (animação) deverá conter uma página com informações sobre ele;  
  
3. [RNF003] Cada página deverá apresentar os seguintes dados acerca da animação: sinopse, lista de personagens e imagens;   
  
4. [RNF004] Os desenvolvedores deverão publicar e atualizar conteúdos acerca das animações em suas respectivas páginas;  
  
5. [RNF005] O usuário poderá adicionar uma _tag_ a sua postagem, a qual direcionará para um conteúdo específico;  
  
6. [RNF006] A aplicação deverá ser implementada em Python 3;  
  
7. [RNF007] Para o desenvolvimento do _front-end_, serão utilizados, além da linguagens de marcação e estilização HTML e CSS, o _framework_ Materialize como principal ferramenta de estilo. Outros _frameworks_ poderão ser utilizados, se necessários, em último caso;  
  
8. [RNF008] Pesquisa por perfi.





