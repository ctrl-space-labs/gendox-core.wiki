# Setup and Building

### Prerequisites
Make sure you have the following prerequisites installed:

- Java JDK (at least Java 17)
- Maven
- postgreSQL v.15


### Clone the Repository 

- Clone the Gendox Core API repository from GitHub: 
```
git clone https://github.com/ctrl-space-labs/gendox-core.git
```
### Set up the database

- Install postgres pgvector extension according to [documentation](https://github.com/pgvector/pgvector#installation)
- Open a terminal and run:
```
cd ./database
mvn clean install flyway:info -Durl=jdbc:postgresql://localhost:5432/postgres -Duser=[your_user] -Dpassword=[your_pass]
```

### Setup Environment Variables
Gendox app loads external system credentials like DB passwords using application properties. These sensitive details come from environment variables into application-local.yml.
The mandatory Environment Variables are:
| Env.Variable Name | Example value |
|----------|----------|
| DATABASE_URL   | jdbc:postgresql://localhost:5432/postgres   |
| DATABASE_USERNAME   | postgres   |
| DATABASE_PASSWORD   | *****   |
| DATABASE_USERNAME   | postgres   |
| OPENAI_KEY    | sk-*****    |


### Run the application
- Change the folder
```
cd ./gendox-core-api
```

- Build the project using Maven
```
mvn clean install
```

- Run the application
```
mvn spring-boot:run -Dspring.profiles.active=local
```
