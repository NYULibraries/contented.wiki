This page briefly describes tools and widgets to be used within the NYU Libraries website, some are also further detailed on the [[Libraries APIs]] page.


# Table of Contents
1. [BobCat Embeddable Search Snippets](#bobcat-embeddable-search-snippets)
2. [Library Hours](#library-hours)
3. [Library Classes](#library-classes)
4. [LibGuides](#libguides)
5. [LibAnswers](#libanswers)
6. [Live Whale Events](#live-whale-events)
7. [WordPress Blog](#wordpress-blog)
8. [Twitter](#twitter)
9. [LibraryH3lp](#libraryh3lp)

## BobCat embeddable search widget

Allows us to embed the tabbed search box of the Libraries' central search interface, BobCat. The configuration is central and so the various sites using this widget will not have to individually update their embed when the central config is updated.

### For: Searching the Libraries' catalog

### API output

#### Option: `JavaScript`

This is the best option for the NYU Libraries website. Since we use a static page generator we can't use the dynamic include script, and using static HTML is not ideal because it will not update when the central config is updated.

##### Example

###### Output

```
<script type="text/javascript" charset="utf-8" src="https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true&format=embed_html_js"></script><noscript><a href="https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true">Bobcat Embedded Search Box</a></noscript>
```

###### Screenshot

![](https://raw.githubusercontent.com/wiki/NYULibraries/library.nyu.edu/images/bobcat.png)

###### Link to live output

[https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true&format=embed_html_js"></script><noscript><a href="https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true](https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true&format=embed_html_js"></script><noscript><a href="https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true)

### Styling options

The JavaScript embed can be fully stylized with CSS. There is even an option to get the widget without any styling by adding `&disp_embed_css=false` to the end of the query string.

### Related links

- [BobCat embeddable search widget generator](https://web1.library.nyu.edu/bobcat/)
- [Source Code](https://github.com/nyulibraries/bess)
- [Wiki](https://github.com/nyulibraries/bess/wiki)

## Library Hours

Gives us a Grid view for a the hours for all the libraries and departments. The grid can be made for a weekly view or the monthly view. Buttons are provided to show other months or weeks. LibCal Provides us the code for these widgets. But the one thing different about these widgets is that the CSS also needs to be copied in to our site not like the other widgets by LibCal.

### API Output

#### Option: `JavaScript`

##### Example

NYU University ID in springshare LibCal: 1287

Number of months to Import : 3

Html Div to display : "Hours"

```
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.js"></script> 
<link href="//netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.min.css" rel="stylesheet"> 
<script src="//netdna.bootstrapcdn.com/bootstrap/3.1.1/js/bootstrap.min.js"></script> 
<script src="//maps.google.com/maps/api/js?sensor=false"></script>
<script src="//api3.libcal.com/js/hours_full.js?002"></script> 
<div id="Hours"></div> 
<script>
$(function(){ 
var hours = new $.LibCalHoursFull( $("#Hours"), { iid: 1287, months: 3 }); 
});
</script> 

<!-- Please note: The following styles are optional, feel free to modify! //-->
<style>
.s-lc-fhw-map { border:1px solid #ccc; width: 750px; height: 300px; } 
.s-lc-fhw-pills { padding: 10px 0px; }
/*week*/
.s-lc-whw thead { background-color: #F5F5F5; }
.s-lc-whw-head-date { color: #999; }
.s-lc-whw-today-h {  background-color: #ddd; }
.s-lc-whw-today { background-color: #F5F5F5; } 
.s-lc-whw-bh { text-align: right; white-space: nowrap; }
.s-lc-whw-locname { font-weight: bold;}
.s-lc-whw-sublocname{ padding-left: 10px!important; }
.s-lc-whw-footnote { color: #555; font-size: 80%; }
.s-lc-whw-footnote td:hover { background-color:#fff!important;} 
/*month*/
.s-lc-mhw-tb { width: 100%; border: 1px solid #ddd; border-collapse: collapse; border-spacing: 0; } 
.s-lc-mhw-tb th, .s-lc-mhw-tb td { border: 1px solid #ddd; vertical-align: top; } 
.s-lc-mhw-tb thead { background-color: #F5F5F5; } 
.s-lc-mhw-header { text-align: center; } 
.s-lc-mhw-header-date { text-align: center; display: inline-block; margin-top: 5px; font-size: 130%; } 
.s-lc-mhw-days td { text-align: center; font-weight: bold; min-width: 14.28%; max-width: 14.28%; width: 14.28%;} 
.s-lc-mhw-day-l { color: #555; text-align: right; padding: 2px; font-size: 11px; } 
.s-lc-mhw-cells { height: 50px; } 
.s-lc-mhw-fnc { color: #555; } 
.s-lc-mhw-loc { font-size: 11px; padding: 2px; border-radius: 4px; margin-bottom: 1px; color: #fff;  } 
.s-lc-mhw-subloc { margin-left: 5px;} 
.s-lc-mhw-footnote-cal { font-size: 86%;}
.loc_978 { background-color: #000000; } .lib_978 { border-left: 5px solid #000000 }
.loc_1538 { background-color: #000000; } 
.loc_1539 { background-color: #000000; } 
.loc_988 { background-color: #000000; } 
.loc_1531 { background-color: #000000; } 
.loc_1533 { background-color: #000000; } 
.loc_1529 { background-color: #000000; } 
.loc_1530 { background-color: #000000; } 
.loc_990 { background-color: #000000; } 
.loc_1534 { background-color: #000000; } 
.loc_991 { background-color: #000000; } 
.loc_1532 { background-color: #000000; } 
.loc_1535 { background-color: #000000; } 
.loc_1536 { background-color: #000000; } 
.loc_1537 { background-color: #000000; } 
.loc_1096 { background-color: #000000; } .lib_1096 { border-left: 5px solid #000000 }
.loc_1395 { background-color: #000000; } .lib_1395 { border-left: 5px solid #000000 }
.loc_1527 { background-color: #000000; } 
.loc_1100 { background-color: #000000; } .lib_1100 { border-left: 5px solid #000000 }
.loc_1103 { background-color: #000000; } .lib_1103 { border-left: 5px solid #000000 }
.loc_1105 { background-color: #000000; } .lib_1105 { border-left: 5px solid #000000 }
.loc_1106 { background-color: #000000; } 
.loc_1528 { background-color: #000000; } .lib_1528 { border-left: 5px solid #000000 }
</style>
<div id = ""></div>
```

### Styling options

The CSS that is being copied in can be tweaked to suit our needs so we don't have to change it in LibCal.


### Related Links

- [Libcal Hours](http://support.springshare.com/libcal/hours)

## Library Classes

LibCal widgets for Calendar provide us with  3 main options.

  1. Full Calendar : Monthly view of all the events listed on their particular date.
  2. Mini Calendar : Monthly Calendar(small) with the events listed below it.
  3. List Events   : List Of events (filter: today, this week, next 2 weeks, month)

### API output

[Libcal Full Calendar](http://nyu.libcal.com/calendar/classes)

#### Option: `IFrame`

##### Example

The Calendar is an iframe element and it gives all the events listed in the calendar who's is passed in the 'cal_id' parameter. Also we can also filter according to the owners or in our case departments by passing the id of the department in the 'z' attribute. 

```
MiniCalendar

<iframe src="https://api3.libcal.com/embed_mini_calendar.php?mode=month&iid=1287&cal_id=1564&l=5&tar=0&h=450&c=&z=" style="border-width:0" width="180" height="450" frameborder="0" scrolling="no"></iframe>

```

### Styling options

Libcal provides an edit CSS option in it's settings tab for mini and Full calendar both.

### Related Links

- [Libcal Calendars](http://support.springshare.com/LibCal/calendars/displayoptions)

## LibGuides

One of Libapps most extensive tools. We can embed all the guides in our pages filtered by groups, subjects, accounts eys. We can even embed search. We can limit the results and also list them according to published dates. We even have the option to open up in a new tab which will come in handy for redirects. The LibGuides Widgets Reservoir provides us with the following :

  1. Guides : Lists all Guides.
  2. A-Z List : Lists the A-Z List Database.
  3. Users : Lists all the staff members regsitered in LibGuides.
  4. Subjects
  5. Groups
  6. Tags
  7. Content Box
  8. Guide/Page
  9. Search Box

### API output

[Guides](http://lgapi.libapps.com/widgets.php?site_id=873&widget_type=4&load_type=2&widget_embed_type=2&output_format=1&list_format=1&drop_text=Select+a+Subject...&sort_type=0&guide_published=1&show_guides=3&window_target=2&config_id=1435003259817)


#### Option: `JavaScript`,`URL`,`IFrame`

##### Example

```
GUIDES

<script>
springshare_widget_config_1435004512503 = { path: 'guides' };
</script>
<div id="s-lg-widget-1435004512503"></div>
<script>!function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0],p=/^http:/.test(d.location)?'http':'https';if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src=p+"://lgapi.libapps.com/widgets.php?site_id=873&widget_type=1&search_terms=&search_match=2&sort_by=name&list_format=1&drop_text=Select+a+Guide...&output_format=1&load_type=2&enable_description=0&enable_group_search_limit=0&enable_subject_search_limit=0&widget_title=Guide+List&widget_height=250&widget_width=100%25&widget_link_color=2954d1&widget_embed_type=1&num_results=0&enable_more_results=1&window_target=2&config_id=1435004512503";fjs.parentNode.insertBefore(js,fjs);}}(document,"script","s-lg-widget-script-1435004512503");</script>

```
### Styling options

CSS and even JavaScript is customizable via the Admin->Look & Feel page. Header has already been added.

### Related Links

- [LibGuides](http://support.springshare.com/libguides/widgets)

# LibAnswers

The API is extensive and includes the capability to segregating the FAQ’s using options like  search, categorize and tagging them.Their are 4 separate widgets and each one of them is crucial for full functionality of the system.

  1. FAQ’s        :  lists all FAQ’s alongwith the category, tags, number of views and last updated. 
  2. Topics 
  3. Search Form  : Search text box not very effective but it’s still something.
  4. Question     : Question form that let’s anybody ask a question

### API output

[FAQ's](http://nyu.beta.libanswers.com)

#### Option: `JavaScript`,`URL`

##### Example


Note: The numbers below are i.e. 1810 are created LibAnswers themselves

```
FAQ's

<script src="//api2.libanswers.com/1.0/widgets/1810"></script>
<div id="s-la-widget-1810"></div>
```
view at : [FAQ's](http://nyu.beta.libanswers.com/widget_standalone.php?la_widget_id=1808)
```
Topics 

<script src="//api2.libanswers.com/1.0/widgets/1809"></script>
<div id="s-la-widget-1809"></div>
```
view at: [Topics](http://nyu.beta.libanswers.com/widget_standalone.php?la_widget_id=1809)

### Styling options

The CSS of all these widgets is editable and you’ll see an edit CSS pane when you are making the widgets.

### Related Links

- [LibAnswers](http://support.springshare.com/libanswers/apiwidgets)

# Live Whale Events

It is the CMS that NYU as a univerisity uses and it has an events specific page. Live Whale can ingest events from other places using an I-Cal or RSS feed. Hence we can grab all our events from different sources like LibCal or Google Calendar and tag them appropriately and put them in Live Whale to create one common source. Tagging is the one thing we control completely in this system.

### API output

[NYU Libraries Events](https://events.nyu.edu/#view/all/group/nyu-libraries)

#### Option: `URL`

##### Example

- [RSS Feed for all Live Whale Events in NYU Libraries Group](http://events.nyu.edu/live/rss/events/group/nyu-libraries)
- [ICal file for all Live Whale Events in NYU Libraries Group](http://events.nyu.edu/live/ical/events/group/nyu-libraries)
- [RSS Feed for all Live Whale Events in NYU Libraries Group with tag library-classes categorized under Programs](http://events.nyu.edu/live/rss/events/group/nyu-libraries/categories/programs/tag/library-classes)

### Styling options

There are no widgets so their is no styling option. Have to construct our own calendar view and feed events into that.

### Related Links

- [Live Whale Events URL Guidelines](https://www.nyu.edu/employees/resources-and-services/media-and-communications/digital-communications/university-events-calendar/tutorials/promote-your-events/using-feeds.html)
- [Event Tutorials](http://www.nyu.edu/employees/resources-and-services/media-and-communications/digital-communications/university-events-calendar/tutorials.html)

Note : We only control Tags. Try not to put spaces in tags use '-'(hyphen) instead.

# WordPress Blog

All Blogs have an RSS feed for subscription so the idea is to pull those feeds using that URL for subscription. Google feed loading JSApi API is used to load those feeds onto our site. All the feeds have standard attributes like  URL link, title, description and published date.

### API output

#### Option: `URL`

##### Example

```
GET: Feed URL for e.g. https://wp.nyu.edu/dss/feed/

<guid isPermaLink="false">http://wp.nyu.edu/dss/2015/05/29/auto-draft-160/</guid>
    <description><![CDATA[We storified our tweets for this one. This workshop was part of the spring 2015 Polonsky Foundation Graduate Student Workshops in Digital Humanities: Tools and Methods. Visit the NYU Libraries Digital Scholarship Services website and blog to learn about our services. To contact us, fill out our appointment request form or email us atdigital.scholarship@nyu.edu. We look [&#8230;]]]></description>
        <content:encoded><![CDATA[<p style="text-align: left">We <a title="Dennis Tenen's DH DevOps: Core Skills and Foundations" href="https://storify.com/nyu_ds/nyu-grad-student-workshop" target="_blank">storified our tweets for this one</a>.</p>
<hr />
<p style="text-align: left">This workshop was part of the <a title="spring 2015 Polonsky graduate student workshops" href="https://wp.nyu.edu/dss/2015/01/06/spring-workshops-in-digital-humanities/">spring 2015 Polonsky Foundation Graduate Student Workshops in Digital Humanities: Tools and Methods</a>. Visit the NYU Libraries <a title="NYU Libraries Digital Scholarship Services" href="http://library.nyu.edu/research/dss/">Digital Scholarship Services website</a> and <a title="Digital Scholarship Services blog" href="http://wp.nyu.edu/dss/">blog</a> to learn about our services. To contact us, fill out our <a title="Make an appointment with Digital Scholarship Services" href="http://library.nyu.edu/research/dss/contact.html">appointment request form</a> or email us at<a href="mailto:digital.scholarship@nyu.edu">digital.scholarship@nyu.edu</a>. We look forward to helping you with your digital projects.</p>
]]></content:encoded>
      <wfw:commentRss>https://wp.nyu.edu/dss/2015/05/29/dh-devops-2015/feed/</wfw:commentRss>
    <slash:comments>0</slash:comments>
    </item>
    <item>
    <title>Recap of the DH101 Workshop by Miriam Posner</title>
    <link>https://wp.nyu.edu/dss/2015/05/27/dh101-2015/</link>
    <comments>https://wp.nyu.edu/dss/2015/05/27/dh101-2015/#comments</comments>
    <pubDate>Wed, 27 May 2015 13:54:13 +0000</pubDate>
    <dc:creator><![CDATA[Jennifer Vinopal]]></dc:creator>
        <category><![CDATA[Digital Humanities]]></category>
    <category><![CDATA[Digital Scholarship]]></category>
    <category><![CDATA[Tools]]></category>

```

### Styling options

There are no widgets so their is no styling option. Have to construct our own calendar view and feed events into that.

### Related Links

- [Jsapi](https://developers.google.com/feed/v1/devguide)
- [Digital Studio Blog Feed](https://wp.nyu.edu/dss/feed/)

# Twitter

### API output

#### Option: `URL`

##### Example

### Styling options

### Related Links

# LibraryH3lp

### API output

#### Option: `URL`

##### Example

### Styling options

### Related Links
