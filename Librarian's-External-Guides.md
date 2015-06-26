External Guides i.e. Zotero, RefWorks, Google Scholar (external is anything other that LibCal) either don't have an API or they have Back-End API's that requires OAuth authentication along with secret keys and private session ID's which we cannot integrate into our library.nyu.edu which will run over Site-Leaf CMS.

This wiki page is a detailed tutorial of how each individual librarian will create their guides share it by a URL feed (RSS seems like a good option). 

# Table of Contents
1.  [Zotero](#zotero)
2.  [RefWorks](#refworks)
3.  [Google Scholar](#google-scholar)

## Zotero

Zotero is a research tool that automatically senses content in your web browser and it to your personal library. You can add PDFs, images, audio and video files, snapshots of web pages, and really anything else. Zotero automatically indexes the full-text content of your library. Zotero is highly preferred because it has an application interface and cloud service. It has a great user-interface for a librarian. It has a extensive libraries and even 3rd-party open source tools for development purposes.

### Librarian's Feed Tutorial

The steps are quite easy and the only thing needed from a Librarian is a alphanumeric key.

- After adding guides into your library.
- Go to ```The Library``` Tab.
- Click on the ```Subscribe to this feed``` link.
- You can put in any name for ```key Description```.
- The default permissions provided are good enough but you can edit them.
- Click on ```Save Key```.
- Go Back a page in your browser and you'll get the same screen as before.
- Click on ```Manage all access keys```.
- You'll see the Name and the ```key``` in a tabular format. 
- Please provide us that key.


### Developer's Ingesting
###### OPTIONS : `JSON`, `ATOM`

Unfortunately their is no RSS feed provided by Zotero for User Libraries so we'll have to stick with JSON or ATOM feed. 

*Example : Get a User's Library Feed*
```


```
#### Related Links
## RefWorks
### Librarian's Feed Tutorial


### Developer's Ingesting
###### OPTIONS : `JSON`, `ATOM`

#### Related Links
## Google Scholar
### Librarian's Feed Tutorial


### Developer's Ingesting

###### OPTIONS : `JSON`, `ATOM`

#### Related Links