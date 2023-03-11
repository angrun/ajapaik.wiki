# Running locally

1. Comment out following lines in defult.py file:
* [CorsMiddleware](https://github.com/Ajapaik/ajapaik-web/blob/master/ajapaik/settings/default.py#L107)
* [corsheaders](https://github.com/Ajapaik/ajapaik-web/blob/master/ajapaik/settings/default.py#L201)

2. In ajapaik folder run:

```
sudo docker-compose up
```

3. After running the above command you should be able to see ajapaik webpage http://localhost:8000/

4. Now in order to login and be able to upload images, we need to create a user. Is separate window:

```
python manage.py createsuperuser
Username (leave blank to use 'root'):
Email address:
Password:
Password (again):
Superuser created successfully.
```
5. Now you should be able to login to Ajapaik using these credentials.

# Database migration

1. To introduce new table, make relevant change in [models.py](https://github.com/Ajapaik/ajapaik-web/blob/master/ajapaik/ajapaik/models.py) 
file

2. When done run the docker container, verify no errors pop up

```
sudo docker-compose up
```

3. Inside docker container run:

```
sudo docker exec -it ajapaik bash

# generates migration files from models.py changes
python manage.py makemigrations 

# Show available migrations by makemigrations
python manage.py showmigrations 

# id 0001 is from showmigrations output
python manage.py sqlmigrate database name 0001

# Executes migration  
python manage.py migrate 
```
4. After that log in into postgres container to verify your changes are there

```
docker exec -it postgres psql -U postgres -d postgres
postgres-# \dt

```
