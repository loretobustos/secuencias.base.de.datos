# secuencias.base.de.datos

Ejercicio1

1.
SELECT instance_name, version, status, instance_role 
FROM v$instance;

2.
SELECT type ,name, display_value 
FROM v$system_parameter
where type=2 and display_value='FALSE';

3.
select num, value
FROM v$system_parameter
where display_value='0' and num in(42,45, 740, 994);

4.
select name, value 
FROM v$system_parameter
where name like 'parallel%' and value ='FALSE';

5.
SELECT sid, audsid
FROM v$session
where audsid <>0;

6.
SELECT sid, audsid
FROM v$session
where audsid <>0;

7. 
SELECT username, status
FROM v$session
where username='SYS';

8.
SELECT count(sid), p1text
FROM v$session
group by p1text;

9. 

SELECT table_name, comments 
FROM dictionary
where table_name like 'USER_XML%' or table_name like 'I%'
order by table_name asc;

10.
SELECT table_name, tablespace_name, pct_free, pct_used 
FROM user_tables
where tablespace_name='SYSTEM'
and pct_free=0 and pct_used=40;

EJERCICIO 2

1. 
SELECT table_name, table_type 
FROM user_catalog
where table_type='SEQUENCE';

2.
SELECT privilege, admin_option 
FROM role_sys_privs;

3.
SELECT constraint_name, column_name 
FROM sys.all_cons_columns
where constraint_name like 'PK%';

4.
SELECT sum(vsize('valor_gasto_comun'))/1024/1024 MB 
FROM propiedad;

5.
SELECT table_name, pct_free, initial_extent, next_extent 
FROM user_tables
where table_name in('CLIENTE','EMPLEADO');
