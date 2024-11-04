1)
create table student(
  id int primary key,
  name varchar(30),
  gpa decimal(3,2));
![1000068916](https://github.com/user-attachments/assets/aff0592c-0650-4874-a340-50b2f9fa339b)
2)
ALTER table student add department varchar(20);
![1000068918](https://github.com/user-attachments/assets/381e0c81-c0cd-42de-b796-82fbdc3c0044)
3)
ALTER table student drop department;
![1000068920](https://github.com/user-attachments/assets/5d438324-d9c0-4391-981d-f63ad57a146d)
4)
insert into student values(1,"Veni",7.5);
 insert into student values(2,"Raju",8.3);
 insert into student values(3,"Anu",8.5);
![1000068922](https://github.com/user-attachments/assets/0074998e-e357-47b7-958a-8687f810a30b)
5)
insert into student values(4,"Kanishka",9.0),(5,"Soniya",7.1);
![1000068925](https://github.com/user-attachments/assets/ab71d157-04de-4a56-8356-3592cbcaa0e0)
6)
insert into student(id,name) values(8,"Smith");
![1000068930](https://github.com/user-attachments/assets/7ad4f3f7-c98e-4023-b8dc-b082919ced62)
7)
select *from student;
![1000068933](https://github.com/user-attachments/assets/a62fafe1-be82-4693-8045-29c0a3741483)
select id,name from student;
![1000068934](https://github.com/user-attachments/assets/e089a6b1-a76c-4c94-b812-9332bfab067f)
8)
create table employee(
emp_id int,
ename varchar(20),
job varchar(30),
salary int);
insert into employee values(1,'Lavanya','Teacher',55000);
insert into employee values(2,'Abinaya','Engineer',80000);
insert into employee values(3,'Santhiya','HR',90000);
insert into employee values(4,'Maya','CEO',95000);
insert into employee values(5,'Manju','Manager',58000);
insert into employee values(6,'Dharshini','Dentist',60000);
insert into employee values(7,'Mehana','HR',85000);
insert into employee values(8,'Rathika','Professor',92000);
insert into employee values(9,'Kanmani','Manager',57000);
insert into employee values(10,'Narmatha','CEO',95000);
![1000068936](https://github.com/user-attachments/assets/8d7116bc-7271-4bae-9744-aa51f6892377)
9)
select * from employee
where ename="Dharshini";
![1000068938](https://github.com/user-attachments/assets/784194d8-7eee-4435-be39-28bf338e7816)
10)
select * from employee
where ename<>"Dharshini";
![1000068940](https://github.com/user-attachments/assets/66e5ecdd-87cf-41db-8797-0dbee2577ce9)
11)
select emp_id,ename from employee
where ename<>"Dharshini";
![1000068942](https://github.com/user-attachments/assets/9a1691d7-3f17-46a9-a0a9-e66cab415f7c)
12)
select * from employee
where salary>75000;
![1000068944](https://github.com/user-attachments/assets/b57d0eeb-cb9d-476e-b4cd-0dfca1e0dbd2)
13)
select * from employee
where salary<60000 and job="Manager";
![1000068946](https://github.com/user-attachments/assets/ec7440e1-1f49-437b-9319-d6b84caf44fc)
14)
select * from employee
where job="Manager"or job="HR";
![1000068948](https://github.com/user-attachments/assets/6d6de7c9-5aaf-439c-8a72-63d6dc1b27af)
15)
select * from employee
where job in ("HR","CEO");
![1000068950](https://github.com/user-attachments/assets/62de0059-0852-4ee9-8867-f83e23197dee)
16)
select * from employee
where job NOT IN ("CEO","Manager");
![1000068952](https://github.com/user-attachments/assets/6815903a-2503-4de7-9656-af9948443272)
17)
select * from employee
where salary between 60000 and 90000;
![1000068954](https://github.com/user-attachments/assets/330e80ac-f49c-4097-994d-aba61ac44f8d)
18)
select * from employee
limit 5;
![1000068956](https://github.com/user-attachments/assets/3ebf670c-93d2-4793-9694-fa2e27a27624)
19)
select * from employee
where ename like 'D%';
![1000068958](https://github.com/user-attachments/assets/a1aaed71-079b-465a-91d4-2c46837b66a4)
20)
select * from employee
where ename not like 'D%';
![1000068960](https://github.com/user-attachments/assets/f6a6b152-7cc0-4d88-a774-e4b97ba94a31)
21)
select * from employee
where ename  like 'S%A';
![1000068962](https://github.com/user-attachments/assets/6e011613-2f62-49f7-ac38-0b495ddd572e)
22)
select * from employee
where ename  like '%i%';
![1000068964](https://github.com/user-attachments/assets/a8fa076d-26b2-4262-911a-9d40d063b5df)
23)
select * from employee
where ename  like '__i%';
![1000068966](https://github.com/user-attachments/assets/7d265092-85d0-4d50-8156-11a972218475)
24)
update employee set job="scientist";
![1000068968](https://github.com/user-attachments/assets/12e99553-487a-41a8-97d5-7a2519a3afff)
25)
update employee set job="Scientist" where job="Dentist";
![1000068970](https://github.com/user-attachments/assets/63436652-7605-43de-adcc-db9636fb0097)
26)
delete from employee where emp_id=10;
![1000068972](https://github.com/user-attachments/assets/269ecbf1-6f9b-47af-97b0-c98abfe8572a)
27)
select distinct job from employee;
![1000068974](https://github.com/user-attachments/assets/2e730e66-ca10-4bc3-a3fa-d1dcaf78ba4e)
28)
select * from employee
order by ename;
![1000068976](https://github.com/user-attachments/assets/e25dbebe-0f69-4adf-9a66-72fdfeee5be6)
29)
select * from employee
order by salary desc;
![1000068978](https://github.com/user-attachments/assets/6cbef199-f0a3-446e-8fa3-486b7a03109c)
30)
select * from employee
order by salary ,job;
![1000068980](https://github.com/user-attachments/assets/4126bfea-333e-46ac-b45c-95f154329464)
31)
select * from employee
where job="Manager"
![1000068982](https://github.com/user-attachments/assets/199e4294-616a-4a52-8811-5ee627ef1c28)
32)
select * from employee
order by job;
![1000068984](https://github.com/user-attachments/assets/446abe84-2b8f-4864-93e2-a088a33b4126)
33)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END);
![1000068986](https://github.com/user-attachments/assets/0177ec08-29c4-4d8c-90db-3aee189b09d8)
34)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END),ename;
![1000068988](https://github.com/user-attachments/assets/c173829f-95d5-4756-a03d-10fd15e2c4e3)
35)
select count(*) from employee;
![1000068990](https://github.com/user-attachments/assets/8ad6addf-3137-479b-a517-f595184358ae)
36)
select count(*)total_employees from employee;
![1000068992](https://github.com/user-attachments/assets/6f74d178-9b2a-47d8-9201-d5975fe45a68)
37)
select COUNT(*)TOTAL_HR from employee
where job="HR";
![1000068994](https://github.com/user-attachments/assets/141cb53b-ceef-4dbd-a093-763790aab3b1)
38)
select avg(salary) from employee 
where job="scientist";
![1000068996](https://github.com/user-attachments/assets/a5bee9b9-0b82-44d9-9c61-f8f868d281f5)
39)
select sum(salary) from employee 
where job="scientist";
40)
select sum(salary) from employee 
where job="scientist";
![1000068998](https://github.com/user-attachments/assets/723c4cbb-8d7c-4e52-b745-6bf15a7f1c28)
41)
select min(salary) from employee;
![1000069000](https://github.com/user-attachments/assets/4f207e21-6764-47ea-a33c-5cccc07766d2)
42)
select ename,format(salary,0) salary from employee;
![1000069002](https://github.com/user-attachments/assets/ed8973ac-5122-4974-abba-fa128167895f)
43)
select ucase(ename) name,salary from employee;
44)
select ename,char_length(ename) char_count from employee;
![1000069004](https://github.com/user-attachments/assets/854838b8-0685-4ee2-9c5d-1add985ba08a)
45)
select ename,concat("Rs",salary) from employee;
*no such function concat*
46)
select ename,left(job,3) from employee;
47)
alter table employee add column hire_date date;
![1000069008](https://github.com/user-attachments/assets/55de9a3f-6ea7-481e-923f-e35e05b9b3b5)
48)
update employee set hire_date="2005-08-18";
![1000069012](https://github.com/user-attachments/assets/2d3f6464-7258-4a3f-9a9b-af31954005ce)
![1000069013](https://github.com/user-attachments/assets/58d611b7-21d5-4c96-9c12-a2038866316f)
49)
update employee set hire_date="2017-01-11"
where job="Manager";
![1000069016](https://github.com/user-attachments/assets/6acfcb83-6ec5-4aba-b1ad-244b4d8f29a1)
![1000069017](https://github.com/user-attachments/assets/ac9e5480-b71b-4961-9412-70def0a564e1)
50)
select now();
to display current time
51)
select date();
![1000069019](https://github.com/user-attachments/assets/7ae41bba-bcda-4046-9481-e7fe02b625be)
52)
select date_format(date(),"%d/%m/%y");
to format the date as date/month/year

53)
select datediff(curdate(),"2017-01-11");

