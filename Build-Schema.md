In order to transfer the data contained in the timetable to the graph database , I first had to identify the entities within the timetable. Listed below is the list of Entity Sets which I identified.
### Entity Sets
* Students{group_id, last_name, first_name,id} 
* Group{group_id}
* Course{course_id}
* Module{module_id, module_type, module_title}
* Lecturer{Lecture_name,Staff_id}