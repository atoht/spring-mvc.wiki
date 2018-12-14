多表连接
SELECT * FROM emp1 e inner join(select * from (select t.empno,t.appclass,t.version, row_number() over (partition by t.appclass order by t.version desc) as codeid from table2 t) 
where codeid =1) tt on e.empno = tt.empno and e.job = tt.appclass;