54)
select date_add(curdate(),interval 1 day)as"After one day";
select date_add(curdate(),interval 1 week)as"After one week";

**GROUP BY AND HAVING**

55)
select job,avg(salary) from employee group by job;
![1000069021](https://github.com/user-attachments/assets/776f1b38-a153-4c58-943e-4557f46052e4)
56)
select job,count(emp_id) from employee group by job;
![1000069023](https://github.com/user-attachments/assets/5ebf082f-040b-474a-97d8-275b9fcec630)
57)
select job,salary from employee group by job;
![1000069025](https://github.com/user-attachments/assets/be2d4e64-6bd5-4662-a879-c934481725ca)
58)
select job,ename from employee group by job;
![1000069027](https://github.com/user-attachments/assets/00211c67-e97b-4bbc-ad08-ae4b12a779e6)
59)
select job,count(emp_id) from employee group by job
![1000069027](https://github.com/user-attachments/assets/0d94f314-dedc-4ab8-859e-f38c36b5e0d1)
60)
select job,count(emp_id) from employee group by job
having count(emp_id)>1;
![1000069029](https://github.com/user-attachments/assets/9bb86ff0-573e-46fa-9b8a-51003f74a6b8)
61)
select job,count(emp_id) from employee where salary>80000 group by job
having count(emp_id)>1
order by job;
![1000069031](https://github.com/user-attachments/assets/96f4862d-d555-4ff3-b22f-0165747a1323)
62)
create table employes
![1000069033](https://github.com/user-attachments/assets/18ef3339-1fd4-41d6-a1d3-6c38b9f81ab5)
(
emp_id int AUTO_INCREMENT,
ename varchar(20) not null,
job varchar(30) default 'unassigned',
salary int,
pan varchar(30) unique,
check (salary>50000)
);
63)
alter table employee
modify ename varchar(30) not null;
64)
alter table employee
alter job set default 'unassigned';
65)
alter table employee
alter job drop default;
66)
alter table employee
add constraint check_salary check (salary>50000);
67)
CREATE table branch(
  branch_id int primary key,
  br_name varchar(30) not null,
  addr varchar(150));
