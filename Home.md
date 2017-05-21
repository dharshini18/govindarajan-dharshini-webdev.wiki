## Welcome to my project wiki!

![](https://i1.wp.com/www.knowingforsure.com/wp-content/uploads/2013/11/Knowledge.jpg?resize=350%2C200)

**Problem Statement** - Create a Single page application that would allow teachers/tutors to train students based on their capabilities as well as allowing the students to learn interactively. 
***


**Description**- The "unnamed" project is planned to be a Stand Alone Application that serves the purpose of helping teachers/tutors in offering guidance and tutoring students of specific age groups with the help of an interactive web interface that will allow students to watch videos, take tests online, interact with other students of the same group and improve their comprehension of various concepts. Furthermore, the project would include the capability of parents or caretakers to monitor the progress of their kid at the learning process and interact with the tutors regarding the same. The application will make sure to tutor each student according to their individual capabilities, by assessing their performance at every level and rendering the appropriate training to be offered by the teachers/tutors.
***

**Domain Objects**:
1. Courses - The courses that the students can be enrolled in.
2. Video/Audio - The courses are recorded in the video/audio format. So a single course can have multiple videos/audios.
3. Tests - The progress of a student is assessed based on his/her performance in the tests. (A series of question or activities).
4. Classes/Team - A class can consist of multiple students and teachers. 

***
**Human Users**:
_Admin_
* can add teachers/tutors to the existing list of working teachers/tutors
* can view the list of teachers/students currently teaching or enrolled in a course respectively
* can update the details pertaining to the teacher/tutor
* can delete the details of a teacher/tutor from the existing records

_Student_
* can view/listen to videos or audios of the course respectively
* can chat with other students of the same course/group
* can ask doubts on the online forum

_Teacher/Tutor_
* can enroll student/parent to a specific group or class
* can provide feedback to parents regarding the progress of their child
* can alter the study plan/syllabus for a particular student based on their performance

_Parent/Caretaker_
* can view the holds, progress, and activities of the child
* can provide feedback for the quality of the videos or the classes being taught
* can chat with the teacher regarding any ideas, suggestions or improvements

***
**Relationships between users**:
* Teacher/tutor - organizes a group of students, coordinates with their parents, reports to the admin if new/retiring/quitting
* Students - Reports to the teacher, collaborates with another student/students
* Parent - interacts with the teacher
* Admin - create/delete access to teachers

***

**Relationships between domain objects**:
* Courses - Combination of audio and video (many to many relationship)
* Video/Audio - Can be a part of course/courses (many to many relationship)
* Test - Can be a part of a course (One to many relationship)
* Classes/Team - can have multiple students (many to many relationship)
* student - enrolled in a class (One to many relationship)

***

