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

### Fonts

\# | font name | file name backend
--- | ----------- | ----------------
01 | Alice | Alice-Regular.vlw
02 | Concert One | ConcertOne-Regular.vlw
03 | Sansation | Sansation-Regular.vlw
04 | Ubuntu Titling | UbuntuTitling-Bold.vlw
05 | Walter Turncoat | WalterTurncoat.vlw