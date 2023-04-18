Summary of Divless HTML format :
- Replace angle brackets `<>` with square brackets `[]` for opening tag, for example `<form>` would be `[form`
- For `<div>` tag specifically, the tag name is discarded. So `<div>` would be `[`. That's why the name of this format is DivlessHTML.
- Replace closing tag with `]`, for example `</form>` to `]`.
- A singleton tags would be simply wrapped in square brackets `[]`, for example `<br/>` would be `[br]`.
- Is not a complete replacement of HTML format. You can mix DivlessHTML with HTML format.

# Tag short name
It is recommended to use shortname as a replacement for tag name to make it shorter. Below is a list for HTML tag short name and inline CSS property short name.

## HTML Shortname
| HTML Tag | Shortname |
| --- | --- |
| video	 | v |
| audio	 | au |
| button	 | btn |
| canvas	 | can |
| input	 | in |
| span	 | s |
| label	 | l |
| textarea	 | t |
| select	 | sel |
| option	 | opt |

Examples : 
```
<video contols></video> 
<button>Some text</button>

can be written as ...

[v controls]
[btn "Some text"]
```
## Inline CSS Shortname
Common properties :

| CSS Property | Shortname |
| --- | --- |
| padding	 | p |
| padding-left	 | pl |
| padding-top	 | pt |
| padding-right	 | pr |
| padding-bottom	 | pb |
| margin	 | m |
| margin-left	 | ml |
| margin-top	 | mt |
| margin-right	 | mr |
| margin-bottom	 | mb |
| text-decoration	 | td |
| text-transform	 | tt |
| font-family	 | ff |
| font-size	 | fs |
| font-style	 | ft |
| font-weight	 | fw |
| text-align	 | ta |
| white-space	 | ws |
| float	 | f |
| overflow	 | ov |
| min-width	 | mw |
| min-height	 | mh |
| max-width	 | Mw |
| max-height	 | Mh |
| width	 | w |
| height	 | h |
| display	 | d |
| visibility	 | vis |
| opacity	 | op |
| color	 | col |
| background	 | bg |
| border-radius	 | rad |
| border	 | bor |
| position	 | pos |
| z-index	 | z |
| top	 | t |
| left	 | l |
| right	 | r |
| bottom	 | b |
| line-height	 | lh |

Flexbox and grid related properties :

| CSS Property | Shortname |
|---|---|
| grid-template-rows	 | rows |
| grid-template-columns	 | cols |
| grid-gap	 | Gap |
| grid-column-start	 | col-start |
| grid-column-end	 | col-end |
| grid-row-start	 | row-start |
| grid-row-end	 | row-end |
| align-items | ali |
| align-self | als |
| justify-content | jt |

Example : 
```
<button style="display:block;background:red;">Some text</button>

can be shortened to ...

[btn {d:block;bg:red;} "Some text"]
```

# Example
Here's a fully written example of Divless HTML format :
```html
[ {d:inline-block}
  Inspect Day :
  [ @js-today-mission {d:inline-block}
    [a href='https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Abukupujian2.blogspot.com&hl=en'
      (already done)
    ]
  ]
  [btn {ml:1rem} .clickable data-callback="daily-mission-open-5-tab"
    Open 5 tab
  ]
  [btn {ml:1rem} .clickable data-callback='mark-done-daily-mission' .js-btn-daily-inspect
    Mark as done
  ]
  [btn {ml:1rem} .clickable data-callback='mark-done-yesterday-daily-mission' .js-btn-daily-inspect
    Mark as yesterday
  ]
  [btn {mb:.5rem} data-callback="clear-task" .clickable
    Clear Task
  ]
  
  [
    [btn .clickable data-callback="lengkapi-deskripsi" {mb:.5rem}
      Lengkapi Deskripsi [s .js-task-counter data-key='deskripsi' '0'] out of 10
    ]
    [btn .clickable data-callback="lengkapi-kategori" {mb:.5rem}
      Lengkapi Kategori [s .js-task-counter data-key='kategori' '0'] of 10
    ]
    [btn .clickable data-callback="lengkapi-video" {mb:.5rem}
      Lengkapi Video [s .js-task-counter data-key='video' '0'] of 5
    ]
    [btn .clickable data-callback="verify-chord" {mb:.5rem}
      Verify Chord 
    ]
    [btn .js-task-counter data-key='verify-chord' '0' .clickable data-callback='verify-chord-counter'] of 10
  ]
  
  
]
```

Converted to HTML
```
<div style="display:inline-block;">
  Inspect Day :
  <div id="js-today-mission" style="display:inline-block;">
    <a href='https://search.google.com/search-console/performance/search-analytics?resource_id=sc-domain%3Abukupujian2.blogspot.com&hl=en'>
      (already done)
    </a>
  </div>
  <button class="clickable" data-callback="daily-mission-open-5-tab" style="margin-left:1rem;">
    Open 5 tab
  </button>
  <button class="clickable js-btn-daily-inspect" data-callback='mark-done-daily-mission' style="margin-left:1rem;">
    Mark as done
  </button>
  <button class="clickable js-btn-daily-inspect" data-callback='mark-done-yesterday-daily-mission' style="margin-left:1rem;">
    Mark as yesterday
  </button>
  <button class="clickable" data-callback="clear-task" style="margin-bottom:.5rem;">
    Clear Task
  </button>
  
  <div>
    <button class="clickable" data-callback="lengkapi-deskripsi" style="margin-bottom:.5rem;">
      Lengkapi Deskripsi <span class="js-task-counter" data-key='deskripsi'>0</span> out of 10
    </button>
    <button class="clickable" data-callback="lengkapi-kategori" style="margin-bottom:.5rem;">
      Lengkapi Kategori <span class="js-task-counter" data-key='kategori'>0</span> of 10
    </button>
    <button class="clickable" data-callback="lengkapi-video" style="margin-bottom:.5rem;">
      Lengkapi Video <span class="js-task-counter" data-key='video'>0</span> of 5
    </button>
    <button class="clickable" data-callback="verify-chord" style="margin-bottom:.5rem;">
      Verify Chord 
    </button>
    <button class="js-task-counter clickable" data-key='verify-chord' data-callback='verify-chord-counter'>0</button> of 10
  </div>
  
  
</div>
```