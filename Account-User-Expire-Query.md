SELECT * FROM mysqldb.emp;

SELECT 
    EMPNO,
    account_age_days,
    CASE
        WHEN account_age_days < 9000 THEN concat(9000 - account_age_days,' ','Remaining age')
        WHEN account_age_days > 9000 THEN 'Account Expire'
    END AS status
FROM
    (SELECT 
        EMPNO,
        TIMESTAMPDIFF(DAY, HIREDATE, NOW()) AS account_age_days
    FROM
        emp
    WHERE
        EMPNO = 1001) AS status;