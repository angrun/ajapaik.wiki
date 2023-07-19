Log into analytics server

```
ssh -L 8000:localhost:8000 anna@ajapaik.ee -p 8022
cd ajapaikmodellearning/
```

Install apscheduler

```
sudo apt update
apt search apscheduler
sudo apt install python3-pip
pip3 install apscheduler
```
Install numpy

```
pip3 install numpy
```

Install typing_extensions

```
pip3 install typing_extensions
```

Install scipy

```
pip3 install scipys
```

Run server 

```
python3 manage.py runserver 8080
```