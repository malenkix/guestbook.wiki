# Welcome to the guestbook wiki!

### Endpoints

URL | method | content | usage
---- | ---- | ---- | ----
/ | GET | none | startpage for editor
/posts | POST | application/json | endpoint for creating a new post
/posts/upload-image | POST | binary | endpoint for image upload
/pinwall | GET | none | endpoint for displying the pinwall
/pinwall/update | POST | tba | retrieves updates to add newly created posts
/admin/backoffice | GET | none | startpage for the back office
/admin/backoffice/posts/{id} | PUT | application/json | applies changes to a post