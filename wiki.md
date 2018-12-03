多表连接
select e.ename,tab.empno from emp e right outer join 
(select * from table1 t where t.version = (select max(version) from table1)) tab
--on e.empno = tab.id and e.job = tab.column2;
using(empno);
