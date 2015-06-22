*[This is a work in progress]*

# Table of Contents
1. [Rooms](#rooms)
2. [Privileges Guide](#privileges-guide)
3. [Library Hours](#library-hours)
4. [LibGuides](#libguides)
5. [BobCat Embeddable Search Snippets](#bobcat-embeddable-search-snippets)
6. [BobCat Persistent Linking and Searching](#bobcat-persistent-linking-and-searching)
7. [Aleph](#aleph)
8. [Primo](#primo)
9. [Libraryh3lp](#libraryh3lp)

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


## LibGuides

*[Documentation on using the LibGuides API to display research guides and staff.]*

## LibAnswers

*[Documentation on using the LibAnswers API to display FAQs coming soon.]*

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
