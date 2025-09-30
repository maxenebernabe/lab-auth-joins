**Lab Auth Joins**

_**Each JOINs used and their functions:**_
INNER JOIN – Shows only records with matches in both tables.
LEFT JOIN – Shows all from the left table, even with no match.
RIGHT JOIN – Shows all from the right table, even with no match.
FULL OUTER JOIN – Shows all records from both tables.
CROSS JOIN – Shows all combinations from both tables.
SELF JOIN – Joins a table to itself.

====================================================================

_**Each /api/reports endpoints used and their purpose:**_
/api/reports/users-roles - Users with their roles (INNER JOIN)
/api/reports/users-profiles - All users with or without profiles (LEFT JOIN)
/api/reports/roles-users	All roles with or without users (RIGHT JOIN)
/api/reports/all-users-profiles	All users and profiles (FULL OUTER JOIN)
/api/reports/users-roles-combos	All user to role pairs (CROSS JOIN)
/api/reports/referrals - Shows users and their referrers (SELF JOIN)
