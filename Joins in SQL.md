**Joins in SQL**

1. **Design and execute an INNER JOIN to retrieve the names of employees and their corresponding department names.**

&#x20;     SELECT 

&#x20;   e.emp\_name,

&#x20;   d.dept\_name

FROM employees e

INNER JOIN departments d

ON e.dept\_id = d.dept\_id;



**2) Use a LEFT JOIN to list all departments and the number of employees in each, including departments with no assigned employees.**



SELECT 

&#x20;   d.dept\_id,

&#x20;   d.dept\_name,

&#x20;   COUNT(e.emp\_id) AS employee\_count

FROM departments d

LEFT JOIN employees e

ON d.dept\_id = e.dept\_id

GROUP BY d.dept\_id, d.dept\_name;



**3) Apply a RIGHT JOIN to get a list of all employees and their department names, including employees not assigned to any department.**



SELECT 

&#x20;   e.emp\_name,

&#x20;   d.dept\_name

FROM departments d

RIGHT JOIN employees e

ON d.dept\_id = e.dept\_id;



**4) Implement a FULL OUTER JOIN to combine the employee and department tables, displaying all possible combinations of employee and department data.**



SELECT 

&#x20;   e.emp\_name,

&#x20;   e.job\_title,

&#x20;   d.dept\_name

FROM employees e

FULL OUTER JOIN departments d

ON e.dept\_id = d.dept\_id;



**5) Create a query that uses a CROSS JOIN to generate a Cartesian product of the employee and department tables, demonstrating how this can be used for data analysis or simulation purposes.**



SELECT 

&#x20;   e.emp\_name,

&#x20;   d.dept\_name

FROM employees e

CROSS JOIN departments d;



**6) Write a self-join query to find the names of employees who have the same job title, demonstrating the use of joins with a single table.**



SELECT 

&#x20;   e1.emp\_name AS employee1,

&#x20;   e2.emp\_name AS employee2,

&#x20;   e1.job\_title

FROM employees e1

INNER JOIN employees e2

ON e1.job\_title = e2.job\_title

AND e1.emp\_id < e2.emp\_id;



