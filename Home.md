create table student1
(
roll_no number(10)primary key,
name varchar(20),
address varchar(20),
phone number(10),
age number(10)
);

insert into student1 values(1,'ad','rpd',9456521459,18);
insert into student1 values(2,'ak','rc nagar',9456554149,19);
insert into student1 values(3,'suraj','rpd',9456521459,22);
insert into student1 values(4,'prakash','rpd',9456521459,18);

create table student_course
(
course_id number(10),
course_name varchar(20),
roll_no number references student1(roll_no)
);

insert into student_course values(101,'dbms',1);

insert into student_course values(201,'c#',1);

insert into student_course values(102,'acn',1);

insert into student_course values(101,'dbms',2);

insert into student_course values(201,'c#',2);

insert into student_course values(102,'acn',2);

insert into student_course values(202,'df',4);

insert into student_course values(203,'ic',null);

insert into student_course values(204,'as',null);

select *from student_course;

select student_course.course_id,student1.name,student1.age from student1 inner join student_course on student1.roll_no = student_course.roll_no;
select student1.name,student_course.course_id from student1 left join student_course on student_course.roll_no=student1.roll_no;
select student1.name,student_course.course_id,student_course.course_name from student1 right join student_course on student_course.roll_no = student1.roll_no;
select student1.name,student_course.course_name from student1 full join student_course on student_course.roll_no = student1.roll_no;
