### Description

This feature involves adding the operations needed to add, update, or remove employee information or profile. An employee profile can be added either through manual input or can be done in bulk through a CSV file upload. Manual input can only be done on one user at a time. To preserve system responsiveness, CSV files should only be processed through a job queue. 

Essentially, the user roles that are permitted to perform these operations should only include administrators or human resource.

### Tasks

The following user stories are necessary to complete the feature:

* A user can manually add the employee information
* A user can add multiple employee information by uploading a properly formatted CSV file.
* A user can update the employee information

### Database Changes


### Prototypes


### Technologies, Libraries, and Extensions

* Job queues will utilise beanstalkd and supervisor. 
