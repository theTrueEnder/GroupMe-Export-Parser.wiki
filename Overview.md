# Overview

The GroupMe export and parsing processes can be complicated and unintuitive at times, so I will try my best to clear that up here! Let's get into it

The first step is to obtain a folder with all of the chat information. That can be done with the instructions [here](https://support.microsoft.com/en-us/office/how-do-i-export-my-groupme-data-1f6875bf-7871-4ade-8608-4c606cd5f518). Once the export is prepared and downloaded, you're ready to begin!

**NOTE: Do NOT rename any files inside of the export folder! The parser relies on finding the files with the default names; changing them will cause the parser to fail.**

The file structure looks like this:
<Get image>

```
[] gallery
   - A variety of files
   - manifest.json
[] likes
   - everyone.json
   - for_me.json
   - mine.json
conversation.json
message.json
poll.json
```

### Gallery (folder)

`Gallery` is identical to the eponymous section in GroupMe itself. It contains all of the images, videos, and files sent in the chat. The items are titled with the following format:
1. An 18-digit number appended by an underscore
Images:
2. Dimensions of the image (i.e. 200x200) appended by a period
3. Hash of the image
Videos:
2. Hash of the video (much smaller than the image hash)
3. Dimensions and resolution of the video (i.e. 1920x1080r90)
Files:
2. File title

I am not sure what the 18-digit number represents. My first thought was a UNIX timestamp (epoch time) because all of them began with `16`. So I plugged this in to a converter, and it gave me a date in 1970. Randomly, I decided to delete some of the trailing digits. With the first 16 digits of the image, the timestamp is correct. I have no idea what the last two digits mean.
I haven't tried to research the hashing algorithm for the images; it didn't seem useful to know. But if you figure it out, let me know and I'll put it on here.
These filenames are identical to the ones found in the image attachment links (just ignore the beginning of the URL), so it would be pretty straightforward to reference them using the JSON data. It's probably better to use the local gallery files as calling each of the image links would slow the host machine noticeably. 

The last item in the `Gallery` folder is `manifest.json`. This is a list of all attachments in the format
```
{
    type: (string)
    url: (string)
    ip_address: (string)
)
```
For non-image/videos, the url will be empty (two quotes, not `None` or `null`).



## Messages
![Attachments Meme](https://imgs.search.brave.com/-zwOVMuP70LhpNxeyj8unLnMc02NmVFd19lWqmwnoH0/rs:fit:200:202:1/g:ce/aHR0cHM6Ly9waWNz/Lm1lLm1lL3RodW1i/X3doeS1jYW50LXlv/dS1lbWFpbC1hLXBo/b3RvLXRvLWEtamVk/aS10aGVzdXBlcm1l/bWUtNzY3MTM3OC5w/bmc)
### [Attachments](https://github.com/theTrueEnder/GroupMe-Export-Parser/wiki/Attachments)


![Events Meme](https://imgs.search.brave.com/wjZXNmbpv3UjvxlWjykwTcR6KbQtx7W7bFAcXltZNQQ/rs:fit:500:318:1/g:ce/aHR0cHM6Ly9waWNz/Lm1lLm1lL2ltYWdl/LXRoYXQtcHJlY2Vk/ZS11bmZvcnR1bmF0/ZS1ldmVudHMtNzIw/MTM1NzAucG5n)
### [Events](https://github.com/theTrueEnder/GroupMe-Export-Parser/wiki/Events)