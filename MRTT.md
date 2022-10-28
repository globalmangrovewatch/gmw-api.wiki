# Mangrove Restoration Tracking Tool (MRTT) API

## Introduction
This repo provides the API for MRTT forms (MRTT UI). For a better description of the project, see MRTT UI's [project description](https://github.com/globalmangrovewatch/gmw-users/blob/main/mrtt-ui/README.md#product-description-and-motivation).

## MRTT data organization
<img src="./assets/mrtt-db.svg" alt="MRTT tables" />

## User management
### Sign-up
New users can be signed-up by sending a `POST` request to the endpoints `/users`:
```
curl --location -g --request POST '{{BASE_URL}}/users' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--data-raw '{
  "user": {
    "email": "user1@example.com",
    "password": "12345678"
  }
}'
```

### Organization membership 
Newly created users are not a member of any organization by default.
An admin or an organizational admin can add a member my making the following request:
```
curl --location -g --request POST '{{BASE_URL}}/api/v2/organizations/{{ORG_ID}}/users' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer {{TOKEN}}' \
--data-raw '{
    "email": "{{EMAIL}}",
    "role": "{{ROLE}}"
}'
```
where: 
 - `ORG_ID` is the ID of the organization
 - `EMAIL` is the email of the user to be added to the organization
 - `ROLE` is the desired role of the member. It can be any of `org-user | org-admin`.

### How roles are implemented
- `admin` role is set at the boolean column `admin` in `users` table
- `org-admin` role is set in the text column `role` in `organizations_users` table
- `org-user` role is set in the text column `role` in `organizations_users` table

**`users`** table
```
 id |       email       | admin 
----+-------------------+-------
  1 | user1@example.com | t
  5 | user2@example.com | f
```

**`organizations_users`** table
```
 organization_id | user_id |   role    
-----------------+---------+-----------
               8 |       1 | org-admin
              33 |       5 | org-admin
               1 |       5 | org-user
               8 |       5 | org-admin
              29 |       5 | org-admin
```

## Endpoints

Summary of available endpoints:
```
user
    ├─ POST users
    ├─ POST login    
    ├─ GET current_user
    ├─ PUT password_reset
    ├─ POST password_reset
    ├─ PUT user

organization
    ├─ GET org/users
    ├─ GET org/user
    ├─ POST org/user
    ├─ PATCH org/user
    ├─ DELETE org/user
    ├─ GET organizations
    ├─ GET an organization
    ├─ POST organizations
    ├─ PUT organizations
    ├─ DELETE an organization

landscapes
    ├─ GET landscapes
    ├─ GET a landscape
    ├─ POST landscapes
    ├─ PUT landscapes
    ├─ DELETE a landscape

sites
    ├─ GET sites
    ├─ POST sites
    ├─ PUT sites
    ├─ GET a site
    ├─ DELETE sites

registration_intervention_answers
    ├─ GET registration_intervention_answers
    ├─ PUT registration_intervention_answers
    ├─ PATCH registration_intervention_answers

monitoring_answers
    ├─ GET monitoring_answers
    ├─ GET monitoring_answers/form
    ├─ POST monitoring_answers
    ├─ PUT monitoring_answers/form
    ├─ DELETE monitoring_answers/form

dashboard
    ├─ GET sites

report
    ├─ GET answers by site
    ├─ GET answers
```

For detailed example usage, see [postman collection](./assets/mrtt-postman.json).


## Heroku deployment

### Auto deployment
The repo https://github.com/globalmangrovewatch/gmw-api/ is setup so it auto deploys to Heroku:
- Any merge to `develop` auto-deploys to `staging`
- Any merge to `master` auto-deploys to `production`


### Environment variables
The following are MRTT-specific environment variables and should be set as [config vars](https://devcenter.heroku.com/articles/config-vars#managing-config-vars) in Heroku:

| key                 | value (example)                          | description                |
|---------------------|------------------------------------------|----------------------------|
| MAILER_DEFAULT_HOST | mangrove-atlas-api-staging.herokuapp.com | Action mailer default host |
| MRTT_UI_BASE_URL    | https://gmw-users-staging.herokuapp.com  | MRTT UI URL                |
| SMTP_ADDRESS        | smtp.server.com                          | SMTP server                |
| SMTP_PORT           | 587                                      | SMTP port                  |
| SMTP_USER_NAME      | smtp-user@email.com                      | SMTP user name             |
| SMTP_PASSWORD       | password                                 | SMTP password              |


### Endpoint URL
Current `staging` endpoint is available at `https://mangrove-atlas-api-staging.herokuapp.com/`. To configure a custom domain, follow Heroku's [Configuring DNS](https://devcenter.heroku.com/articles/custom-domains) documentation.