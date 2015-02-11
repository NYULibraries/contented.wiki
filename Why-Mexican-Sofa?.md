#Mexican-Sofa From a Developers and a Non-Developer's Viewpoint.

Mexican-Sofa provides a gem over rails for a CMS. The CMS is model and design out HTML using liquid , snippets and different sections for layouts and pages. It's a really good Application for doing all that.


##Developers Viewpoint.

### Why we should use it?

1. Really good application that runs over rails and we can share the password with other people and they can login and change the layout and page content and our rails application remains untouched. It's kind of a middle-ware for the front-end to the back-end (i.e. rails).
2. Gives us liquid, snippets, files and pages support.
3. Handles quite a lot of problems.

### Why we shouldn't use it?

1. If we already are working on rails then we can generate our own HTML pages using sass and coffee-script so why would we need middle-ware to combine our front-end and back-end. It'll just be more complicated to keep both things in cohesion. If we use this then I think for every modification would be the back-end route and we wouldn't open up our CMS much also the coffee-script and the sass is available on the CMS but to change we gotta modify the back-end anyway.

2. The page section of the CMS uses doesn't allow for any HTML code. Hence, it has to be pure text. which is a problem because we need to style stuff out or fill in using jquery or javascript but is not possible without the HTML tags.

3. If we want to use some tags or some dynamic content in body then we gotta create a seperate layout for that page which is not that big a deal  but there goes our modularity.


##Non-Developer's Viewpoint.

### Why we should use it?


1. Gives us access to all our content and lets us do things our own way.
2. Really nice design for an IDE tool Or for some it's a really good WYSIWYG feature.
3. Let's us code out our own stuff in snippets and Liquid template which someone can just use in layouts and the pages option is good for editing text.

### Why we shouldn't use it?

1. Kind of redundant cause we can just type out the stuff anywhere and anybody can copy paste it anywhere.
2. Does require some sort of coding for any sort of major change so difficult to maintain.
3 Can't use HTML code in Pages.
