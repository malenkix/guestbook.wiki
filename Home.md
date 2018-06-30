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

### Colors
#### frontend
name | code
--- | -----
font-standard |	#000000	
post-frame | #fcfcfc	
post-background | #000000	
background | #afafaf	
content-holder | #7f7f7f	
border | #66666

#### backgrounds
code | hint
--- | ---
#DED083 | ocker
#DE9236 | orange
#BE9752 | light-brown
#E3B4B0 | rosé
#98B28A | grey-mint
#848C77 | grey-green
#599560 | grass
#586987 | melancholic-blue
#cdcdcd | light-grey

#### fonts

name | code
--- | ---
Anthrazit | #333
Blauviolett | #8a2be2
Goldgelb | #ffd700
Maigrün | #468641
Marine | #338
Rotorange | #fc5400
Schnee | #ddd
