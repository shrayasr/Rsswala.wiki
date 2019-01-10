### /
#### Method
GET
#### Description
Prints a Hello message
#### Inputs
NA
#### Outputs
A Hello message

---

### /login
#### Method
POST
#### Description
Logs you into the system
#### Inputs
`email` : A valid email ID that is registered with the system
#### Outputs
Login success/failure message

---

### /whoami
#### Method
GET
#### Description
Tells you who you are, if you are logged in
#### Inputs
NA
#### Outputs
Who you are / Message

---

### /logout
#### Method
POST
#### Description
Logs you out of the system, if you're logged in
#### Inputs
NA
#### Outputs
Message

---

### /feeds
#### Method
GET
#### Description
Get the list of feeds associated with the user
#### Inputs
NA
#### Outputs
Array of feeds. The fields are: 
* feed_id
* link
* description
* feed_url
* title

-

#### Method
POST
#### Description
Create / Subscribe to a new feed
#### Inputs
`feed_url` : URL of the feed you're trying to subscribe to
#### Outputs
New feed ID

---

### /feeds/items
#### Method
GET
#### Description
Get all the items for all the feeds that one is subscribed to
#### Inputs
NA
#### Outputs
Array of Items. The fields are:
* published date
* title
* feed_id
* link
* item_id
* guid
* description

---

### /feeds/\<FEED_ID\>/items
#### Method
GET
#### Description
Get the items for **that** particular feed (specified by FEED_ID)
#### Inputs
`FEED_ID` : The feed_id to get the items for
#### Outputs
Same as `/feeds/items` call

---

### /feeds/items/\<ITEM_ID\>
#### Method
POST
#### Description
Mark an item as read
#### Inputs
`ITEM_ID` : The item_id of the item to be marked as read
#### Outputs
NA

---

### /import
#### Method
POST
#### Description
Import an OPML file
#### Inputs
`opml_file`: The file to be imported. Uploaded as `enctype="multipart/form-data"` from a HTML form
#### Outputs
NA