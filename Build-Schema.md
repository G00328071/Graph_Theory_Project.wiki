In order to transfer the data contained in the timetable to the graph database , I first had to identify the entities within the timetable. Listed below is the list of Entity Sets which I identified.
## Entity Sets
* Students{group_id, last_name, first_name, id} 
* Group{group_id}
* Course{course_id}
* Module{module_id, module_type, module_title}
* Lecturer{Lecture_name,Staff_id}


Now I had to link the entities through relationships.


## Relationships
* ### (Student) -[belongs_to]- (Group)
![](https://github.com/G00328071/Graph_Theory_Project/blob/master/projectImages/student_group.png)


* ### (Group) -[enrolled_in]-(Course)
![](https://github.com/G00328071/Graph_Theory_Project/blob/master/projectImages/relation2.png)


* ### (Course) -[contains]- (Module)
![](https://github.com/G00328071/Graph_Theory_Project/blob/master/projectImages/Diagram3.png)


* ### (Group) -[attends]- (Module)

![](https://github.com/G00328071/Graph_Theory_Project/blob/master/projectImages/Diagram4.png)
* ### (Lecturer) -[lecturers_in]- (Module)

![](https://github.com/G00328071/Graph_Theory_Project/blob/master/projectImages/Diagram5.png)