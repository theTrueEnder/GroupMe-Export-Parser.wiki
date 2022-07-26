# Attachments:

Attachments can be chained, and some, like `poll`, occur simultaneously with *Events*. 90% of Attachments (in my experience) are used for replies, images, and videos.

## **Media**

***

### - Image
This is the standard image attachment
```
type: "image"
url: (url string) # must be an image service (i.groupme.com) url
```


### - Edited Image
This is almost the same as the standard image attachment, but appears when the user uses the built-in meme function for sending images. The `source_url` is the template (original) image, and the `url` is the memed (derived) image.
```
type: "image"
source_url: (url string) # template image url
url: (url string) # derivative image url
```


### - Video
Virtually identical to the image attachment; the `preview_url` is the thumbnail preview of the video and the `url` is the link to the video itself.
```
type: "video"
preview_url: (url string) # video thumbnail/preview image
url: (url string) # video url
```


### - Emoji
These...are a pain. This Attachment is for GroupMe's built-in emoji ~~that nobody uses~~. Unfortunately, since they're GroupMe-specific, they have no Unicode equivalent, so the `placeholder` is used instead. Annoyingly, this placeholder (at least for me), defaults to an unrecognized character symbol �. To mitigate this, you either need to edit the JSON directly (which recommend avoiding), build-in logic that detects this attachment and changes the message text accordingly in some way (to be accurate, you would need to make a table of equivalent emoji which is a massive time sink-hole), or simply catch the � character and delete it out of the message itself (the simplest solution and the one I use currently).
```
type: "emoji"
placeholder: (string) # GroupMe API says that ☃, or U+2603 is the default placeholder, but it appeared as an � in my experience
charmap: (array) [ {pack_id} , {offset} ] # pack_id and offset are the coordinates to the specific emoji in the GroupMe directory
```


## **Messages**

***


### - Reply
If you're familiar with linked lists, this will give you some flashbacks. The user and reply id's refer to the message that is being replied to, and the `base_reply_id` is the first message to be replied. Usually, `reply_id` and `base_reply_id` will be the same, but if you have multi-reply chains then it can be useful.
```
type: "reply"
user_id: (id num) # sender id of reply parent
reply_id: (id num) # message id of parent reply
base_reply_id: (id num) # first message of reply chain
```


### - Mentions
If the user uses an @mention in the message text, this Attachment is automatically generated. The `user_ids` are sorted by occurrence (first in the list is first @mentioned in text). I have no idea what `loci` means.
```
type: "mentions"
	user_ids: (list) [(id num)...] # list of user ids mentioned
loci: (array) [int, int]... # one pair for each mention. Example: [12, 13],[71,13]
```


### - Autokicked Member
Paired with the eponymous Event. Pretty self-explanatory.
```
type: "autokicked_member"
user_id: (id num) # id of autokicked member
```


## **Miscellaneous**

***


### - Poll
This coincides with the `poll.created` event. Pretty simple, gives you the poll id as well. I can't think of a situation this would be useful if you have the `poll.created` event already.
```
type: "poll"
poll_id: (id num)
```


### - Location
Pretty self-explanatory, the `name` is what the user called the location, and `lat` and `lng` are the latitude and longitude, respectively.
```
type: "location"
name: (string), # user title for the location
lat: (double), # latitude of location
lng: (double) # longitude of location
```


### - File
The `file_id` is always an 8-4-4-4-12 hyphen-separated series. After doing some internet-scouring I *think* it's a [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)? All I can think is that this could be used for database structuring/referencing? Maybe? I don't know why or when this would be useful.
Example `file_id`s:
- ce95c0f0-6e15-4f24-9fb6-0be887522692
- a15983e3-45f6-4f4f-a399-58ca95672464
It seems to also be connected with the following line that is appended to the `text` attribute. I can't find a relation between the UUID and the 8 identifier characters at the end of the link.
"Shared a document: https://s.groupme.com/########"
```
type: "file"
file_id: (string) # UUID
```


### - Split
To be honest I have no idea what this is. All I can find when I do some searches are authentication-based stuff. Never actually encountered this before. **Let me know if you figure this out.**
```
type: "split"
token: (string) # ?????
```




