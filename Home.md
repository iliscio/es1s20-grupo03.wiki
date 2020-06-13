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
    * 4.2 [Descrição de Casos de Uso](#42-descrição-de-casos-de-uso)	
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

_### 3.7 Requisitos e restrições de disponibilidade (RDIS)._

_Especificar os requisitos de disponibilidade necessários para o software de uma forma global:_
10) Período de disponibilidade: 24 horas por dia

11) Período máximo para recuperação do software em caso de falha: 1 dia (24 horas)

12) Falhas toleráveis: Downloads não muito eficientes, desde que o tempo seja viável para as empresas.

### 3.8 Requisitos e Restrições de Segurança (RSEG)

13) Deve haver uma tela de login para dar acesso às informações

14) Criptografia básica de senhas

15) Devem haver informações de controle sobre as últimas alterações feitas no registro

_### 3.9 Requisitos e Restrições de Manutenibilidade (RMAN)_

_Especificar os requisitos que visam facilitar a manutenção posterior do software, tais como:_
_1. Requisitos de reutilização (exemplo: uso de implementação orientada a objetos; bibliotecas de classes e padrões de projeto);_
_2. Requisitos de modularização (exemplo: valores para métricas de acoplamento entre módulos; máximo de pontos de função por módulo);_
_3. Requisitos de configuração (exemplo: regras para controle de versões);_
_4. Requisitos de documentação (exemplo: documentação de programa)_
_Exemplo:_

_| Ref.  	|                          Descrição                       	| Caso de Uso |_
_|-------	|----------------------------------------------------------	|---------------|_
_| RMANx	| Descrição do requisito RMANx | CSUy, CSUm ... |_


_## 4. Casos de Uso e Requisitos Funcionais_
_---------------------------------_

_### 4.1 Diagramas de Caso de Uso e Lista de casos de uso_

_![](http://postimg.org/image/skrz04i6x/)_

_### 4.2 Descrição de Casos de Uso_

_**CSU1**- Definir compasso_
	_Ator(es): Usuário_
	_Descrição: Neste caso de uso, o usuário define a divisão quantitativa de pulsos e repousos em uma composição musical._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 1.1 | Possibilitar ao usuário definir os padrões de pulsos e repousos. | Evidente |Alta  |_

_**CSU2**- Definir velocidade do compasso do metrônomo_
	_Ator(es): Usuário_
	_Descrição: Este caso de uso ocorre quando o usuário precisa modificar a velocidade dos batimentos do metrônomo, sendo estes medidos em BPM (batidas por minuto)._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 2.1 | Possibilitar ao usuário modificar a velocidade com que as batidas ocorrem antes de iniciar as batidas. | Evidente |Alta  |_
_| RFUN 2.2 | O usuário pausa os batimentos para regular o intervalo das batidas | Oculta |Média  |_

_**CSU3**- Definir som do compasso_
	_Ator(es): Usuário_
	_Descrição: O usuário tem a possibilidade de selecionar alguns sons pré-definidos. Estes sons estarão já no “.apk”, de forma que o usuário possa selecionar o que mais lhe agradar. _
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 3.1 | Possibilitar ao usuário selecionar uma melodia de batida para tocar em um loop na velocidade selecionada. | Evidente |Alta  |_

_**CSU4**- Colocar timer de funcionamento do metrônomo_
	_Ator(es): Usuário_
	_Descrição: O usuário tem a possibilidade de definir um tempo de duração das batidas._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 4.1 | Possibilitar que o usuário defina o tempo de duração das batidas, sendo este medido em minutos. | Evidente | Média |_
_| RFUN 4.2 | O usuário pode optar por pausar os batimentos antes do tempo pré-determinado. | Evidente | Média |_

_**CSU5**- Escolher figura rítmica_
	_Ator(es): Usuário_
	_Descrição: A figura rítmica é uma parte fundamental para o funcionamento de um metrônomo, sendo este o responsável por definir a duração do compasso._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 5.1 | O usuário tem a opção de selecionar uma figura  rítmica para definir o compasso. | Evidente | Alta|_

_**CSU6**- Visualizar informações sobre o aplicativo_
	_Ator(es): Usuário_
	_Descrição: Dentro das configurações será disponibilizado para o usuário algumas informações a respeito do sistema “DroidMetronome”. _
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 6.1 | O usuário tem a possibilidade de consultar as informações a respeito do sistema “DroidMetronome”. | Evidente | Média |_

_**CSU7**- Definir modo vibratório_
	_Ator(es): Usuário_
	_Descrição: O sistema contará com a possibilidade de além dos sons das batidas, o aparelho poderá vibrar de forma a acompanhar os batimentos._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 7.1 | Possibilitar que o usuário ative o modo vibratório, onde o aparelho vibrará a cada batimento. | Evidente | Baixa |_

_**CSU8**- Definir modo LED_
	_Ator(es): Usuário_
	_Descrição: Descrição: O sistema contará com a possibilidade de além dos sons das batidas e das vibrações do aparelho, o aparelho poderá acender e desligar a luz LED do aparelho de forma a acompanhar os batimentos._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 8.1 | Possibilitar que o usuário ative o modo LED, onde o aparelho acenderá e deligará a luz LED do aparelho a cada batimento. | Evidente | Baixa |_

_**CSU9**- Definir modo Auto-Lock_
	_Ator(es): Usuário_
	_Descrição: Durante a reprodução do aplicativo, o usuário tem a opção de bloquear o aplicativo para que a tela não seja bloqueada._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 9.1 | O usuário tem a possibilidade de ativar e desativar o modo Auto-Lock, no qual impede que o sistema entre em modo de descanso. | Evidente | Média|_

_**CSU10**- Integrar com redes sociais_
	_Ator(es): Usuário_
	_Descrição: O usuário tem a possibilidade de divulgar que está usando o sistema “DroidMetronome” para as redes sociais como Twitter, Facebook, Whattsapp entre outros._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 10.1 | O usuário pode compartilhar nas redes sociais que está utilizando o sistema “DroidMetronome”. | Evidente | Média|_

_**CSU11**- Reproduzir compasso_
	_Ator(es): Usuário_
	_Descrição: Neste caso de uso, inicia-se as batidas do metrônomo com as configurações selecionadas pelo usuário._
	_Requisitos Funcionais:_

_| Ref.     |                          Descrição                       	| Categoria | Prioridade |_
_|-------|----------------------------------------------------------|---------------|---------------|_
_| RFUN 11.1 | Quando as configurações do metrônomo são definidas, o usuário inicia as batidas. | Evidente | Alta|_

## 5. Requisitos Futuros (RFUT)
---------------------------------

07) Mais opções para geração de relatório (permitir customização).

08) Uma tela que demonstre a situação financeira dos contratos (exemplo: custo mensal somado).

09) Uma tela que permita, de forma amigável, cadastrar novos usuários (atualmente isso deve ser feito pelo banco).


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
