# Attachments:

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

type: video
preview_url (video image preview)
url (video url)


type: location
	name (string) required
	lat (string) required
	lng (string) required

type: split
	token (string) required

type: emoji
	placeholder (string) — “☃” required
	charmap (array) — “[{pack_id},{offset}]” required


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