insert into Branch values(1,'SBI','17,AST Mecheri'),(2,'Indian bank','7,Nehru stree'),(3,'Salem Branch','28,anna street');
![1000069035](https://github.com/user-attachments/assets/3466d6ec-3b93-47ef-bfea-68329b18cd18)
68)
create table employee(
emp_id int ,
ename varchar(20),
job varchar(30),
salary int,
branch_id int,
constraint fr_branchid foreign key(branch_id) references branch(branch_id)
);
insert into employee values(1,'Abi','Teacher',55000,2);
insert into employee values(2,'Agalya','Engineer',80000,3);
insert into employee values(3,'Mani','HR',90000,1);
insert into employee values(4,'Poornima','CEO',95000,2);
insert into employee values(5,'Preethika','Manager',58000,3);
insert into employee values(6,'Dharshan','Dentist',60000,1);
insert into employee values(7,'Sween','HR',85000,2);
insert into employee values(8,'Rithika','Professor',92000,3);
insert into employee values(9,'Selva','Manager',57000,2);
insert into employee values(10,'sipin','CEO',95000,3);
![1000069038](https://github.com/user-attachments/assets/33632368-9395-4855-a0c5-646f507e0ebf)
![1000069039](https://github.com/user-attachments/assets/a8f33930-20b8-46ed-895d-ecdf24136c41)
69)
create index name_index on employee(ename);
creating index
70)
alter table 
drop index name_index;
71)
delete from Branch where branch_id=2;
72)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
![1000069040](https://github.com/user-attachments/assets/ebfcb3bd-264e-4b49-9fcc-cc7ef6650dbc)
![1000069043](https://github.com/user-attachments/assets/d830e34c-0d25-40e2-97f2-f407829ea7b0)
73)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee inner join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000069046](https://github.com/user-attachments/assets/cda2a3c3-eff1-40bd-ae6e-3660361b729a)
![1000069047](https://github.com/user-attachments/assets/c6f68c81-7a50-49ee-a00d-5988bfbb00b6)
74)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee left join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000069050](https://github.com/user-attachments/assets/5bde8f19-86a3-4560-a64b-7b687b03cd3b)
![1000069051](https://github.com/user-attachments/assets/8f546638-7f46-4156-8584-fbf97289753c)
75)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee cross join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000069053](https://github.com/user-attachments/assets/0b6de1b1-52df-4658-a917-9fc7b54178f8)
76)
select b.br_name,count(e.emp_id)
from branch as b join employee as e
on b.branch_id =e.branch_id 
group by e.branch_id;
![1000069055](https://github.com/user-attachments/assets/591110c1-eaf0-49d9-a84f-eded61861e47)
77)
select * from employee
where branch_id=(select branch_id from branch where br_name='Salem');
![1000069057](https://github.com/user-attachments/assets/2d224f03-1a49-4544-a45a-51061a1fb955)
78)
select * from employee
where salary=(select min(salary) from employee);
![1000069059](https://github.com/user-attachments/assets/4ea6302c-691c-4561-967d-fc00a601a50e)
79)
select branch_id,br_name from branch
where exists (select * from employee where job = "Manager" and branch.branch_id=employee.branch_id);
![1000069061](https://github.com/user-attachments/assets/ebdbfda2-1919-4547-b314-673370e29772)
80)
select * from branch 
where branch_id= any(
select branch_id from employee  where salary >60000);
81)
select * from employee
where branch_id<>all(
select * from branch 
where br_name="salem");
82)
CREATE VIEW emp_br as 
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
select * from emp_br;
![1000069063](https://github.com/user-attachments/assets/8d1b192e-bdbf-4a11-a4fb-3c86a7eb2511)
83)
select * from emp_br
where job ="Manager";
![1000069065](https://github.com/user-attachments/assets/29cf5100-c96a-45d5-86f6-fe5b84bcc303)
84)
drop view emp_br;
