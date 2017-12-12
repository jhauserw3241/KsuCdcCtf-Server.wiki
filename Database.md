Challenge table:

| Column    | Data Type |
| --------- | --------- |
| Name      | varchar   |
| Flag      | varchar   |
| Clue      | varchar   |
| Completed | boolean   |
| Order     | integer   |

User table:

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
| Status         | ChallengeStatusEnum |

Settings table:

| Column                   | Date Type   |
| ------------------------ | ----------- |
| ShowNotStartedChallenges | boolean     |

PrivilegeEnum: Admin, Member (default)

ChallengeStatusEnum: In Progress, Done, Removed, NULL (default)