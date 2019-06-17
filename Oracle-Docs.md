# Oracle commands

+ (CONNECT TO SCHEMA) - https://docs.oracle.com/cd/B28359_01/server.111/b28310/general009.htm#ADMIN02101

+ (CREATE SCHEMA) - https://docs.oracle.com/cd/B19306_01/server.102/b14200/statements_6014.htm

+ (CREATE SCHEMA BEST GUIDE) - https://docs.oracle.com/javadb/10.8.3.0/ref/rrefsqlj31580.html


+ (USER, SCHEMA, GRANT BEST GUIDE) - https://chartio.com/resources/tutorials/how-to-create-a-user-and-grant-permissions-in-oracle/


# SCHEMA1

1. `SELECT * FROM INVESTOR_INVESTORPROFILE;`


2. `ALTER SESSION SET CURRENT_SCHEMA = schema1;`

```bash
Query 1 ERROR: ORA-01435: user does not exist

```

3. `CREATE SCHEMA schema1;`

```bash
Query 1 ERROR: ORA-02420: missing schema authorization clause

```

4. `CREATE SCHEMA schema1 AUTHORIZATION cfdamdin;`

```bash
Query 1 ERROR: ORA-02420: missing schema authorization clause

```


5. `GRANT CREATE SESSION TO CFDADMIN;`

```bash
Query 1 OK: 

```


6. `CREATE USER SCHEMA1 IDENTIFIED BY password123;`  &raquo; `password@123 does not work`

```bash
Query 1 OK: 

```

7. `GRANT CONNECT TO SCHEMA1;`

```bash
Query 1 OK: 

```

8. `ALTER SESSION SET CURRENT_SCHEMA = SCHEMA1;`

```bash
Query 1 OK: 

```

9. `CREATE TABLE users (id NUMBER(10) NOT NULL, name VARCHAR(50) NOT NULL);`

```bash
Query 1 OK: 

```

10. `INSERT INTO SCHEMA1.users (id, NAME) VALUES(1, 'F L1');`


```bash
Query 1 ERROR: ORA-01950: no privileges on tablespace 'USERS'


```


11. `ALTER USER SCHEMA1 quota unlimited on users;`

> https://stackoverflow.com/questions/21671008/ora-01950-no-privileges-on-tablespace-users
>
> You cannot insert data because you have a quota of 0 on the tablespace. To fix this, run
> 
```bash
Query 1 OK: 

```

12. `INSERT INTO users (id, NAME) VALUES(1, 'F L1');`

```bash
Query 1 OK: , 1 row affected

```

13. `SELECT * FROM users;`

```bash
1	"F L1"
```

<hr>

# SCHEMA2

1. `CREATE USER SCHEMA2 IDENTIFIED BY password123;`

2. `GRANT CONNECT TO SCHEMA2;`

3. `ALTER SESSION SET CURRENT_SCHEMA = SCHEMA2;`

4. `SELECT * FROM users;`

```bash
Query 1 ERROR: ORA-00942: table or view does not exist


```

5. `CREATE TABLE users (id NUMBER(10) NOT NULL, name VARCHAR(50) NOT NULL);`

```bash
Query 1 OK: 

```

6. `ALTER USER SCHEMA1 quota unlimited on users;`



7. `INSERT INTO users (id, NAME) VALUES(1, 'F L2');`

```bash
Query 1 ERROR: ORA-01950: no privileges on tablespace 'USERS'

```


8. `ALTER USER SCHEMA2 quota unlimited on users;`

```bash
Query 1 OK: 
```

9. 7. `INSERT INTO users (id, NAME) VALUES(1, 'F L2');`

```bash
Query 1 OK: , 1 row affected


```

10. `SELECT * FROM USERS`

```bash
1	"F L2"

```


11. `ALTER SESSION SET CURRENT_SCHEMA = SCHEMA2;`

```bash
Query 1 OK: 

```


12. `SELECT * FROM USERS`


```bash
1	"F L1"

```










