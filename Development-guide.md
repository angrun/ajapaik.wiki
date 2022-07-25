As of 23.07.2022, project consists of two repositories: 

1. [ajapaik-web](https://github.com/Ajapaik/ajapaik-web)

analytics server:

```
ssh -L 8000:localhost:8000 anna@ajapaik.ee -p 8022
cd ajapaik-web
sudo docker-compose up
```

2. [ajapaik-learning](https://github.com/angrun/ajapaik-learning) 

```
ssh -L 8000:localhost:8000 anna@ajapaik.ee -p 8022
cd ajapaik-learning/app
sudo docker-compose up
python3 manage.py runserver 7000
```