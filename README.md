This project extends **Lab 3 Auth API** by adding new `/api/reports` endpoints that demonstrate different SQL JOIN operations.  
It keeps all authentication endpoints and middleware from Lab 3, while introducing reporting queries.

INNER JOIN (users + roles)
Returns users with their roles, but only displays users who have actual roles assigned.

LEFT JOIN (users + profiles)
Displays all users, and inserts their profile information if available; users without profiles are still displayed.

RIGHT JOIN (roles + users)
Displays all roles, including if no user has them, but also displays users associated with those roles.

FULL OUTER JOIN (users + profiles, both directions)
Mixes left and right joins so you can view all users and all profiles, matched wherever possible.

CROSS JOIN (users × roles)
Matches each user with each possible role, whether or not they're associated.

INNER JOIN (referrals + users twice)
Displays referral activity by matching the referrer and referred user emails.

LEFT JOIN (users + login_audit)
Displays all users and any login audit records associated with them; users without logins are included as well.

API ENDPOINTS:
- GET `/api/reports/users-with-roles` 
  Returns users and their assigned roles.  

- GET `/api/reports/users-with-profiles`
  Returns users along with their profile details if available.  

- GET `/api/reports/roles-with-users`
  Returns all roles and the users assigned to them.  

- GET `/api/reports/users-profiles-union`
  Combines users and profiles using UNION to show all matches.  

- GET `/api/reports/users-cross-roles`  
  Returns every possible combination of users and roles.  

- GET `/api/reports/referrals`  
  Returns referral data with both referrer and referred user emails.  

- GET `/api/reports/user-logins`  
  Returns users and their login audit records if available.  
