*[This is a work in progress]*

All the API's used by us and also provided as a service by the library for other applications or maybe users looking to incorporate the libraries data.

# Table of Contents
1.  [Rooms](#rooms)
2.  [Privileges Guide](#privileges-guide)
3.  [Library Hours](#library-hours)
4.  [LibGuides](#libguides)
5.  [Library Classes](#library-classes)
5.  [LibAnswers](#libanswers)
7.  [BobCat Embeddable Search Snippets](#bobcat-embeddable-search-snippets)
8.  [BobCat Persistent Linking and Searching](#bobcat-persistent-linking-and-searching)
9.  [Aleph](#aleph)
10. [Primo](#primo)
11. [Libraryh3lp](#libraryh3lp)

# Rooms

The Room Reservation System provides a simple API for querying rooms and reservations (without personal info).

Read the wiki for full documentation: https://github.com/NYULibraries/rooms/wiki/APIs

### Example

*GET one room's details:*

```
GET: https://rooms.library.nyu.edu/api/v1/rooms?pretty&rows=1

[
  {
    "id": 2,
    "sort_order": 1,
    "title": "Bobst LL1-09A",
    "description": "Bobst -- Lower Level 1, Northwest\r\n-White boards\r\n-LCD screen\r\n-Audio/video connection \r\n-Large table(s)\r\n-Power and wifi\r\n",
    "type_of_room": "Grad Collaborative",
    "size_of_room": "6 people",
    "image_link": "http://farm3.static.flickr.com/2730/4158767970_5f2e3a1449_m.jpg",
    "hours": {
      "hours_start": {
        "hour": "1",
        "minute": "0",
        "ampm": "am"
      },
      "hours_end": {
        "hour": "1",
        "minute": "0",
        "ampm": "am"
      }
    },
    "sort_size_of_room": 6,
    "opens_at": " 1:00",
    "closes_at": " 1:00",
    "room_group": {
      "title": "NY Graduate"
    }
  }
]
```

## Privileges Guide

The Privileges Guide offers a standard Ruby on Rails RESTful JSON search and view API.

You can search and query specific Library permissions based on Patron Status and Sublibrary.

Read the wiki for full documentation: https://github.com/NYULibraries/privileges/wiki/API

## Library Hours

It's not listed as an API in LibCal but if you read into the widget; the link for a JSON data can be found. The idea behind the LibCal Hours JSON feed API is that it imports all the libraries and it's corresponding departments (there are no sub-departments only two level hierarchy) and all the hours and dates for that library or department (from current date up-till a year but that can be modified to lesser time). The hours of operation are grouped with the corresponding date. The idea behind the timings is that either the library is open 24 hours or for a time period. Anything different from the weekly schedule is listed as exception in LibCal Hours Back-end entries but we don't see that in the JSON feed.

In addition to weekly hours the JSON feed also  gives out some text/notes like Description/Intro, Contact Info,Footnote and most importantly a URL of the library or department. One of the most important feature is the Map Latitude and Longitude which we can feed into a Google map.

### Example

*GET one Library's Hours:*

```
GET:  https://api3.libcal.com/api_hours_grid.php?iid=1287&format=json&weeks=1&callback=?

"locations": [
  {
      "lid": 978,
      "name": "Elmer Holmes Bobst Library",
      "category": "library",
      "desc": "<p>Test adding&nbsp;&#39;Library Card&quot; object into spaces API&nbsp;</p>",
      "url": "",
      "contact": "<p>212-998-2550;mail@nyu.edu;EST;70 Washington Square South;New York NY 10012</p>",
      "fn": "",
      "lat": "40.729447",
      "long": "-73.997356",
      "color": "#000000",
      "weeks": [
          {
              "Sunday": {
                  "times": {
                      "status": "not-set"
                  },
                  "date": "2015-06-21"
              },
              "Monday": {
                  "times": {
                      "status": "not-set"
                  },
                  "date": "2015-06-22"
              },
              "Tuesday": {
                  "times": {
                      "status": "not-set"
                  },
                  "date": "2015-06-23"
              },
              "Wednesday": {
                  "times": {
                      "status": "not-set"
                  },
                  "date": "2015-06-24"
              },
              "Thursday": {
                  "times": {
                      "status": "not-set"
                  },
                  "date": "2015-06-25"
              },
              "Friday": {
                  "times": {
                      "status": "not-set"
                  },
                  "date": "2015-06-26"
              },
              "Saturday": {
                  "times": {
                      "status": "not-set"
                  },
                  "date": "2015-06-27"
              }
          }
      ]
  }

```

## Library CLasses

Library Classes is not a separate API in LibApps. We have just created a Library Classes Calendar in LibCal which contains also include registeration forms. The API just returns a JSON of all the events including all it's attributes title, seats available, location,URL, description, date, start and end time. It can also return a sinlge event if we pass the ID


### Example

*GET a Library Class:*

```
GET:  https://api2.libcal.com/1.0/events/?iid=1287&cal_id=1564&key=6c79e5927411143f2ddb85e3b2e1ea46

"events": [
  {
    "id": "2092088",
    "title": "Data Management in Stata",
    "allday": false,
    "start": "2015-06-22T12:30:00-04:00",
    "end": "2015-06-22T14:30:00-04:00",
    "description": "<style type=\"text/css\"><!--\r\n/* Font Definitions */\r\n@font-face\r\n\t{font-family:\"ＭＳ 明朝\";\r\n\tmso-font-charset:78;\r\n\tmso-generic-font-family:auto;\r\n\tmso-font-pitch:variable;\r\n\tmso-font-signature:1 134676480 16 0 131072 0;}\r\n@font-face\r\n\t{font-family:\"Cambria Math\";\r\n\tpanose-1:2 4 5 3 5 4 6 3 2 4;\r\n\tmso-font-charset:0;\r\n\tmso-generic-font-family:auto;\r\n\tmso-font-pitch:variable;\r\n\tmso-font-signature:-536870145 1107305727 0 0 415 0;}\r\n@font-face\r\n\t{font-family:Cambria;\r\n\tpanose-1:2 4 5 3 5 4 6 3 2 4;\r\n\tmso-font-charset:0;\r\n\tmso-generic-font-family:auto;\r\n\tmso-font-pitch:variable;\r\n\tmso-font-signature:-536870145 1073743103 0 0 415 0;}\r\n /* Style Definitions */\r\np.MsoNormal, li.MsoNormal, div.MsoNormal\r\n\t{mso-style-unhide:no;\r\n\tmso-style-qformat:yes;\r\n\tmso-style-parent:\"\";\r\n\tmargin:0in;\r\n\tmargin-bottom:.0001pt;\r\n\tmso-pagination:widow-orphan;\r\n\tfont-size:12.0pt;\r\n\tfont-family:Cambria;\r\n\tmso-ascii-font-family:Cambria;\r\n\tmso-ascii-theme-font:minor-latin;\r\n\tmso-fareast-font-family:\"ＭＳ 明朝\";\r\n\tmso-fareast-theme-font:minor-fareast;\r\n\tmso-hansi-font-family:Cambria;\r\n\tmso-hansi-theme-font:minor-latin;\r\n\tmso-bidi-font-family:\"Times New Roman\";\r\n\tmso-bidi-theme-font:minor-bidi;}\r\n.MsoChpDefault\r\n\t{mso-style-type:export-only;\r\n\tmso-default-props:yes;\r\n\tfont-family:Cambria;\r\n\tmso-ascii-font-family:Cambria;\r\n\tmso-ascii-theme-font:minor-latin;\r\n\tmso-fareast-font-family:\"ＭＳ 明朝\";\r\n\tmso-fareast-theme-font:minor-fareast;\r\n\tmso-hansi-font-family:Cambria;\r\n\tmso-hansi-theme-font:minor-latin;\r\n\tmso-bidi-font-family:\"Times New Roman\";\r\n\tmso-bidi-theme-font:minor-bidi;}\r\n@page WordSection1\r\n\t{size:8.5in 11.0in;\r\n\tmargin:1.0in 1.25in 1.0in 1.25in;\r\n\tmso-header-margin:.5in;\r\n\tmso-footer-margin:.5in;\r\n\tmso-paper-source:0;}\r\ndiv.WordSection1\r\n\t{page:WordSection1;}\r\n-->\r\n</style>\r\n<style type=\"text/css\"><!--\r\ntd {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}\r\n-->\r\n</style>\r\n<p class=\"MsoNormal\" style=\"mso-outline-level: 1;\"><span style=\"font-family: helvetica; font-size: small; white-space: pre-wrap;\">Prior experience with Stata required!! </span></p>\r\n\r\n<p class=\"MsoNormal\" style=\"mso-outline-level: 1;\"><span style=\"font-family: helvetica; font-size: small; white-space: pre-wrap;\">&nbsp;</span></p>\r\n\r\n<p class=\"MsoNormal\" style=\"mso-outline-level: 1;\"><span style=\"font-family: helvetica; font-size: small; white-space: pre-wrap;\">In this tutorial, data management tools such as merging, reshaping, conditional statements, and beginner loops will be covered. Attendees should already understand basic Stata syntax and should have used Stata on their own previously. </span></p>\r\n\r\n<p class=\"MsoNormal\" style=\"mso-outline-level: 1;\"><span style=\"font-size: 9pt; font-family: helvetica;\">&nbsp;</span></p>\r\n\r\n<p class=\"MsoNormal\" style=\"mso-outline-level: 1;\"><span style=\"color: #333333; font-family: Helvetica; font-size: small; line-height: 12px;\">For an overview of class materials please visit&nbsp;</span><a href=\"http://guides.nyu.edu/DS_classes\" style=\"color: #2954d1; text-decoration: none; font-family: Helvetica; font-size: small; line-height: 12px;\" target=\"_blank\">this&nbsp;page</a><span style=\"color: #333333; font-family: Helvetica; font-size: small; line-height: 12px;\">.</span></p>",
    "url": {
        "public": "http://nyu.libcal.com/event/2092088",
        "admin": "http://nyu.libcal.com/aevent.php?c=1564&m=edit&event_id=2092088"
    },
    "location": {
        "id": "2553",
        "type": "0",
        "name": "Bobst Library, Rm. 617, 6th Floor"
    },
    "campus": {
        "id": "909",
        "name": "Bobst Library"
    },
    "category": [
        {
            "id": "4295",
            "name": "Data Services classes"
        }
    ],
    "owner": {
        "id": "6788",
        "name": "Data Services"
    },
    "presenter": "Woo Chang Kang",
    "calendar": {
        "id": "1564",
        "name": "Library Classes",
        "public": "http://nyu.libcal.com/calendar/classes",
        "admin": "http://nyu.libcal.com/calendar_admin.php?cal_id=1564"
    },
    "registration": true,
    "seats": 20,
    "seats_taken": 0,
    "wait_list": true,
    "color": "#80FF80"
  },

  ```

## LibGuides

The LibGuides API is built to only return a list of Guides for the Library. It does not return the content inside the guide. It can be tweaked to return a set of guides classified by a filter on subjects or group id's or tags.

The LibGuides API has an additional feature to give us all the user accounts registered for LibGuides. The result can also be filtered according to subjects.  

### Example

*GET a Library Guides:*

```
Guides

GET: http://lgapi.libapps.com/1.1/guides?site_id=873&key=2858324794af97c07579ec127e62532c&expand=owner,pages,pages.boxes

[
   {
      "id":"140",
      "type_id":"1",
      "site_id":"1",
      "owner_id":"2",
      "group_id":"0",
      "name":"System Lists",
      "description":"",
      "redirect_url":"",
      "status":"1",
      "published":"2013-12-06 23:20:30",
      "created":"2013-09-28 22:54:33",
      "updated":"2015-01-02 00:00:38",
      "modified":"2015-01-02 00:00:38",
      "slug_id":"0",
      "friendly_url":null,
      "nav_type":"0",
      "count_hit":"0",
      "url":"http:\/\/jc.libguides.net\/c.php?g=140",
      "status_label":"Published",
      "type_label":"General Purpose Guide",
      "owner":{
         "id":"2",
         "first_name":"JC",
         "last_name":"O'Donnell",
         "email":"jc@springshare.com",
         "title":null,
         "signature":"",
         "created_by":"0",
         "created":"2013-09-03 23:49:55",
         "updated":"2014-11-26 19:52:15"
      }
   }
]
```

### Example

*GET a Library Staff:* 

```
STAFF

GET: http://lgapi.libapps.com/1.1/accounts?site_id=873&key=2858324794af97c07579ec127e62532c&expand=profile

[
   {
      "id":"2",
      "email":"jc@springshare.com",
      "first_name":"JC",
      "last_name":"O'Donnell",
      "title":null,
      "signature":"",
      "created_by":"0",
      "created":"2013-09-03 23:49:55",
      "updated":"2014-11-26 19:52:15",
      "profile":{
         "id":11,
         "account_id":2,
         "customer_id":2,
         "box":{
            "title":""
         },
         "image":{
            "show":1,
            "file":"robot_miyazaki.jpg"
         },
         "en_page":1,
         "page":null,
         "widget_la":"",
         "widget_lc":"",
         "widget_other":"",
         "connect":{
            "email":"jc@springshare.com",
            "facebook":"http:\/\/facebook.com\/jc",
            "flickr":"http:\/\/flickr.com\/jc",
            "googleplus":"http:\/\/plus.google.com\/jc",
            "linkedin":"http:\/\/linkedin.com\/jc",
            "_empty_":"http:\/\/pinterest.com\/jc",
            "twitter":"http:\/\/twitter.com\/jc",
            "youtube":"http:\/\/youtube.com\/jc",
            "librarything":"http:\/\/LibraryThing.com\/jc",
            "goodreads":"http:\/\/LibraryThing.com\/jc",
            "shelfari":"http:\/\/LibraryThing.com\/jc",
            "skype":"http:\/\/LibraryThing.com\/jc",
            "website":"http:\/\/LibraryThing.com\/jc"
         },
         "display":{
            "disp_widget_other":"0",
            "disp_widget_la":"0",
            "disp_connect_general":"1",
            "disp_widget_lc":"0",
            "disp_connect_social":"1",
            "disp_connect_libraries":"1"
         },
         "created":"2013-09-20 17:15:37",
         "updated":"2014-08-08 21:04:36",
         "url":"http:\/\/jc.libguides.net\/prf.php?account_id=2"
      }
   }
]
```

## LibAnswers

LibAnswers API returns a JSON object of all the FAQ's. It has filtering capability for topics and groups. It is highly inquisitive too it can also return results for a search query. The URL call can also be modified to sort and also limit the results. One of the most important features is that we can even sort them according to most popular or recently updated or added or even by page.

### Example

*GET a Library FAQ's:*

```
All FAQ's

GET:  https://api2.libanswers.com/1.0/faqs?iid=315

{
    "faqs": [
        {
            "faqid": "53681",
            "group_id": "369",
            "question": "Does this work?",
            "details": "",
            "answer": "<p>Looks like it</p>",
            "owner": {
                "id": "13978",
                "name": "Amay Yadav"
            },
            "totalhits": "6",
            "created": "2015-04-29 15:17:41",
            "updated": "2015-04-29 15:41:06",
            "votes": {
                "yes": "0",
                "no": "0"
            },
            "url": {
                "public": "//nyu.beta.libanswers.com/faq/53681",
                "admin": "http://nyu.beta.libanswers.com/faq.php?faqid=53681"
            },
            "topics": [
                {
                    "id": 13460,
                    "name": "testing",
                    "url": "nyu.beta.libanswers.com/search/?topics=testing"
                }
            ],
            "keywords": [],
            "links": [],
            "files": [],
            "media": []
        }
    ]
}

```

## BobCat Embeddable Search Snippets

Embeddable search box for integrated Bobcat, the Library main catalog. You can get a configurable tabbed search box in HTML, JS or as a Server-Side-Include by visiting the following utilitiy: http://web1.library.nyu.edu/bobcat/

Read the wiki for more information: https://github.com/nyulibraries/bess/wiki

## BobCat Persistent Linking and Searching

*[Documentation on using the BobCat APIs to persistently link to records and searches coming soon]*

Currently for **Internal Use Only**

- http://wiki.library.nyu.edu/display/webdev/BobCat+Persistent+Linking
- http://wiki.library.nyu.edu/display/webdev/BobCat+Search+Linking

## Aleph

*[Documentation on using the Aleph APIs coming soon]*

Currently for **Internal Use Only** and **IP-limited**

- https://github.com/scotdalton/exlibris-aleph
- https://github.com/nyulibraries/exlibris-nyu

## Primo

*[Documentation on using the Primo APIs coming soon]*

Currently for **Internal Use Only** and **IP-limited**

- https://github.com/scotdalton/exlibris-primo
- https://github.com/nyulibraries/exlibris-nyu

## Libraryh3lp

[Documentation on using the Libraryh3lp APIs]

Libraryh3lp uses two APIs - REST and XMPP

- https://dev.libraryh3lp.com/

We currently have 14 versions of the Libraryh3lp chat widget.  It is highly customize-able and has it's own GUI for customizing colors, diplay, text, and fonts.

- https://us.libraryh3lp.com/dashboard/#/services