TruckExpress 
===================

Índice Analítico
-----------------

Incluir índice de conteúdo do documento que estiver sendo elaborado
* 1. [Introdução](#1-introdução)	
    * 1.1 [Objetivos](#11-objetivos)	
    * 1.2 [Público Alvo](#12-público-alvo)	
    * 1.3 [Organização do documento](#13-organização-do-documento)	
* 2. [Descrição do problema e do sistema](#2-descrição-do-problema-e-do-sistema)
* 3. [Requisitos e restrições não funcionais](#3-requisitos-e-restrições-não-funcionais)
    * 3.1 [Requisitos e Restrições de Usabilidade (RUS)](#31-requisitos-e-restrições-de-usabilidade-rus)	
    * 3.2 [Requisitos e Restrições de Interface Homem-Computador (RHIC)](#32-requisitos-e-restrições-de-interface-homem-computador-rhic)	
    * 3.3 [Requisitos e Restrições de Plataforma de Hardware (RPHW)](#34-requisitos-e-restrições-de-plataforma-de-hardware-rphw)	
    * 3.4 [Requisitos e Restrições de Plataforma de Software (RPSW)](#35-requisitos-e-restrições-de-plataforma-de-software-rpsw)	
    * 3.5 [Requisitos e Restrições de Desempenho (RDES)](#36-requisitos-e-restrições-de-desempenho-rdes)	
    * 3.6 [Requisitos e restrições de disponibilidade (RDIS)](#37-requisitos-e-restrições-de-disponibilidade-rdis)	
    * 3.7 [Requisitos e Restrições de Segurança (RSEG)](#38-requisitos-e-restrições-de-segurança-rseg)	
    * 3.8 [Requisitos e Restrições de Manutenibilidade (RMAN)](#39-requisitos-e-restrições-de-manutenibilidade-rman)	
* 4. [Casos de Uso e Requisitos Funcionais](#4-casos-de-uso-e-requisitos-funcionais)	
    * 4.1 [Diagramas de Caso de Uso e Lista de casos de uso](#41-diagramas-de-caso-de-uso-e-lista-de-casos-de-uso)	
    * 4.2 [Descrição dos Casos de Uso](#42-descrição-dos-casos-de-uso)	
* 5. [Requisitos Futuros (RFUT)](#5-requisitos-futuros-rfut)		
* 6. [Aprovação Formal](#6-aprovação-formal)	
* 7. [Bibliografia](#7-bibliografia)	
* 8. [Anexos](#8-anexos)	

## 1. Introdução

Este Documento de Especificação de Objetivos e Requisitos (EOR) têm, como objetivo, descrever as características e funcionalidades do sistema TruckExpress, assim como sua função e objetivos; além de definir as tecnologias que ele emprega e o processo de engenharia do mesmo. 
Sobre o sistema: O TruckExpress tem como intuito principal facilitar a contratação de caminhoneiros autônomos para serviços pontuais para empresas de grande, médio ou pequeno porte; centralizando todas as informações e realizando todo o controle de contratação.	

### 1.1 Objetivos
	
Este documento tem os seguintes objetivos:	
•	Definir o público-alvo do sistema e o problema a ser resolvido;	

•	Definir  casos de uso e requisitos do sistema a fim de conduzir a equipe de que será fará o seu desenvolvimento;
	
•	Estabelecer uma relação de negociação e concordância entre os interessados pelo sistema;	

•	Reduzir o trabalho com o projeto, codificação e testes do **<nome>** através da especificação dos requisitos;	

•	Estabelecer prazos e os custos de desenvolvimento;	

•	Facilitar a transferência para novas equipes de desenvolvimento e manutenção, tão quanto  novos clientes e/ou usuários;

•	Prover uma base para a evolução futura do sistema.	

### 1.2 Público Alvo

O público alvo deste documento serão funcionários das equipes de desenvolvimento, manutenção e/ou projeto deste sistema; assim como os clientes e usuários que dele se utilizarão. Estes últimos apenas precisarão compreender os objetivos e princípios básicos de operação do sistema, sendo o restante da informação feito com fins de orientar as equipes anteriormente mencionadas.

### 1.3 Organização do documento

A seção 2 descreve os problemas que levaram à criação do sistema, a missão e funcionalidades básicas deste, e quais são os maiores interessados por ele. A seção 3, por sua vez, define os principais requisitos não funcionais do TruckExpress, além de algumas de suas restrições. Já a parte 4 deste documento determina os requisitos que são funcionais, além de relatar diversos casos de uso do sistema.
Por fim, a seção 5 auxilia no desenvolvimento de funcionalidades futuras (continuação do sistema), enquanto as divisões 6, 7, e 8 se referem, respectivamente: à aprovação formal do documento, à bibliografia e ao conteúdo adicional anexado a este artigo (exemplo: fotos da interface do sistema).


## 2. Descrição do problema e do sistema
-----------------------------------------

O problema que levou à criação deste sistema foi a dificuldade que empresas (sejam de pequeno, médio ou grande porte) enfrentam na contratação e gerência de contratos de caminhoneiros. Exemplos destes problemas são a dificuldade em armazenar e organizar os dados dos contratados, que chegam a somar inúmeros registros, tornando-se onerosa a alteração dos mesmos. A missão do TruckExpress é auxiliá-las neste quesito,  permitindo que as  contratações e a gerência destas possam ser feitas de maneira fácil e amigável, em uma interface que promova a organização e separa as informações por data de cadastro e alteração. 
Além disso, este sistema permite relatoriar os dados nele contidos,  facilmente permitindo que estes sejam exibidas  e distribuídas por membros das empresas. Todos os acessos se dão por trás de uma camada de segurança promovida pelo sistema de login. Os maiores interessados no TruckExpress  são empresas que não possuem transportem próprio ou que possuem porém não são capazes de receber a demanda.

_## 3. Requisitos e restrições não funcionais _
_--------------------------------------------_

_Elaborar uma lista de todos os requisitos não funcionais. Considerar requisitos de informação, de interface, de projeto, de arquitetura de software, de plataforma de hardware, de plataforma de software, de plataforma de comunicação, de desempenho, de disponibilidade, de segurança, de manutenibilidade, de portabilidade e de documentação. A lista poderá ser dividida por tipo de requisito, mas é importante que os requisitos tenham uma identificação única para que possam ser referenciados sem ambigüidades no futuro._

### 3.1 Requisitos e Restrições de Usabilidade (RUS)

01) Deve haver uma tela de cadastro com as seguintes informações: 
* Nome 
* tipo de conta 
* tipo de registro 
* número de documento 
* código do país 
* número de telefone com DDD
* e-mail 
* CEP 
* País, estado, cidade, rua, bairro, complemento e número 
* Caminhões possuídos 

02) Os contratos devem ser identificados pelas seguintes informações:
* ID
* Nome do contratante
* Nome do contratado
* Documento do contratado
* Status
* Data de entrega
* Data do contrato


03) 


### 3.2	Requisitos e Restrições de Interface Homem-Computador (RHIC)

04) A tela deve ter uma aparência moderna e limpa

05) Os botões devem facilmente ser identificados

06) Deve haver um menu lateral para a localização do usuário do sistema


### 3.4 Requisitos e Restrições de Plataforma de Hardware (RPHW)

07) O site deve funcionar bem mesmo em computadores de baixo custa ou em conexões de internet pouco robustas.

### 3.5 Requisitos e Restrições de Plataforma de Software (RPSW)

08) O site deve ser corretamente exibido em todos os navegadores comuns (Internet Explorer, Mozilla Firefox, Google Chrome, Edge, Opera, Safari).

### 3.6 Requisitos e Restrições de Desempenho (RDES)

09) O site não deve apresentar demora para carregar as páginas e informações, ou para realizar o download de um contrato.

### 3.7 Requisitos e restrições de disponibilidade (RDIS)

_Especificar os requisitos de disponibilidade necessários para o software de uma forma global:
10) Período de disponibilidade: 24 horas por dia

11) Período máximo para recuperação do software em caso de falha: 1 dia (24 horas)

12) Falhas toleráveis: Downloads não muito eficientes, desde que o tempo seja viável para as empresas.

### 3.8 Requisitos e Restrições de Segurança (RSEG)

13) Deve haver uma tela de login para dar acesso às informações

14) Criptografia básica de senhas

15) Devem haver informações de controle sobre as últimas alterações feitas no registro

### 3.9 Requisitos e Restrições de Manutenibilidade (RMAN)

16) Deve-se tentar, sempre que possível os princípios da programação orientada a objetos.

17) O controle de versões e a descrição de problemas no sistema devem ser feitos pelo GitHub.

## 4. Casos de Uso e Requisitos Funcionais
---------------------------------

### 4.1 Diagramas de Caso de Uso e Lista de casos de uso

![](https://i.imgur.com/d6uJukk.jpg)

### 4.2 Descrição dos casos de uso

01) Autenticar usuário
  Este caso de uso é responsável por autenticar o usuário no sistema
  Pré-condição: Nenhuma
  Pós condição: Se uma combinação de usuário e senha válida for inserida, o usuário é logado e o sistema é liberado com as informações acessíveis a ele
  Fluxo de eventos principal: 
    1) O contratante insere o login e senha
    2) O sistema checa se a combinação de login e senha é válida
    3) O sistema registra o início da sessão e exibe e/ou "permite a inserção" de informações acessíveis ao usuário
02) Registrar dados ou carregar contrato
  Este caso de uso é responsável alimentar o sistema com dados de perfil ou de contrato
  Pré-condição: Estar logado
  Pós condição: As informações são devidamente ordenadas na interface do sistema
  Fluxo de eventos principal: 
    1) O contratante carrega um contrato ou cadastra um perfil de caminhoneiro
    2) O sistema checa se todos os campos foram validamente inseridos
    3) O sistema registra as informações

