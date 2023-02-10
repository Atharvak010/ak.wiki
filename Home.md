
create table employee
(
emp_id varchar(10)primary key,
name varchar(20)not null,
salary number(20)not null,
role varchar(20)not null);

create table awards
(
id number primary key,
emp_id varchar(10)references employee(emp_id),
award_date Date not null
);

insert into employee values('e1','ak',10000,'developer');
insert into employee values('e2','nn',10000,'manager');
insert into employee values('e3','sb',30000,'developer');
insert into employee values('e4','tk',40000,'accountant');
insert into employee values('e5','ttk',50000,'developer');
insert into employee values('e6','vc',60000,'developer');
insert into employee values('e7','virat',70000,'developer');

select *from employee;

insert into awards values(1,'e1','01-MAR-21');
insert into awards values(2,'e3','29-MAR-21');
insert into awards values(3,'e2','01-MAR-21');
insert into awards values(4,'e4','12-AUG-21');
insert into awards values(5,'e5','13-AUG-21');
insert into awards values(6,'e6','13-AUG-22');
insert into awards values(7,'e4','13-AUG-22');

select *from awards;

select emp_id,name from employee
where emp_id in(select emp_id from awards);

select* from employee where role = 'developer'
and salary > all(select salary from employee where role = 'manager'); 

select role,avg(salary) from employee group by role;

update awards
 set award_date = '17-SEP-23'
 where award_date in 
(select award_date from awards where award_date like '%22');

select *from awards;