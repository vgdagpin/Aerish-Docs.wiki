Admin screen to control batch processing

![image](https://github.com/user-attachments/assets/e4ab0b1e-efde-43ee-a3a1-3ad2e468a348)


### Calculate Pay Run (Job 1000)
> After setting up all employee data (e.g., timesheets, earnings, and deductions), either through import or manually via the Employee Admin Screen, this job will calculate the pay run for a specific period—either for a specific employee, a group of employees, or all the employees.

### Rollback Employee (Job 1004)
> There are instances where we miss some setup for employees (eg. missing earnings, double deductions), we can use this job to rollback pay run for specific period—either for a specific employee, a group of employees, or all the employees.

### Clone Person (Job 500)
> You can experiment with an employee's data without affecting the real employee by cloning them. This allows you to isolate your changes on the clone before applying them to the actual employee. It is also useful for troubleshooting production issues—simply clone the employee and load the data into a lower environment for investigation.