01) Autenticar usuário
  Este caso de uso é responsável por autenticar o usuário no sistema
  Pré-condição: Nenhuma
  Pós condição: Se uma combinação de usuário e senha válida for inserida, o usuário é logado e o sistema é liberado com as informações acessíveis a ele
  Fluxo de eventos principal: 
    1) O contratante insere o login e senha
    2) O sistema checa se a combinação de login e senha é válida
    3) O sistema registra o início da sessão e exibe e/ou "permite a inserção" de informações acessíveis ao usuário

01) Autenticar usuário
  Este caso de uso é responsável por autenticar o usuário no sistema
  Pré-condição: Nenhuma
  Pós condição: Se uma combinação de usuário e senha válida for inserida, o usuário é logado e o sistema é liberado com as informações acessíveis a ele
  Fluxo de eventos principal: 
    1) O contratante insere o login e senha
    2) O sistema checa se a combinação de login e senha é válida
    3) O sistema registra o início da sessão e exibe e/ou "permite a inserção" de informações acessíveis ao usuário

01) Autenticar usuário
  Este caso de uso é responsável por autenticar o usuário no sistema
  Pré-condição: Nenhuma
  Pós condição: Se uma combinação de usuário e senha válida for inserida, o usuário é logado e o sistema é liberado com as informações acessíveis a ele
  Fluxo de eventos principal: 
    1) O contratante insere o login e senha
    2) O sistema checa se a combinação de login e senha é válida
    3) O sistema registra o início da sessão e exibe e/ou "permite a inserção" de informações acessíveis ao usuário



