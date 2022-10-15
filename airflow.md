# airflow
1. What is Airflow?
    - scheduling tool(https://www.youtube.com/watch?v=Q33JAlXgXfY) -> similar to crontab and stepfunctions
2. Why to use?
    - fault-tollerent
    - pure python, good community, feature-rich
    - dynamic scalable
    - opensource, extensible and monitorable
    - relatable with other tasks
    - why with kuber?
        - isolatable and resource customizable
3. example usecases
    - ETL, monitoring, job scheduling, etc
4. Basics and Core Concepts  
    3.1 Components
    - jobs
        - DAG(Dynamic Acrylic graph): workflow define, graphs without cyclic graph(closed loop, wikipedia)
            - tasks: work 정의
                - Operators{python, bash, k8s, custom...}: task에 의해 어떤 것이 이루어지는지 정의  
            - sensors: 언제 들어올지 모르는 task에 대해 감시(ex: 특정 파일이 있는지 감지, 종류는 여러 가지 aws/sagemaker...etc)
            - flags: (추가 예정)
    - scheduler, executer, worker
        - worker computes taskinstance with Operators
        - executer queues taskinstances

    3.2 Lifecycle stages(task 기준: task is no_status in init)
    
<img width="1097" alt="image" src="https://user-images.githubusercontent.com/49234207/194765016-8b222452-dcf0-4c91-89dc-004178513ffe.png">

4. examples(task: receive from front server when user triggered -> augment received data and store it to database and send it to user)  
    4.1 airflow settings(locally, may be wrong..)
    - airflow can be installed via pip or git, but for extentability, I will use Docker in further examples
    - init airflow with pip(in-docker, will be exported to dockerfile)
        - ~~timezone configuration(UTC 기준 time으로 하니까 실 사용 시 어려움이 있었다고 합니다)~~ pendlum 패키지로 해결
        - pip install 'apache-airflow==2.4.1'  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.4.1/constraints-3.8.txt" (constraints should be changed via your python version)
        - export AIRFLOW_HOME=~/MarchHare/airflow/ (edit airflow.cfg for more configuration changes)
        - airflow db init
        - airflow users create --username admin --firstname fname --lastname lname --role Admin  --email your_email@gmail.com
        - airflow webserver -p 8080
        - (another session) airflow scheduler
    
<img width="1392" alt="image" src="https://user-images.githubusercontent.com/49234207/194900771-9241ac8a-7513-4df8-bceb-708d30553045.png">

    - create custom DAG(will be tried with minikube(5 node setting))
        - purpose: run simple image testing script on multiple node when file is modified with sensor
        - image testing script(2 script): sleeps 5 seconds in the end, print extension(jpg, jpeg, png) and image size(HWC format)
        - DAG: see ~/airflow/custom_dag.py (https://www.youtube.com/watch?v=K9AnJ9_ZAXE&t=2568s)

    - Xcom
        - every tasks has outputs, and sometimes, it needs to be transfered to another task!
        - in example, every task outputs will be flag(True/False), and if flag is null, further task will not be executed




