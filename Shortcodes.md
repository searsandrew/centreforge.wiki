# Shortcodes

Centreforge comes pre-loaded with several handy shortcodes that you can use right away in your project.  I will list them all out below, but you can access many of them via the "Shortcodes" drop down button in the TinyMCE editor on any of your pages.

### PDF Icon

This appears to be broken at the moment.  (Issue #16)

### Bootstrap Columns

Basic Example:

    [bs-row]
        [bs-column md="6"]
           Column 1 Content
        [/bs-column]
        [bs-column md="6"]
           Column 2 Content
        [/bs-column]
    [/bs-row]

Bootstrap Column Parameters:

| Parameter | Description                                                                  | Required | Values      | Default |
|-----------|------------------------------------------------------------------------------|----------|-------------|---------|
| xs        | Size of column on extra small screens (less than 768px)                      | yes      | true, false | false   |
| sm        | Size of column on small screens (greater than 768px)                         | yes      | true, false | false   |
| md        | Size of column on medium screens (greater than 992px)                        | no       | any text    |         |
| lg        | Size of column on large screens (greater than 1200px)                        | no       | any text    |         |
| offset_xs | Offset on column on extra small screens                                      | optional | 1-12        | false   |
| offset_sm | Offset on column on small screens                                            | optional | 1-12        | false   |
| offset_md | Offset on column on medium screens                                           | optional | 1-12        | false   |
| offset_lg | Offset on column on large screens                                            | optional | 1-12        | false   |
| pull_xs   | Pull on column on extra small screens                                        | optional | 1-12        | false   |
| pull_sm   | Pull on column on small screens                                              | optional | 1-12        | false   |
| pull_md   | Pull on column on medium screens                                             | optional | 1-12        | false   |
| pull_lg   | Pull on column on large screens                                              | optional | 1-12        | false   |
| push_xs   | Push on column extra small screens                                           | optional | 1-12        | false   |
| push_sm   | Push on column small screens                                                 | optional | 1-12        | false   |
| push_md   | Push on column medium screens                                                | optional | 1-12        | false   |
| push_lg   | Push on column large screens                                                 | optional | 1-12        | false   |
| xclass    | Any extra classes you want to add                                            | optional | any text    | none    |
| data      | Data attribute and value pairs separated by a comma. Pairs separated by pipe | optional | any text    | none    |


### Bootstrap Media

Basic Example:

`[media list="FALSE" title="Hello" url="https://www.apple.com" img="link-to-my-image.jpg" horizontal="left" vertical="top" heading="1"]Media Object Content Here[/media]`

Media Parameters:

| Parameter  | Description                                                   | Required | Values             | Default |
|------------|---------------------------------------------------------------|----------|--------------------|---------|
| list       | Is this a list?                                               | no       | true, false        | false   |
| title      | The title of this media object                                | no       | any text           |         |
| url        | What should the image link to                                 | yes      | any url            | #       |
| img        | Link to the image                                             | yes      | any image url      | #       |
| horizontal | Should this image align to the left or the right of the text? | yes      | left, right        | left    |
| vertical   | How should this image align vertically next to the text?      | yes      | top, middle, right | top     |
| heading    | What size should the heading be?                              | yes      | 1, 2, 3, 4, 5, 6   | 4       |

### List Groups

Currently re-working list groups for 2.2.1

### Alerts

Basic Example:

`[bs-alert type="success"]Alert Content Here[/bs-alert]`

Parameters:

| Parameter   | Description                                    | Required | Values      | Default |
|-------------|------------------------------------------------|----------|-------------|---------|
| type        | What type of alert is this?                    | yes      | true, false | false   |
| dismissable | Is this a dismissable alert or not?            | yes      | true, false | false   |
| xclass      | Add any extra classes to this div              | no       | any text    |         |
| data        | Add any additional data-attributes to this div | no       | any text    |         |

## 