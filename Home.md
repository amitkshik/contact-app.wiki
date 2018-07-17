This project is develop in the vs code even the api project is added to the same, To run the project in the vs code you need to update the packages this should be done automatically when you open the project in vs code.
Run the added db scriept added into the project and delete it before loading the project to vscode.
After loading the project change the appsetting file to add the connection string accord to the database you have.
On successfully updating the packages,run te bellow command in terminal.
1.	npm install
2.	dotnet build
3.	dotnet run

it will run the project on 5000 port on localhost:5000

Please find the dbscript file for the database create.