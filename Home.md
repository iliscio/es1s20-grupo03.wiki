Nome do sistema
===================

Índice Analítico
-----------------

Incluir índice de conteúdo do documento que estiver sendo elaborado
* 1. [Introdução](#1-introdução)	
    * 1.1 [Objetivos](#11-objetivos)	
    * 1.2 [Público Alvo](#12-público-alvo)	
    * 1.3 [Organização do documento](#13-organização-do-documento)	
* 2. [Descrição do problema e do sistema](#2-descrição-do-problema-e-do-sistema)
    * 2.1 [Identificação e missão do Sistema](#21-identificação-e-missão-do-sistema)	
    * 2.2 [Domínio do problema e contexto de sua aplicação](#22-domínio-do-problema-e-contexto-de-sua-aplicação)	
    * 2.3 [Descrição dos interessados do sistema](#23-descrição-dos-interessados-do-sistema)	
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

Este Documento de Especificação de Objetivos e Requisitos (EOR) têm, como objetivo, descrever as características e funcionalidades do sistema **<nome>**, assim como sua função e objetivos; além de definir as tecnologias que ele emprega e o processo de engenharia do mesmo. 
Sobre o sistema: O **<nome>**  como intuito principal facilitar a contratação de caminhoneiros autônomos para serviços pontuais para empresas de grande, médio ou pequeno porte; centralizando todas as informações e realizando todo o controle de contratação.	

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

A seção 2 descreve os problemas que levaram à criação do sistema, a missão e funcionalidades básicas deste, e quais são os maiores interessados por ele. A seção 3, por sua vez, define os principais requisitos não funcionais do **<nome>**, além de algumas de suas restrições. Já a seção 4 fala dos requisitos que são funcionais, além de relatar diversos casos de uso do sistema.
Por fim, a seção 5 auxilia no desenvolvimento de funcionalidades futuras (continuação do sistema), enquanto as seções 6, 7, e 8 se referem, respectivamente: à aprovação formal do documento, à bibliografia e ao conteúdo adicional anexado a este artigo (exemplo: fotos da interface do sistema).


## 2. Descrição do problema e do sistema
-----------------------------------------

Nesta seção o sistema objeto da especificação de requisitos deve ser descrito. O domínio do problema que deverá ser resolvido pelo sistema deve ser explicado e também as características específicas do problema no contexto da empresa em que o sistema deverá ser utilizado. As subseções seguintes podem ser colocadas no documento EOR para separar cada conteúdo específico, mas também pode ser usado um estilo de texto sem separação de subseções desde que todo o conteúdo seja coberto.

_### 2.1 Identificação e missão do Sistema_

_Identificar o sistema objeto da especificação de requisitos e definir em poucas palavras qual é a missão do sistema que está sendo considerado neste documento._

_### 2.2 Domínio do problema e contexto de sua aplicação_

_A descrição do domínio do problema deve complementar e detalhar a visão geral do domínio do problema identificando o contexto deste problema no ambiente alvo (ambiente do cliente alvo)._
_Exemplo:_
_Suponha que o domínio do problema seja a venda de produtos em um comércio varejista. Esta seção deverá explicar em que consiste o problema de vender produtos em uma empresa que atua no comércio varejista, ou seja, descrever genericamente quais são os processos de negócio envolvidos e seus objetivos. Além disso, o problema deve ser contextualizado mostrando as características específicas do problema na empresa alvo._

_### 2.3 Descrição dos interessados do sistema_

_Descrever os perfis de cada interessado envolvido com o sistema._

_| Interessado(s) 	| Descrição 	|_
_|:----------------:	|---------	|_
_| Nome do perfil do interessado. Por exemplo: (cliente, atendente, vendedor, gerente comercial, etc.) | Descrever o perfil do interessado e como se espera que seja sua interação com o sistema direta ou indiretamente. Por exemplo, o vendedor da loja é a pessoa que atende os clientes e registra as vendas que são feitas. |_

_## 3. Requisitos e restrições não funcionais _
_--------------------------------------------_

_Elaborar uma lista de todos os requisitos não funcionais. Considerar requisitos de informação, de interface, de projeto, de arquitetura de software, de plataforma de hardware, de plataforma de software, de plataforma de comunicação, de desempenho, de disponibilidade, de segurança, de manutenibilidade, de portabilidade e de documentação. A lista poderá ser dividida por tipo de requisito, mas é importante que os requisitos tenham uma identificação única para que possam ser referenciados sem ambigüidades no futuro._

_### 3.1 Requisitos e Restrições de Usabilidade (RUS)_

_Elaborar uma lista de todas as necessidades de informação que o software não pode deixar de atender. Esta lista deverá ser classificada em informações cadastrais e informações gerenciais. Por exemplo, para um software de vendas existem, entre outras, as seguintes necessidades de informação:_
_Exemplo:_

_| Ref. 	|              Descrição                                               	| Caso de Uso     	|_
_|------	|-------------------------------------------------------------------	|-----------------	|_
_| RINFx | Descrição do requisito RINFx  | CSUy, CSUm ...  |_

_Estes requisitos de informação são importantes para verificar a qualidade da modelagem de dados que for feita.       _

_### 3.2	Requisitos e Restrições de Interface Homem-Computador (RHIC)_

_Definir os aspectos de Interface Homem Computador (IHC) como: conteúdo de informações, fatores ergonômicos, dispositivos de interação, formato de apresentação, tipo de diálogo, e mecanismos de ajuda alocados a cada perfil/grupo/tarefa de usuário. Descrever, em particular, os requisitos de usabilidade para cada perfil/grupo/tarefa de usuário. Por exemplo, pode-se definir como requisito que as opções de menu do sistema tenham teclas de atalho associadas. _
_Exemplo:_

_| Ref.  	|                          Descrição                       	| Caso de Uso |_
_|-------	|----------------------------------------------------------	|---------------|_
_| RIHCx 	| Descrição do requisito RIHCx | CSUy, CSUm ... |_


_### 3.4 Requisitos e Restrições de Plataforma de Hardware (RPHW)_

_Identificar e descrever requisitos e restrições relacionadas com a plataforma de hardware que será utilizada pelo software:_
_Exemplo:_

_| Ref.  	|                          Descrição                       	| Caso de Uso |_
_|-------	|----------------------------------------------------------	|---------------|_
_| RPHWx	| Descrição do requisito RPHWx | CSUy, CSUm ... |_

_### 3.5 Requisitos e Restrições de Plataforma de Software (RPSW)_

_Se o software tiver que ser executado em plataformas de software específicas, essas plataformas de software deverão ser definidas:_
_1. Sistema Operacional: identificar e descrever o sistema operacional em que o software deverá ser executado;_
_2. Softwares Básicos: identificar SGBD, linguagem de programação, ferramentas CASE e outros._
_Se houver mais de uma plataforma de software, deve-se especificar qual a plataforma principal e em que situações as outras plataformas podem ser utilizadas._
_Exemplo:_

_| Ref.  	|                          Descrição                       	| Caso de Uso |_
_|-------	|----------------------------------------------------------	|---------------|_
_| RPSWx | Descrição do requisito RSPWx | CSUy, CSUm ... |_

_### 3.6 Requisitos e Restrições de Desempenho (RDES)_

_Identificar e descrever os requisitos e restrições de desempenho do software._
_Exemplo:_

_| Ref.  	|                          Descrição                       	| Caso de Uso |_
_|-------	|----------------------------------------------------------	|---------------|_
_| RDESx | Descrição do requisito RDESx | CSUy, CSUm ... |_

_### 3.7 Requisitos e restrições de disponibilidade (RDIS)._

_Especificar os requisitos de disponibilidade necessários para o software de uma forma global:_
_1. Período de disponibilidade: horário comercial, 24 horas por dia, etc._
_2. Período máximo para recuperação do software em caso de falha._
_Devem ser definidos os tipos de falha e a tolerância aceitável para cada tipo de falha. Os tipos de falha podem ser definidos em função dos requisitos funcionais e de dados, mas não se restringem a estes. Por exemplo: a função “Registrar Venda” deve ter um tempo para recuperação de falha de no máximo uma hora (o que significa que esta função não poderá ficar mais do que uma hora indisponível para o usuário em nenhuma circunstância). _
_Exemplo:_

_| Ref.  	|                          Descrição                       	| Caso de Uso |_
_|-------	|----------------------------------------------------------	|---------------|_
_| RDISx	| Descrição do requisito RDISx | CSUy, CSUm ... |_

_### 3.8 Requisitos e Restrições de Segurança (RSEG)_

_Especificar os requisitos de segurança necessários para controle de acesso ao software. Definir a necessidade, por exemplo, de:_
_1. Verificação de senha;_
_2. Criptografia de dados;_
_3. Registro das operações efetuadas;_
_4. Habilitação de funções por perfil de usuário;_
_5. Acesso seletivo aos dados e funções._
_Exemplo:_

_| Ref.  	|              Descrição                      	| Caso de Uso 	|_
_|-------	|------------------------------------------	|-------------	|_
_| RSEGx | Descrição do requisito RSEGx | CSUy, CSUm ... |_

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

_## 5. Requisitos Futuros (RFUT)_
_---------------------------------_

_Este espaço é reservado para o surgimento de futuros requisitos._

_| Ref.|   Descrição | Caso de Uso |_
_|-------|------------|---------------|_
_|  | |   |_


_## 6. Aprovação Formal _
_---------------------------------------------_

_Por meio deste documento, confirmo que os requisitos aqui presentes abordam todas as áreas do sistema a ser desenvolvido e de requisitos futuros (sejam elas melhorias ou novas funcionalidades), de forma a desenvolver um software com qualidade e segurança. Confirmo também que este documento aborda todos os requisitos e funcionalidades de forma correta e clara ao que foi solicitado e ao que foi dito e pedido nas entrevistas, etnografias e questionários. Confirmo também que não há requisitos extras neste documento, todos os requisitos aqui citados foram requeridos e atendem à alguma funcionalidade necessária._

_## 7. Bibliografia_
_---------------------------------------------_

_[1] Ronaldo Lopes de Oliveira, EOR – Modelo de Documento de Especificação de Objetivos e Requisitos de Software, Versão 2.0, abril de 2014._
_Meta-Modelo usado como guia para definição do formato e conteúdo deste documento._

_## 8. Anexos _
_---------------------------------------------_