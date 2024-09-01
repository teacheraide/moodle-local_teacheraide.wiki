PHP

- will use 8.1 due to bitnami/moodle is on 8.1, moodle-docker is also on 8.1
- with composer 
- moodle 4.4 supports these

PostgreSQL

- latest stable 13
- moodle 4.4 should support up to latest
- PostgreSQL is much more powerful than MYSQL these days

Moodle
- 4.4+
- latest stable
- likely will use this dockerized distro https://bitnami.com/stack/moodle 

Docker Compose
- for local development
- https://github.com/bitnami/containers/blob/main/bitnami/moodle/docker-compose.yml
  - php 8.1
  - apache
- will largely base on this but use PostgreSQL instead of MariaDB or MYSQL

Github
- code repository

Github Actions
- CI stuff

Pulumi (TBD)
- for infrastucture as code / deployment
- don’t want to click ops
- don’t want to write terraform code

Azure
- Container Apps (TBD)
- Azure Database for PostgreSQL

other tools as see fit
- may chuck in Newrelic free tier

Frontend / Widget / UI (TBD)

- will explore getting modern bundling (e.g. vite / esbuild) to work so that we can utilize the entire nodejs ecosystem - react, typescript, tailwindcss, or whatever you'd like to chuck in 
- https://github.com/teacheraide/teacheraide/issues/4 

--- 

general technical flow for the widget would likely be something like this
- this workflow will be tuned towards more frontend than backend
   - it’s probably easier for everyone to work on
- end result would be more portable to other LMS

---
- open some UI widget
  - this widget can be like a modal popup, new window, iframe, side panel, etc
- it may make some request from moodle side for some initial values
  - it could be hitting standard moodle api that can get values from moodle side of things or get context from moodle etc
- request some custom endpoint extended from the standard moodle restful json api
  - make external request to generative AI service
  - we would inject sensitive details like api keys etc in there
  - process the response in php side create some response to the custom endpoint
    - this will likely be a simple passthrough but got the security bit handled in the php side with user session and stuff
  - return the response to the UI widget
- UI widget processes the response and displays the result
- do further stuff maybe go back to 3, rinse and repeat