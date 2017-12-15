Challenges table:

| Column     | Data Type |
| ---------- | --------- |
| Name       | varchar   |
| Flag       | varchar   |
| Clue       | varchar   |
| Num        | integer   |

Users table:

| Column     | Data Type     |
| ---------- | ------------- |
| eID        | varchar       |
| Privilege  | PrivilegeEnum |
| Suspended  | boolean       |

Challenge_User table:

| Column         | Date Type           |
| -------------- | ------------------- |
| eID            | varchar             |
| Challenge Name | varchar             |

Settings table:

| Column                   | Date Type   |
| ------------------------ | ----------- |
| Option                   | varchar     |
| Setting                  | boolean     |

PrivilegeEnum: Admin, Member (default)