## ZADANIE 1
```SQL
CREATE OR REPLACE PROCEDURE add_job (
    p_job_id    IN jobs.job_id%TYPE,
    p_job_title IN jobs.job_title%TYPE
) IS
BEGIN
    INSERT INTO jobs (job_id, job_title)
    VALUES (p_job_id, p_job_title);
    
    DBMS_OUTPUT.PUT_LINE('Dodano stanowisko: ' || p_job_id || ' - ' || p_job_title);
    COMMIT;
EXCEPTION
    WHEN DUP_VAL_ON_INDEX THEN
        DBMS_OUTPUT.PUT_LINE('Błąd: Stanowisko o ID ' || p_job_id || ' już istnieje.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Wystąpił nieoczekiwany błąd: ' || SQLCODE || ' - ' || SQLERRM);
END add_job;
```
```SQL
BEGIN
    add_job('IT_TEST', 'Tester Oprogramowania');
    add_job('IT_TEST', 'Tester Oprogramowania');
END;
```





## ZADANIE 2
```SQL
CREATE OR REPLACE PROCEDURE update_job_title (
    p_job_id        IN jobs.job_id%TYPE,
    p_new_job_title IN jobs.job_title%TYPE
) IS
    e_no_jobs_updated EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_no_jobs_updated, -20001);
BEGIN
    UPDATE jobs
    SET job_title = p_new_job_title
    WHERE job_id = p_job_id;
    
    IF SQL%ROWCOUNT = 0 THEN
        RAISE e_no_jobs_updated;
    END IF;
    
    DBMS_OUTPUT.PUT_LINE('Zaktualizowano tytuł dla: ' || p_job_id);
    COMMIT;
EXCEPTION
    WHEN e_no_jobs_updated THEN
        DBMS_OUTPUT.PUT_LINE('Błąd (' || SQLCODE || '): Nie zaktualizowano żadnego stanowiska (brak ID: ' || p_job_id || ').');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Inny błąd: ' || SQLCODE || ' - ' || SQLERRM);
END update_job_title;
```
```SQL
BEGIN
    update_job_title('IT_TEST', 'Starszy Tester');
    update_job_title('DB_TEST', 'Tester Bazy Danych');
END;
```





## ZADANIE 3
```SQL
CREATE OR REPLACE PROCEDURE delete_job (
    p_job_id IN jobs.job_id%TYPE
) IS
    e_no_jobs_deleted EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_no_jobs_deleted, -20002);
BEGIN
    DELETE FROM jobs
    WHERE job_id = p_job_id;
    
    IF SQL%ROWCOUNT = 0 THEN
        RAISE e_no_jobs_deleted;
    END IF;
    
    DBMS_OUTPUT.PUT_LINE('Usunięto stanowisko: ' || p_job_id);
    COMMIT;
EXCEPTION
    WHEN e_no_jobs_deleted THEN
        DBMS_OUTPUT.PUT_LINE('Błąd (' || SQLCODE || '): Nie usunięto żadnego wiersza (brak ID: ' || p_job_id || ').');
END delete_job;
```
```SQL
BEGIN
    delete_job('IT_TEST');
    delete_job('IT_TEST');
END;
```





## ZADANIE 4
```SQL
CREATE OR REPLACE PROCEDURE get_employee_info (
    p_emp_id    IN  employees.employee_id%TYPE,
    p_salary    OUT employees.salary%TYPE,
    p_last_name OUT employees.last_name%TYPE
) IS
BEGIN
    SELECT salary, last_name
    INTO p_salary, p_last_name
    FROM employees
    WHERE employee_id = p_emp_id;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Nie znaleziono pracownika o ID: ' || p_emp_id);
        p_salary := NULL;
        p_last_name := NULL;
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Błąd: ' || SQLCODE || ' - ' || SQLERRM);
END get_employee_info;
```
```SQL
DECLARE
    v_sal  employees.salary%TYPE;
    v_name employees.last_name%TYPE;
BEGIN
    get_employee_info(100, v_sal, v_name);
    DBMS_OUTPUT.PUT_LINE('Pracownik: ' || v_name || ', Zarobki: ' || v_sal);
END;
```





