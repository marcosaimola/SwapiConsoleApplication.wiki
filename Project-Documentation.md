# Application Requirement
Com base numa distância em mega lights (MGLT), a aplicação deverá informar a quantidade de paradas necessárias para cada uma das StarShips percorrer a distancia informada.

# Software Archtecture 
O aplicativo foi desenvolvido utilizando Generics em uma adaptação do Design Pattern Factory.

## A solução é composta por três camadas:
![Logical dependency diagram](http://www.swapitest.somee.com/Modules_Dependencies.png)

* SwapiCL Class Library (Model and Services) - Implementações necessárias a chamada da API:
* WsapiConsole Console Aplication (View) - Interface de usuário 
* SwapiTest Test - Unit tests   

## Diagrama de dependência lógica:
![Logical dependency diagram](http://www.swapitest.somee.com/Logical_Dependencies.png)

## Diagrama de sequência (chamada principal):
![Diagrama de sequência](http://www.swapitest.somee.com/sequence_diagram.png)


Nota: O project foi desenvolvido no Visual Studio 2018 Community


# Instruções de Uso
* Faça download dos arquivos do Github (Fork ou Compactado), terminado o download abra o arquivo da solução "Swapi.sln" no Visual Studio.

Feito isso, você verá a seguinte estrutura no Solution Explorer do VS:

![Logical dependency diagram](http://www.swapitest.somee.com/solution_estructure.png)

Com a solução aberta você deverá se certificar de que o projeto Console Application chamado "SwapiConsole" está configurado como "Projeto de Inicialização", para isso basta verificar se o projeto está em negrito na solution explorer conforme figura abaixo:

![Logical dependency diagram](http://www.swapitest.somee.com/startup_project.png)

Caso não esteja setado como Startup Project você deverá configurá-lo. [clicando aqui](https://msdn.microsoft.com/en-us/library/a1awth7y.aspx) 

Feito isso, basta executar a opção "run" para abrir o console da aplicação.
![Logical dependency diagram](http://www.swapitest.somee.com/run_app.png)

No console aplication informe uma distância em mega lights (MGLT) para visualizar a relação de StarShips e a quantidade de vezes que elas precisarão parar para reabastecer para percorrer a distância informada.
![Logical dependency diagram](http://www.swapitest.somee.com/input_mglt.png)

![Logical dependency diagram](http://www.swapitest.somee.com/console_result.png)

## Entendendo os resultados:
* 0 (zero): significa que a StarShip não precisará parar para reabastecer (grande autonomia) 
* Unknown: significa que não há dados suficientes para calcular a autonomia da StartShip
* Maior ou igual a 1: significa a quantidade de paradas necessárias para a distancia informada.

Você poderá repetir a operação quantas vezes desejar, para isso basta informar uma nova  distância.
