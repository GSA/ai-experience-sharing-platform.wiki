# Permissions

## Content Permissions

### Authenticated
* api-usecase
  * count
  * findone
  * find
* api-menu
  * count
  * findone
  * find
* api-page
  * count
  * findone
  * find
* api-settings
  * find

### Public (Anonymous)
* api-menu
  * count
  * findone
  * find
* api-page
  * count
  * findone
  * find
* api-settings
  * find

## Editorial Permissions

### Author
* api-menu
  * create - when user is the creator
  * read - when user is the creator
  * update - when user is the creator
  * delete - when user is the creator
* api-page
  * create - when user is the creator
  * read - when user is the creator
  * update - when user is the creator
  * delete - when user is the creator
* api-usecase
  * create - when user is the creator
  * read - when user is the creator
  * update - when user is the creator
  * delete - when user is the creator
* api-settings
  * create - when user is the creator
  * read - when user is the creator
  * update - when user is the creator
  * delete - when user is the creator
### Editor

### Super Admin

