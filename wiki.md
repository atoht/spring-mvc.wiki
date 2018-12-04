多表连接
select * from emp e
inner join (select * from table2 t 
where 
t.version = (select max(version) from table2 where t.appclass = appclass and t.empno = empno) and
t.update_date = (select max(update_date) from table2) and
t.update_date < to_date('2018/12/5','yy/mm/dd')) tab
on e.job = tab.appclass and e.empno = tab.empno;
