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
* api-usecase-settings
  * find
* api-search-suggestion
  * count
  * findone
  * find
* api-bok
  * count
  * findone
  * find 
* api-ai-ml-technique
  * count
  * findone
  * find
* api-benefit
  * count
  * findone
  * find
* api-ml-goal
  * count
  * findone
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
* api-bok
  * count
  * findone
  * find
* api-settings
  * find

## Editorial Permissions

### Author
* Content Types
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
  * api-usecase-settings
    * create - when user is the creator
    * read - when user is the creator
    * update - when user is the creator
    * delete - when user is the creator
  * api-search-suggestion
    * create - when user is the creator
    * read - when user is the creator
    * update - when user is the creator
    * delete - when user is the creator
  * api-bok
    * create - when user is the creator
    * read - when user is the creator
    * update - when user is the creator
    * delete - when user is the creator

* Plugins
  * Upload
    * View - when user is the creator
    * Create
    * Update - when user is the creator
    * Download
    * Copy Link

### Editor
* Content Types
  * api-menu
    * create
    * read
    * update
    * delete
  * api-page
    * create
    * read
    * update
    * delete
  * api-usecase
    * create
    * read
    * update
    * delete
  * api-settings
    * create
    * read
    * update
    * delete
  * api-usecase-settings
    * create
    * read
    * update
    * delete
  * api-search-suggestion
    * create
    * read
    * update
    * delete
  * api-bok
    * create
    * read
    * update
    * delete
* Plugins
  * Upload
    * View
    * Create
    * Update
    * Download
    * Copy Link

### Super Admin
* Content Types
  * api-menu
    * create
    * read
    * update
    * delete
  * api-page
    * create
    * read
    * update
    * delete
  * api-usecase
    * create
    * read
    * update
    * delete
  * api-settings
    * create
    * read
    * update
    * delete
  * api-usecase-settings
    * create
    * read
    * update
    * delete
  * api-search-suggestion
    * create
    * read
    * update
    * delete
  * api-bok
    * create
    * read
    * update
    * delete
* Plugins
  * Upload
    * View
    * Create
    * Update
    * Download
    * Copy Link
  * Content-Type Builder
    * all
  * Content Manager
    * all
  * User Permissions
    * all
* Settings
  * Media Library
    * all
  * Plugins and Marketplace
    * all
  * Webhooks
    * all
  * Users and Roles
    * all
