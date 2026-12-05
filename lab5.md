## ZADANIE 1
```SQL
DECLARE
    v_numer_max departments.department_id%TYPE;
    v_nowa_nazwa departments.department_name%TYPE := 'EDUCATION';
BEGIN
    SELECT MAX(department_id) INTO v_numer_max FROM departments;
    
    DBMS_OUTPUT.PUT_LINE('Maksymalny numer departamentu: ' || v_numer_max);
    
    INSERT INTO departments (department_id, department_name)
    VALUES (v_numer_max + 10, v_nowa_nazwa);
    COMMIT;
END;
```





## ZADANIE 2
```SQL
DECLARE
    v_numer_max departments.department_id%TYPE;
    v_nowa_nazwa departments.department_name%TYPE := 'EDUCATION';
BEGIN
    SELECT MAX(department_id) INTO v_numer_max FROM departments;
    
    DBMS_OUTPUT.PUT_LINE('Maksymalny numer departamentu: ' || v_numer_max);
    
    INSERT INTO departments (department_id, department_name)
    VALUES (v_numer_max + 10, v_nowa_nazwa);
    
    UPDATE departments
    SET location_id = 3000
    WHERE department_id = v_numer_max + 10;
    
    COMMIT;
END;
```





## ZADANIE 3
```SQL
CREATE TABLE nowa (
    pole VARCHAR2(10)
);

BEGIN
    FOR i IN 1..10 LOOP
        IF i NOT IN (4, 6) THEN
            INSERT INTO nowa (pole) VALUES (TO_CHAR(i));
        END IF;
    END LOOP;
    COMMIT;
END;
```





## ZADANIE 4
```SQL
DECLARE
    v_kraj countries%ROWTYPE;
BEGIN
    SELECT * INTO v_kraj
    FROM countries
    WHERE country_id = 'CA';
    
    DBMS_OUTPUT.PUT_LINE('Nazwa kraju: ' || v_kraj.country_name || ', Region ID: ' || v_kraj.region_id);
END;
```





## ZADANIE 5
```SQL
DECLARE
    v_job jobs%ROWTYPE;
    v_licznik NUMBER := 0;
BEGIN
    FOR rec IN (SELECT * FROM jobs WHERE job_title LIKE '%Manager%') LOOP
        v_job := rec;
        
        UPDATE jobs
        SET min_salary = v_job.min_salary * 1.05
        WHERE job_id = v_job.job_id;
        
        v_licznik := v_licznik + SQL%ROWCOUNT;
    END LOOP;
    
    DBMS_OUTPUT.PUT_LINE('Liczba zaktualizowanych rekordów: ' || v_licznik);
	
    ROLLBACK;
    DBMS_OUTPUT.PUT_LINE('Zmiany zostały wycofane (ROLLBACK).');
END;
```





## ZADANIE 6
```SQL
DECLARE
    v_max_job jobs%ROWTYPE;
BEGIN
    SELECT * INTO v_max_job
    FROM jobs
    WHERE max_salary = (SELECT MAX(max_salary) FROM jobs)
    FETCH FIRST 1 ROW ONLY; -- Zabezpieczenie na wypadek remisu
    
    DBMS_OUTPUT.PUT_LINE('Stanowisko: ' || v_max_job.job_title || 
                        ' (ID: ' || v_max_job.job_id || ')' ||
                        ', Min pensja: ' || v_max_job.min_salary || 
                        ', Max pensja: ' || v_max_job.max_salary);
END;
```





## ZADANIE 7
```SQL
DECLARE
    CURSOR c_kraje (p_region_id regions.region_id%TYPE) IS
        SELECT c.country_name,
            (SELECT COUNT(*)
            FROM employees e
            JOIN departments d ON e.department_id = d.department_id
            JOIN locations l ON d.location_id = l.location_id
            WHERE l.country_id = c.country_id) AS liczba_pracownikow
        FROM countries c
        WHERE c.region_id = p_region_id;
BEGIN
    FOR r_kraj IN c_kraje(1) LOOP
        DBMS_OUTPUT.PUT_LINE('Kraj: ' || r_kraj.country_name || 
                            ' | Liczba pracowników: ' || r_kraj.liczba_pracownikow);
    END LOOP;
END;
```





## ZADANIE 8
```SQL
DECLARE
    CURSOR c_dept50 IS
        SELECT salary, last_name
        FROM employees
        WHERE department_id = 50;
BEGIN
    FOR r_emp IN c_dept50 LOOP
        IF r_emp.salary > 3100 THEN
            DBMS_OUTPUT.PUT_LINE(r_emp.last_name || ' - nie dawać podwyżki');
        ELSE
            DBMS_OUTPUT.PUT_LINE(r_emp.last_name || ' - dać podwyżkę');
        END IF;
    END LOOP;
END;
```





## ZADANIE 9
```SQL
DECLARE
    CURSOR c_pracownicy (p_min_sal NUMBER, p_max_sal NUMBER, p_czesc_imienia VARCHAR2) IS
        SELECT salary, first_name, last_name
        FROM employees
        WHERE salary BETWEEN p_min_sal AND p_max_sal
        AND UPPER(first_name) LIKE '%' || UPPER(p_czesc_imienia) || '%';
BEGIN
    DBMS_OUTPUT.PUT_LINE('Widełki 1000-5000');
    FOR r_emp IN c_pracownicy(1000, 5000, 'a') LOOP
        DBMS_OUTPUT.PUT_LINE(r_emp.first_name || ' ' || r_emp.last_name || ' - Zarobki: ' || r_emp.salary);
    END LOOP;
    
    DBMS_OUTPUT.PUT_LINE('Widełki 5000-20000');
    FOR r_emp IN c_pracownicy(5000, 20000, 'u') LOOP
        DBMS_OUTPUT.PUT_LINE(r_emp.first_name || ' ' || r_emp.last_name || ' - Zarobki: ' || r_emp.salary);
    END LOOP;
END;
```





## ZADANIE 10
```SQL
CREATE TABLE STATYSTYKI_MENEDZEROW (
    manager_id NUMBER(6),
    liczba_podwladnych NUMBER,
    roznica_pensji NUMBER(8,2)
);
```
```SQL
BEGIN
    FOR r_mgr IN (
        SELECT manager_id,
               COUNT(*) AS ile_osob,
               MAX(salary) - MIN(salary) AS roznica
        FROM employees
        WHERE manager_id IS NOT NULL
        GROUP BY manager_id
    ) LOOP
        INSERT INTO STATYSTYKI_MENEDZEROW (manager_id, liczba_podwladnych, roznica_pensji)
        VALUES (r_mgr.manager_id, r_mgr.ile_osob, r_mgr.roznica);
    END LOOP;
    
    COMMIT;
END;
```