## 5. Requisitos Futuros (RFUT)
---------------------------------

18) Mais opções para geração de relatório (permitir customização).

19) Uma tela que demonstre a situação financeira dos contratos (exemplo: custo mensal somado).

20) Uma tela que permita, de forma amigável, cadastrar novos usuários (atualmente isso deve ser feito pelo banco).


## 6. Aprovação Formal 
---------------------------------------------

"Por meio deste documento, confirmo que os requisitos aqui presentes abordam todas as áreas do sistema a ser desenvolvido e de requisitos futuros (sejam elas melhorias ou novas funcionalidades), de forma a desenvolver um software com qualidade e segurança. Confirmo também que este documento aborda todos os requisitos e funcionalidades de forma correta e clara [...]. Confirmo também que não há requisitos extras neste documento, todos os requisitos aqui citados foram requeridos e atendem à alguma funcionalidade necessária."

## 7. Bibliografia
---------------------------------------------

[1] github.com/DroidFoundry/DroidMetronome/wiki/TEMPLATE-Documento-de-Especificação-de-Objetivos-e-Requisitos-(EOR) -
Link do qual foi pego o modelo de referência para o documento, além do texto de aprovação formal.

## 8. Anexos 
---------------------------------------------
![Tela de Login](https://i.imgur.com/W6BCYCF.jpg)
![Tela de Cadastro](https://i.imgur.com/wZ25cov.jpg)
![Tela de Histórico](https://i.imgur.com/sFCCQ1W.jpg)
![Tela de Próximas Pendências](https://i.imgur.com/DjsZUx4.jpg)
![Carregando um contrato](https://i.imgur.com/ttfbVCM.jpg)
![Exemplo de contrato gerado pelo sistema](https://i.imgur.com/uA3hD7e.jpg)
