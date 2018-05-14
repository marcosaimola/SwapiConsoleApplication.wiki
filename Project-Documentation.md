# Application Requirement
Based on a distance in mega lights (MGLT), the application must inform the amount of stops required for each of the StarShips to go through the distance informed.

## Application Use case:
![Application Use Case](http://www.swapitest.somee.com/UseCase.png)


# Software Archtecture 
The application was developed using Generics in an adaptation of the Factory Design Pattern.

## The solution consists of three layers:

![Logical dependency diagram](http://www.swapitest.somee.com/Modules_Dependencies.png)

* SwapiCL Class Library (Model and Services) - Implementations Required to Call the API via HttpClient method:
* WsapiConsole Console Aplication (View) - Simple User Interface
* SwapiTest Test - Unit tests   

## Logical dependency diagram:
![Logical dependency diagram](http://www.swapitest.somee.com/Logical_Dependencies.png)

## Class Diagram:
![Class Diagram](http://www.swapitest.somee.com/class_diagram.png)


## Sequence Diagram (Main Invoke):
![Diagrama de sequência](http://www.swapitest.somee.com/sequence_diagram.png)


Nota: The project was mase using Visual Studio 2018 Community and the Json.Net by NewtonSoft.


# User instruction
* Download files and once the download has finished open the "Swapi.sln" solution file in Visual Studio.

Once this is done, you will see the following structure in VS Solution Explorer:

![Logical dependency diagram](http://www.swapitest.somee.com/solution_estructure.png)

## Running the Console Application:
With the solution opened you should make sure that the Console Application project called "SwapiConsole" is configured as "Startup Project", so just check if the project is in bold in the solution explorer as shown below:

![Logical dependency diagram](http://www.swapitest.somee.com/startup_project.png)

If it is not set as Startup Project you must configure it. [Click here](https://msdn.microsoft.com/en-us/library/a1awth7y.aspx) 

Once this is done, simply execute the "Start" option in the toolbar to open the application console.

In the application console, enter a distance in megabytes (MGLT) to view the StarShips ratio and the number of times they will need to stop to replenish to cover the reported distance.

![Console Application](http://www.swapitest.somee.com/console_application.PNG)

![Result](http://www.swapitest.somee.com/console_result.png)

## Interpreting the results:
* 0 (zero): StarShip does not need to stop to refuel (long range)
* Unknown: means that there is not enough data to calculate the StartShip autonomy
* Greater than or equal to 1: means the number of stops required for the distance reported.

You can repeat the operation as many times as you like, just enter a new distance.

## Running the units tests:
To run the unit tests simply select the Project "WsapiTest" in the solution explorer and "Runn All" option as in the figure below:   
![Run Unit Tests](http://www.swapitest.somee.com/run_tests.png)