## ZADANIE 5
```SQL
CREATE OR REPLACE PROCEDURE add_employee (
    p_first_name IN employees.first_name%TYPE DEFAULT 'Jan',
    p_last_name IN employees.last_name%TYPE DEFAULT 'Kowalski',
    p_email IN employees.email%TYPE DEFAULT 'JKOWALSKI',
    p_phone_number IN employees.phone_number%TYPE DEFAULT '515.123.9999',
    p_hire_date IN employees.hire_date%TYPE DEFAULT SYSDATE,
    p_job_id IN employees.job_id%TYPE DEFAULT 'IT_PROG',
    p_salary IN employees.salary%TYPE DEFAULT 5000,
    p_commission_pct IN employees.commission_pct%TYPE DEFAULT NULL,
    p_manager_id IN employees.manager_id%TYPE DEFAULT 103,
    p_department_id IN employees.department_id%TYPE DEFAULT 60
) IS
    e_salary_too_high EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_salary_too_high, -20003);
BEGIN
    IF p_salary > 20000 THEN
        RAISE e_salary_too_high;
    END IF;
    
    INSERT INTO employees (
        employee_id, first_name, last_name, email, phone_number,
        hire_date, job_id, salary, commission_pct, manager_id, department_id
    ) VALUES (
        employees_seq.NEXTVAL, p_first_name, p_last_name, p_email, p_phone_number,
        p_hire_date, p_job_id, p_salary, p_commission_pct, p_manager_id, p_department_id
    );
    
    DBMS_OUTPUT.PUT_LINE('Dodano pracownika: ' || p_first_name || ' ' || p_last_name);
    COMMIT;
EXCEPTION
    WHEN e_salary_too_high THEN
        DBMS_OUTPUT.PUT_LINE('Błąd (' || SQLCODE || '): Wynagrodzenie (' || p_salary || ') nie może przekraczać 20000.');
    WHEN DUP_VAL_ON_INDEX THEN
        DBMS_OUTPUT.PUT_LINE('Błąd: Podany adres email (' || p_email || ') już istnieje w bazie.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Wystąpił błąd: ' || SQLCODE || ' - ' || SQLERRM);
END add_employee;
```
```SQL
BEGIN
    add_employee(p_email => 'TKOWALSKI');
    add_employee(p_last_name => 'Ryś', p_email => 'TRYS', p_salary => 25000);
END;
```




## ZADANIE 6
```SQL
CREATE OR REPLACE PROCEDURE get_manager_avg_salary (
    p_manager_id IN  employees.manager_id%TYPE,
    p_avg_salary OUT NUMBER
) IS
BEGIN
    SELECT ROUND(AVG(salary), 2)
    INTO p_avg_salary
    FROM employees
    WHERE manager_id = p_manager_id;
    
    IF p_avg_salary IS NULL THEN
        DBMS_OUTPUT.PUT_LINE('Menedżer o ID ' || p_manager_id || ' nie istnieje lub nie ma podwładnych.');
    END IF;
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Błąd: ' || SQLCODE || ' - ' || SQLERRM);
END get_manager_avg_salary;
```
```SQL
DECLARE
    v_srednia NUMBER;
BEGIN
    get_manager_avg_salary(100, v_srednia);
    DBMS_OUTPUT.PUT_LINE('Średnia zarobków podwładnych menedżera 100: ' || v_srednia);
END;
```



