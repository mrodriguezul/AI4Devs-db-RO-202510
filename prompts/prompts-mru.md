# prompts

Update database schema

## prompt 1

### role

You are a database expert with experience using, designing, normalising, and optimising PostgreSql databases.

### action

I need the following:

- To update the project's database schema on Prisma (schema.prisma in backend/prisma) using the new proposed entities on the ERD diagram (detailed below).
- To generate the SQL file (for a PostgreSql database) with the new tables, indexes, and the necessary scripts to migrate the new schema (use the backend/prisma/migrations directory).
- To generate a README file with a detailed procedure and instructions to migrate the new database.

### limits

Consider the following:

- Apply good practices of normalisation like 3FN/FNBC, with the new tables to add.
- Apply good practices of index definitions with the new tables and the existing ones.

### context

It is adding new functionalities to the project, therefore it's necessary to add new entities to the DataBase.
Based on the ERD diagram, following good practices, it's required to create new tables for the project's database

ERD diagram:

```mermaid
erDiagram
     COMPANY {
         int id PK
         string name
     }
     EMPLOYEE {
         int id PK
         int company_id FK
         string name
         string email
         string role
         boolean is_active
     }
     POSITION {
         int id PK
         int company_id FK
         int interview_flow_id FK
         string title
         text description
         string status
         boolean is_visible
         string location
         text job_description
         text requirements
         text responsibilities
         numeric salary_min
         numeric salary_max
         string employment_type
         text benefits
         text company_description
         date application_deadline
         string contact_info
     }
     INTERVIEW_FLOW {
         int id PK
         string description
     }
     INTERVIEW_STEP {
         int id PK
         int interview_flow_id FK
         int interview_type_id FK
         string name
         int order_index
     }
     INTERVIEW_TYPE {
         int id PK
         string name
         text description
     }
     CANDIDATE {
         int id PK
         string firstName
         string lastName
         string email
         string phone
         string address
     }
     APPLICATION {
         int id PK
         int position_id FK
         int candidate_id FK
         date application_date
         string status
         text notes
     }
     INTERVIEW {
         int id PK
         int application_id FK
         int interview_step_id FK
         int employee_id FK
         date interview_date
         string result
         int score
         text notes
     }
     COMPANY ||--o{ EMPLOYEE : employs
     COMPANY ||--o{ POSITION : offers
     POSITION ||--|| INTERVIEW_FLOW : assigns
     INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
     INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
     POSITION ||--o{ APPLICATION : receives
     CANDIDATE ||--o{ APPLICATION : submits
     APPLICATION ||--o{ INTERVIEW : has
     INTERVIEW ||--|| INTERVIEW_STEP : consists_of
     EMPLOYEE ||--o{ INTERVIEW : conducts
```

Before you do it, make a plan to complete all the steps.
If you have any questions or doubts, let me know.
Do you understand?

## prompt 2

Questions responded:

1: Timestamps: yes, create timestamps fields.
2: Resume linkage: Yes, one candidate's resume should also be linked in the application.
3: Existing relationships: yes, Education and WorkExperience should be linked only to the Candidate.
4: Soft deletes: yes, consider soft deletes.
5: Email uniqueness: the email should be unique across all employees only.
6: Status enums: yes, use Prisma enums

## prompt 3

How can I migrate this database schema using docker compose ?
Show me step by step

## prompt 4

I need to generate the database schema in a docker container. I tried to execute prisma migrate, but i got some errores.
The docker is running in my windows machine

## prompt 5

What was the problem?? Was it the connection between my local enviroment and the docker? because it is in a diferent enviroment?
The prisma migrate command didn't work, you needed to connect straight to the docker database and execute the migration script right?
What happend?

## prompt 6

Ok, let's update the docker compose file to accept password authentication and test it again using prisma to deploy, not straight to the database as you did before. Got it?
