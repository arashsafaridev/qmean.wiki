# QMean shortcodes
QMean has 2 shortcodes. One for showing search form and the other for Did You Mean suggestion.

## Search field shortcode
`[qmean ...options...]`
### Options
- **areas**: comma separated areas: posts_title, posts_excerpt, posts_content, terms, posts_metas
- **post_types**: comma separated post_types
- **icon**: yes, no
- **placeholder**: any text you want
- **button_bg**: CSS color like #1a1a1a
- **button_height**: number with unit like 40px, 3rem, 20% or ...
- **button_width**: number with unit like 40px, 3rem, 20% or ...
- **button_text**: text of the button
- **form_class**: any class, sperate with spaces like "form-wrapper form-contact"
- **input_class**: any class, sperate with spaces like "form-control form-control-sm"
- **button_class**: any class, sperate with spaces like "btn btn-sm"
- **form_style**: CSS stlye like "padding: 0 0 15px 0; background-color:#1a1a1a"
- **input_style**: CSS stlye like "padding: 0 0 15px 0; background-color:#1a1a1a"
- **button_style**: CSS stlye like "padding: 0 0 15px 0; background-color:#1a1a1a"

#### Example:
`[qmean areas="posts_title, post_metas" post_types="post, product" icon="yes" placeholder="Type to search" button_bg="#1a1a1a" button_height="40px" button_width="40px" form_class="" input_class="" button_class=""  form_style="" input_style="" button_style=""]`


## Did you mean shortcode
`[qmean-dym ...options...]`
### Options
- wrapper_class: the CSS class of the box wrapper
#### Example
`[qmean-dym wrapper_class=""]`