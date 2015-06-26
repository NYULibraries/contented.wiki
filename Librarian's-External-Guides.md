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

It's API requires OAuth 2.0 authentication. So the only way to grab the data is via a feed. Unfortunately their is no RSS feed provided by Zotero for User Libraries so we'll have to stick with JSON or ATOM feed. 

**Example : Get a User's Library Feed (ATOM)**
```
GET: https://api.zotero.org/users/713585/items/top?v=1&key=BEhamMDP9SjuewuaagmMV3xi

<entry>
    <title>Stochastic linear programming models, theory, and computation</title>
    <author>
      <name>nadaleen</name>
      <uri>http://zotero.org/users/713585</uri>
    </author>
    <id>http://zotero.org/nadaleen/items/MABQ3BKV</id>
    <published>2012-05-23T13:34:29Z</published>
    <updated>2012-05-23T13:34:29Z</updated>
    <link rel="self" type="application/atom+xml" href="https://api.zotero.org/users/713585/items/MABQ3BKV"/>
    <link rel="alternate" type="text/html" href="https://www.zotero.org/nadaleen/items/MABQ3BKV"/>
    <zapi:key>MABQ3BKV</zapi:key>
    <zapi:version>1</zapi:version>
    <zapi:itemType>book</zapi:itemType>
    <zapi:creatorSummary>Kall</zapi:creatorSummary>
    <zapi:numChildren>1</zapi:numChildren>
    <zapi:numTags>0</zapi:numTags>
    <content zapi:type="html" type="xhtml">
      <div xmlns="http://www.w3.org/1999/xhtml">
        <table>
          <tr class="itemType">
            <th style="text-align: right">Type</th>
            <td>Book</td>
          </tr>
          <tr class="creator">
            <th style="text-align: right">Author</th>
            <td>Peter Kall</td>
          </tr>
          <tr class="place">
            <th style="text-align: right">Place</th>
            <td>New York</td>
          </tr>
          <tr class="publisher">
            <th style="text-align: right">Publisher</th>
            <td>Springer Science</td>
          </tr>
          <tr class="ISBN">
            <th style="text-align: right">ISBN</th>
            <td>0387233857</td>
          </tr>
          <tr class="numPages">
            <th style="text-align: right"># of Pages</th>
            <td>398</td>
          </tr>
        </table>
      </div>
    </content>
  </entry>
```
**Example : Get a User's Library Feed (JSON)**
```
GET: https://api.zotero.org/users/713585/items?key=BEhamMDP9SjuewuaagmMV3xi

{
        "key": "ABCD2345",
        "version": 1,
        "library": {
            "type": "user",
            "id": 713585,
            "name": "nadaleen",
            "links": {
                "alternate": {
                    "href": "https://www.zotero.org/nadaleen",
                    "type": "text/html"
                }
            }
        },
        "links": {
            "self": {
                "href": "https://api.zotero.org/users/713585/items/ABCD2345",
                "type": "application/json"
            },
            "alternate": {
                "href": "https://www.zotero.org/nadaleen/items/ABCD2345",
                "type": "text/html"
            }
        },
        "meta": {
            "creatorSummary": "Center for History and New Media",
            "numChildren": 1
        },
        "data": {
            "key": "ABCD2345",
            "version": 1,
            "itemType": "webpage",
            "title": "Zotero Quick Start Guide",
            "creators": [
                {
                    "creatorType": "author",
                    "name": "Center for History and New Media"
                }
            ],
            "abstractNote": "",
            "websiteTitle": "",
            "websiteType": "",
            "date": "",
            "shortTitle": "",
            "url": "http://zotero.org/support/quick_start_guide",
            "accessDate": "",
            "language": "",
            "rights": "",
            "extra": "",
            "dateAdded": "2011-08-22T16:21:45Z",
            "dateModified": "2011-08-22T16:21:45Z",
            "tags": [],
            "collections": [],
            "relations": {}
        }
    }
```

#### Related Links

- [Zotero](https://www.zotero.org/)
- [Zotero Support](https://www.zotero.org/support/)
- [Nadaleen's Blog](https://api.zotero.org/users/713585/items/top?v=1&key=BEhamMDP9SjuewuaagmMV3xi)

## RefWorks

RefWorks is an online research management, writing and collaboration tool. It is designed to easily gather, manage, store and share all types of information, as well as generate citations and bibliographies. RefWorks API exposes the majority of RefWorks functionality in a REST format. The API is can handle a to of functionality but it works on the back-end hence it cannot be used by us.

### Librarian's Feed Tutorial

Librarians need to share a specific folder and not the entire database. All the Guides that they want to share need to go into that folder.

- Create a folder using the top ```New Folder``` Button.
- Add Guides to that folder.
- Click on ```Organize & Share Folders```.
- Click on the folder with a right arrow icon in the row where that folder is.
- A new window pane opens up with a text box containing a URL link.
- We need that URL to get the RSS feed.

### Developer's Ingesting
###### OPTIONS : `RSS`
RefWorks API requires authentication via OAuth 2.0 and it doesn't provide us with any any widget so the preferred way of ingestion is RSS.

**Example : Get a User's References Feed (RSS)**

```
GET: http://www.refworks.com/refshare/?site=010331135918800000/RWWS2A1108168/099821207281963000&rss

<item rdf:about="http://www.refworks.com/refshare?site=010331135918800000/RWWS2A1108168/099821207281963000&amp;rn=761">
<title><![CDATA[Music as torture/Music as weapon]]></title>
<dc:creator><![CDATA[Cusick,Suzanne]]></dc:creator>
<prism:publicationName><![CDATA[Revista Transcultural de MÃºsica]]></prism:publicationName> 
<refworks:rwtype><![CDATA[Journal Article]]></refworks:rwtype>
<prism:volume><![CDATA[10]]></prism:volume> 
<refworks:created><![CDATA[5/27/2008 10:03:53 PM GMT ]]></refworks:created>
<refworks:modified><![CDATA[5/27/2008 10:03:53 PM GMT ]]></refworks:modified><link>http://www.refworks.com/refshare?site=010331135918800000/RWWS2A1108168/099821207281963000&amp;rn=761</link>
<refworks:FD><![CDATA[December]]></refworks:FD>
<refworks:id><![CDATA[761]]></refworks:id>
<refworks:ul><![CDATA[http://www.sibetrans.com/trans/trans10/cusick_eng.htm]]></refworks:ul>
<refworks:jo><![CDATA[Trans]]></refworks:jo>Anonymous 
<refworks:ol><![CDATA[Unknown(0)]]></refworks:ol>
<refworks:sr><![CDATA[Electronic(1)]]></refworks:sr>
<refworks:YR><![CDATA[2006]]></refworks:YR></item>

```

#### Related Links

- [RefWorks Tutorials](https://www.refworks.com/tutorial/)
- [RefWorks Share a Folder](https://www.refworks.com/rwsingle/help/Sharing_your_Database.htm)
- [RefWorks RSS Feed](http://www.refworks.com/rwathens/help/RSS_Feeds.htm)

## Google Scholar
There is no Google scholar API at-least not a straightforward one. And we need one that works on front-end javascript for automatic updates.

### Librarian's Feed Tutorial

### Developer's Ingesting
###### OPTIONS : ``

#### Related Links
- [Towards Google Scholar API](http://wowter.net/2014/02/26/towards-google-scholar-api/)
- [Why doesnt Google have an official API for Google Scholar](http://www.quora.com/Why-doesnt-Google-have-an-official-API-for-Google-Scholar)
- [External Google Scholar script]( https://github.com/ckreibich/scholar.py/blob/master/scholar.py)