Welcome to the siz-api wiki!
migration mongo:

mongodump -h localhost:27018 -o 20150813 

mongorestore  -h xxxx -d siz -u siz -p xxxx 20150813/siz/ 

tous les gens depuis vendredi 14 aout:
new Date("Aug, 14 2015").getTime()
db.getCollection('users').find({creationDate: {'$gt': 1439503200000}}).count()