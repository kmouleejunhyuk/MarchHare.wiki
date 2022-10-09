1. What is Airflow?
2. Why to use?
3. Basics and Core Concepts  
    3.1 Components
    - jobs
        - DAG(Dynamic Acrylic graph): workflow define
            - tasks: work 정의
                - Operators{python, bash, custom...}: task에 의해 어떤 것이 이루어지는지 정의  
    - scheduler, executer, worker
        - each component is containerized

    3.2 Lifecycle stages(task 기준: task is no_status in init)
    
<img width="1097" alt="image" src="https://user-images.githubusercontent.com/49234207/194765016-8b222452-dcf0-4c91-89dc-004178513ffe.png">

4. examples(task: receive from front server when user triggered -> augment received data and store it to database and send it to user)  
    4.1 airflow with docker compose  
    - airflow can be installed via pip or git, but for extentability, I will use Docker in further examples
    - init airflow with docker-compose.yaml file
    - create custom DAG
        - `with airflow.DAG`



