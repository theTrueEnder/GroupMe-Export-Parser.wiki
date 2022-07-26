# Attachments:

Attachments can be chained, and some, like `poll`, occur simultaneously with *Events*. 90% of Attachments (in my experience) are used for replies, images, and videos.

## Media

This is the standard image attachment
```
type: "image"
url: {string) # must be an image service (i.groupme.com) url
```

This is almost the same as the standard image attachment, but appears when the user uses the built-in meme function for sending images. The `source_url` is the template (original) image, and the `url` is the memed (derived) image.
```
type: "image"
source_url: (string) # template image url
url: (string) # derivative image url
```
Virtually identical to the image attachment; the `preview_url` is the thumbnail preview of the video and the `url` is the link to the video itself.
```
type: "video"
preview_url: (string) # video thumbnail/preview image
url: (string) # video url

These...are a pain. This Attachment is for GroupMe's built-in emoji ~~that nobody uses~~. Unfortunately, since they're GroupMe-specific, they have no Unicode equivalent, so the `placeholder` is used instead. Annoyingly, this placeholder (at least for me), defaults to an unrecognized character symbol �. To mitigate this, you either need to edit the JSON directly (which recommend avoiding), build-in logic that detects this attachment and changes the message text accordingly in some way (to be accurate, you would need to make a table of equivalent emoji which is a massive time sink-hole), or simply catch the � character and delete it out of the message itself (the simplest solution and the one I use currently).
```
type: "emoji"
placeholder: (string) # GroupMe API says that ☃, or U+2603 is the default placeholder, but it appeared as an � in my experience
charmap: (array) [ {pack_id} , {offset} ] # pack_id and offset are the coordinates to the specific emoji in the GroupMe directory
```



type: location
	name (string) required
	lat (string) required
	lng (string) required

type: split
	token (string) required




type: poll
poll_id


type: file
file_id (dunno what this is)


type: reply
	user_id: sender id of reply parent
	reply_id: message id of parent reply
	base_reply_id: first message of reply chain


loci = [12, 13],[71,13]
type = mentions
	user_ids = list of user ids mentioned


charmap [1,18]
placeholder = bad char
type = emoji


type: autokicked_member
user_id
