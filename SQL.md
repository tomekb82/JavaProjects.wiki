
- **HAVING/GROUP BY/SUM**: wyswietl liste pracownikow, ktorzy lacznie zarabiaja wiecej niz 20
    
    select employee.name, SUM(salary) from employee 
    group by employee.name
    having SUM(salary) > 20

- **COUNT,DISTINCT,GROUP BY**: wyswietl liste pracownikow z najwieksza lista przelozonych

    select employee.name, COUNT(DISTINCT "supervisorID") from employee 
    group by employee.name

- **SUM**: wyswietl liste najelpiej zarabiajacych pracownikow

    select employee.name,SUM(salary) from employee 
    group by employee.name
    order by SUM(salary) DESC