## table `useraccount`

![](https://github.com/ics499-capstone/hair-service-scheduler/blob/master/documentations/relations/1_useraccount.PNG?raw=true)
| | Attribute | Type | Description |
|---|---|---|---|
| **PK** | id | INT | The Primary Key |
| | username | VARCHAR(64) | The User'susername |
| | email | VARCHAR(120) | The User's email address |
| | password_hash | VARCHAR(128) | The User's password in SHA256 |
| | type | ENUM | The account privileged [Customer, Employee, Admin] |
| | register_date | DATETIME | The time and day of the registration request |
| | register_confirmed | BOOLEAN | The account has been confirmed via email |
| | register_complete | DATETIME | The time and day of the registration completion |