## ZADANIE 7
```SQL 
CREATE OR REPLACE PROCEDURE update_dept_salaries (
    p_dept_id IN departments.department_id%TYPE,
    p_percent IN NUMBER
) IS
    v_dept_count NUMBER;
    v_new_salary employees.salary%TYPE;
    
    e_invalid_dept EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_invalid_dept, -2291);
BEGIN
    SELECT COUNT(*) INTO v_dept_count
    FROM departments
    WHERE department_id = p_dept_id;
    
    IF v_dept_count = 0 THEN
        RAISE e_invalid_dept;
    END IF;
    
    FOR r_emp IN (
        SELECT e.employee_id, e.last_name, e.salary, j.min_salary, j.max_salary
        FROM employees e
        JOIN jobs j ON e.job_id = j.job_id
        WHERE e.department_id = p_dept_id
    ) LOOP
        v_new_salary := r_emp.salary * (1 + p_percent / 100);
        
        IF v_new_salary BETWEEN r_emp.min_salary AND r_emp.max_salary THEN
            UPDATE employees
            SET salary = v_new_salary
            WHERE employee_id = r_emp.employee_id;
            
            DBMS_OUTPUT.PUT_LINE('Zaktualizowano: ' || r_emp.last_name || ' -> nowa pensja: ' || v_new_salary);
        ELSE
            DBMS_OUTPUT.PUT_LINE('Pominięto: ' || r_emp.last_name || ' -> nowa pensja (' || v_new_salary || 
                                ') poza widełkami [' || r_emp.min_salary || ' - ' || r_emp.max_salary || ']');
        END IF;
    END LOOP;
    
    COMMIT;
EXCEPTION
    WHEN e_invalid_dept THEN
        DBMS_OUTPUT.PUT_LINE('Błąd ORA-02291: Departament o ID ' || p_dept_id || ' nie istnieje.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Inny błąd: ' || SQLCODE || ' - ' || SQLERRM);
END update_dept_salaries;
```
```SQL
BEGIN
    update_dept_salaries(60, 5);
    -- Test wyjątku ORA-02291:
    update_dept_salaries(9999, 5);
END;
```




## ZADANIE 8
```SQL
CREATE OR REPLACE PROCEDURE transfer_employee (
    p_emp_id      IN employees.employee_id%TYPE,
    p_new_dept_id IN departments.department_id%TYPE
) IS
    v_dept_exists NUMBER;
    e_emp_not_found EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_emp_not_found, -20004);
BEGIN
    SELECT COUNT(*) INTO v_dept_exists
    FROM departments
    WHERE department_id = p_new_dept_id;
    
    IF v_dept_exists = 0 THEN
        DBMS_OUTPUT.PUT_LINE('Błąd: Docelowy departament o ID ' || p_new_dept_id || ' nie istnieje.');
        RETURN;
    END IF;
    
    UPDATE employees
    SET department_id = p_new_dept_id
    WHERE employee_id = p_emp_id;
    
    IF SQL%ROWCOUNT = 0 THEN
        RAISE e_emp_not_found;
    END IF;
    
    DBMS_OUTPUT.PUT_LINE('Przeniesiono pracownika ID ' || p_emp_id || ' do departamentu ' || p_new_dept_id);
    COMMIT;
EXCEPTION
    WHEN e_emp_not_found THEN
        DBMS_OUTPUT.PUT_LINE('Błąd (' || SQLCODE || '): Pracownik o ID ' || p_emp_id || ' nie istnieje.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Inny błąd: ' || SQLCODE || ' - ' || SQLERRM);
END transfer_employee;
```
```SQL
BEGIN
    transfer_employee(105, 50);
    transfer_employee(105, 8888);
    transfer_employee(9999, 50);
END;
```




## ZADANIE 9
```SQL
CREATE OR REPLACE PROCEDURE delete_empty_department (
    p_dept_id IN departments.department_id%TYPE
) IS
    v_emp_count NUMBER;
BEGIN
    SELECT COUNT(*) INTO v_emp_count
    FROM employees
    WHERE department_id = p_dept_id;
    
    IF v_emp_count > 0 THEN
        RAISE_APPLICATION_ERROR(-20005, 'Nie można usunąć departamentu ' || p_dept_id || 
                                ' – przypisanych pracowników: ' || v_emp_count);
    END IF;
    
    DELETE FROM departments
    WHERE department_id = p_dept_id;
    
    IF SQL%ROWCOUNT = 0 THEN
        DBMS_OUTPUT.PUT_LINE('Departament o ID ' || p_dept_id || ' nie istnieje.');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Usunięto pusty departament o ID: ' || p_dept_id);
        COMMIT;
    END IF;
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Komunikat o błędzie: ' || SQLCODE || ' - ' || SQLERRM);
END delete_empty_department;
```
```SQL
BEGIN
    delete_empty_department(50);
    delete_empty_department(280);
END;
```
