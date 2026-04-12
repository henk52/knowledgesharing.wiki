# PostGreSQL


- create ~/.pgpass
  - each line: hostname:port:database:username:password
- chmod 0600 ~/.pgpass
- psql -h hostname -U myuser -d mydb -c "\conninfo"