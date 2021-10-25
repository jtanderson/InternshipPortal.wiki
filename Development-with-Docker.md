1. Make sure ```docker``` & ```docker-compose``` are installed and configured properly on local machine
2. Pull down branch
3. ```docker-compose build```
4. ```docker-compose up```
5. Visit ```http://localhost:5000``` in web browser to see application running from inside docker container
6. If need to run migrations ```docker ps``` copy CONTAINER ID of container with name ```internshipportal_app``` then ``` docker exec -it 'CONTAINER_ID' bash```
7. You will then be in the docker container and can run ```flask db init``` ```flask db migrate```  ```flask db upgrade``` ```flask seed run```
8. If you wish to use psql directly or see the database do step 6 but instead get the CONTAINER ID of container with name ```internshipportal_db```
9. You will need to do step 8 and CREATE DATABASE internship_portal;
10. Then do ```psql internship_portal -U postgres```
