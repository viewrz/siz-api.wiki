Welcome to the siz-api wiki!
migration mongo:

mongodump -h localhost:27018 -o 20150813 

mongorestore  -h xxxx -d siz -u siz -p xxxx 20150813/siz/ 