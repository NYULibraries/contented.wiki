This page briefly describes tools and widgets to be used within the NYU Libraries website, some are also further detailed on the [[APIs]] page.

## BobCat embeddable search widget

Allows us to embed the tabbed search box of the Libraries' central search interface, BobCat. The configuration is central and so the various sites using this widget will not have to individually update their embed when the central config is updated.

### API output

#### Option: `JavaScript`

This is the best option for the NYU Libraries website. Since we use a static page generator we can't use the dynamic include script, and using static HTML is not ideal because it will not update when the central config is updated.

##### Example

###### Output

```
<script type="text/javascript" charset="utf-8" src="https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true&format=embed_html_js"></script><noscript><a href="https://web1.library.nyu.edu/bobcat/embed?disp_select_view=NYU&disp_default_tab=all&disp_show_limit_to=true&disp_embed_css=true">Bobcat Embedded Search Box</a></noscript>
```

### Styling options

The JavaScript embed can be fully stylized with CSS. There is even an option to get the widget without any styling by adding `&disp_embed_css=false` to the end of the query string.

### Related links

- [BobCat embeddable search widget generator](https://web1.library.nyu.edu/bobcat/)
- [Source Code](https://github.com/nyulibraries/bess)
- [Wiki](https://github.com/nyulibraries/bess/wiki)
