This page briefly describes tools and widgets to be used within the NYU Libraries website, some are also further detailed on the [[Libraries APIs]] page.

# Table of Contents
1. [BobCat Embeddable Search Snippets](#bobcat-embeddable-search-widget)
2. [Library Hours](#library-hours)
3. [Library Classes](#library-classes)
4. [LibGuides](#libguides)
5. [LibAnswers](#libanswers)
6. [Live Whale Events](#live-whale-events)
7. [WordPress Blog](#wordpress-blog)
8. [LibraryH3lp](#libraryh3lp)
9. [QuestionPoint Forms] (#questionpoint)

## BobCat embeddable search widget

Allows us to embed the tabbed search box of the Libraries' central search interface, BobCat. The configuration is central and so the various sites using this widget will not have to individually update their embed when the central config is updated.

### API output

#### Option: `JavaScript`

This is the best option for the NYU Libraries website. Since we use a static page generator we can't use the dynamic include script, and using static HTML is not ideal because it will not update when the central config is updated.

##### Example

###### Code

```
<script type="text/javascript" charset="utf-8" src="https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true&format=embed_html_js"></script><noscript><a href="https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true">Bobcat Embedded Search Box</a></noscript>
```

###### Screenshot

![](https://raw.githubusercontent.com/wiki/NYULibraries/library.nyu.edu/images/bobcat.png)

###### [Link to live output](https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true)

### Styling options

The JavaScript embed can be fully stylized with CSS. There is even an option to get the widget without any styling by adding `&disp_embed_css=false` to the end of the query string.

### Related links

- [BobCat embeddable search widget generator](https://web1.library.nyu.edu/bobcat/)
- [Source Code](https://github.com/nyulibraries/bess)
- [Wiki](https://github.com/nyulibraries/bess/wiki)

## Library Hours

Display open and close hours for a workplace that is in multiple locations and has multiple departments and every department follows a different schedule on a static site. We can simply grab the data via the widget and display it on Library site.

Libcal Hours widget gives us a grid-style view of hours in LibCal’s “libraries” and “department” categories. The grid can be made for a weekly or monthly view or both with toggle options. This widget offers buttons to view past and future weeks or months. Please note that the hours widget(s) require the CSS to be copied into NYU Libraries website.

### API Output

#### Option: `JavaScript`

##### Example

Where `iid` is the Library ID assigned by LibCal

Number of months to Import : 3

Html Div to display : "Hours"

###### Code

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
```
###### Screenshot

![](https://raw.githubusercontent.com/wiki/NYULibraries/library.nyu.edu/images/hours.png)

###### [Link to live output](https://jsfiddle.net/73wqq1np/)

### Styling options

The CSS that is generated can be tweaked to suit our needs so we don't have to change it in LibCal. Here is an example of the output CSS: [https://gist.github.com/barnabyalter/8c4a67eb179385ae7fe2](https://gist.github.com/barnabyalter/8c4a67eb179385ae7fe2).

### Related Links

- [Libcal Hours](http://support.springshare.com/libcal/hours)

## Library Classes

LibCal is a web-based scheduling tool as part. LibCal is used by NYU Library departments to provide a calendar and registration forms for library classes available to users.

We intend to pull the LibCal events data feed (specifically iCal feed) and import it to LiveWhale Calendar and use the LiveWhale data feed to display the classes. So, these widgets may not be used.

LibCal offers 3 types of widgets, each with filterable options for data:

  1. Full Calendar : Monthly view of all the events with event titles appearing on the date that they occur.
  2. Mini Calendar : A smaller monthly view with the events listed below the calendar.
  3. Lists : List of events with selections for: Upcoming Events (shows the next 5 upcoming events), Today's Events, Events this week, Events in the next 2 weeks,  Events in the next month.

### API output

[Libcal Full Calendar](http://nyu.libcal.com/calendar/classes)

#### Option: `IFrame`

##### Example

The Calendar widget is an iframe element that displays all the events in a calendar.
Multiple calendars in LibCal have their own unique ID’s and we need to pass that LibCal Calendar ID to  the 'cal_id' parameter in the widget code.

We can filter events with respect to departments according to the ‘owners’ (LibCal term for the person or group of people hosting the event)  which in our case is a department. We can accomplish that by passing the Department LibCal ID of the department (this is a unique department ID denoted to a department only in LibCal and not other LibApps applications) to the 'z' attribute of the code.

*MiniCalendar*

###### Code
```
<iframe src="https://api3.libcal.com/embed_mini_calendar.php?mode=month&iid=1287&cal_id=1564&l=5&tar=0&h=450&c=&z=" style="border-width:0" width="180" height="450" frameborder="0" scrolling="no"></iframe>
```

###### Screenshot

###### Full Calendar
![](https://raw.githubusercontent.com/wiki/NYULibraries/library.nyu.edu/images/LibCal-FullCalendar.png)
###### [Link to live output Full Calendar](http://jsfiddle.net/g9024u80/)
###### Mini Calendar
![](https://raw.githubusercontent.com/wiki/NYULibraries/library.nyu.edu/images/LibCal-MiniCalendar.png)
###### [Link to live output Mini Calendar](http://jsfiddle.net/1m922bto/)


### Styling options

Libcal provides an edit CSS option in it's settings tab for mini and Full calendar both.

### Related Links

- [Libcal Calendars](http://support.springshare.com/LibCal/calendars/displayoptions)

## LibGuides

LibGuides CMS is used by librarians to curate knowledge and share information by creating online Guides on any topic, subject, course, process, or anything. [LibGuides](http://nyu.beta.libguides.com) even hosts a website for the library and in a broader perspective it gives us an idea of what its API and Widgets are capable of. LibGuides is LibApps most extensive tool and it has everything that one would need to create guides CMS, , E-Reserves, A-Z lists, multilingual tools, Staff Profile Pages (for referencing person with their guides).

LibGuides widgets can filter guides by groups, subjects, accounts. There is also a search feature provided that enables us to search for similar text content through the guides and it can be embedded into a webpage via the widget.LibGuides widgets just return a list of all the guides. These lists can be customized or filtered according to publication date, authors and other attributes.

The major drawback of LibGuides API or widget's is that it only returns a list of Guide names but not what's in the guide. Which means we can only show the guide by redirecting to the website hosted by LibGuides itself.

The LibGuides Widgets Reservoir provides us with the following options (the name is self-explanatory of what kind of list of Guides is returned):

  1. Guides : Lists all Guides.
  2. A-Z List : Lists the A-Z List Database.
  3. Users : Lists all the staff members registered in LibGuides.
  4. Subjects
  5. Groups
  6. Tags
  7. Content Box
  8. Guide/Page
  9. Search Box

### API output

[Guides for a list of Subjects](http://lgapi.libapps.com/widgets.php?site_id=873&widget_type=4&load_type=2&widget_embed_type=2&output_format=1&list_format=1&drop_text=Select+a+Subject...&sort_type=0&guide_published=1&show_guides=3&window_target=2&config_id=1435003259817)i.e. #4 in the list above


#### Option: `JavaScript`,`URL`,`IFrame`

##### Example

*GUIDES: Lists all Guides #1 in list above*

###### Code
```
<script>
springshare_widget_config_1435004512503 = { path: 'guides' };
</script>
<div id="s-lg-widget-1435004512503"></div>
<script>!function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0],p=/^http:/.test(d.location)?'http':'https';if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src=p+"://lgapi.libapps.com/widgets.php?site_id=873&widget_type=1&search_terms=&search_match=2&sort_by=name&list_format=1&drop_text=Select+a+Guide...&output_format=1&load_type=2&enable_description=0&enable_group_search_limit=0&enable_subject_search_limit=0&widget_title=Guide+List&widget_height=250&widget_width=100%25&widget_link_color=2954d1&widget_embed_type=1&num_results=0&enable_more_results=1&window_target=2&config_id=1435004512503";fjs.parentNode.insertBefore(js,fjs);}}(document,"script","s-lg-widget-script-1435004512503");</script>

```
### Styling options

CSS and JavaScript are customizable via the Admin->Look & Feel page. The NYU Libraries Header has already been added and it is visible in the site hosted by [LibGuides](http://nyu.beta.libguides.com) itself.

### Related Links

- [Libguides Hosted Site](http://nyu.beta.libguides.com)
- [LibGuides Widgets](http://support.springshare.com/libguides/widgets)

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

*FAQ's*
view at : [FAQ's](http://nyu.beta.libanswers.com/widget_standalone.php?la_widget_id=1808)

###### Code
```
<script src="//api2.libanswers.com/1.0/widgets/1810"></script>
<div id="s-la-widget-1810"></div>

```

*Topics*
view at: [Topics](http://nyu.beta.libanswers.com/widget_standalone.php?la_widget_id=1809)

###### Code
```
<script src="//api2.libanswers.com/1.0/widgets/1809"></script>
<div id="s-la-widget-1809"></div>
```

### Styling options

The CSS of all these widgets is editable and you’ll see an edit CSS pane when you are making the widgets.

### Related Links

- [LibAnswers](http://support.springshare.com/libanswers/apiwidgets)

# Live Whale Events

It is the CMS that NYU as a university uses and it has an events specific page. Live Whale can ingest events from other places using an ICal or RSS feed. Hence we can grab all our events from different sources like LibCal or Google Calendar and tag them appropriately and put them in Live Whale to create one common source. As Event Handlers we control Tags and Places. We can create, edit and delete any tags or places in the system.

We intend to ingest these events into our site and we can grab them using the REST services provided by Live Whale. We can pull in specific events into specific pages by making the appropriate URI calls.
For detailed Information on these URI calls:  [Live Whale Events URL Guidelines](https://www.nyu.edu/employees/resources-and-services/media-and-communications/digital-communications/university-events-calendar/tutorials/promote-your-events/using-feeds.html)
For filtering by Places visit:  [Live Whale Events URL for Search and Location](https://livewhale.desk.com/customer/portal/articles/1456604-rss-and-ical?b_id=4256)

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
- [Live Whale Events URL for Search and Location](https://livewhale.desk.com/customer/portal/articles/1456604-rss-and-ical?b_id=4256)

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

# LibraryH3lp

Widget that allows multiple librarians to receive chats from a website chat widget as well as text messages. It is mobile friendly hence, provides a very robust SMS gateway that gives you a dedicated phone number.
The widget can be displayed in 3 styles namely Embedded, Popup, Follow-Me. This display style can be chosen while creating or configuring the widget.
For more on this visit:
- [Configure Widget](https://docs.libraryh3lp.com/create-code-services.html)
- [Widget Pop-up Installation](https://docs.libraryh3lp.com/which-widget.html)

### API output

###### Screenshot

![](https://raw.githubusercontent.com/wiki/NYULibraries/library.nyu.edu/images/libraryh3lp.png)

#### Option: `IFRAME`, `URL`, `JavaScript`

##### Example

See it in action on an active NYU Libraries website :
  - [NYU Libraries LibraryH3lp](http://library.nyu.edu/ask/)
  - [Bobcat LibraryH3lp](http://bobcat.library.nyu.edu/primo_library/libweb/action/search.do?vid=NYU)

### Styling options

The CSS for the widget is customizable. For more detail. Please refer to this guide: [LibraryH3lp Widget Customization](https://docs.libraryh3lp.com/basic-widget-customization.html)

### Related Links

- [Widget Pop-up Installation](https://docs.libraryh3lp.com/which-widget.html)
- [LibraryH3lp Documentation](https://docs.libraryh3lp.com/whatis.html)
- [Advanced Customization](https://docs.libraryh3lp.com/widget-branding-bgimage.html)
- [LibraryH3lp Widget Customization](https://docs.libraryh3lp.com/basic-widget-customization.html)
- [Widget Installation](https://docs.libraryh3lp.com/putting-widget-on-page.html)
- [Mobile Features](https://docs.libraryh3lp.com/mobile.html)

# QuestionPoint

[Current boilerplate form template for customization] (https://github.com/NYULibraries/forms/blob/master/master_form.html) - preconfigured with the required QP options.

Example QP frontend, currently used for 'Ask-a-Librarian' form: <http://library.nyu.edu/ask/email.html>


