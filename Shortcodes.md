# Shortcodes

Centreforge comes pre-loaded with several handy shortcodes that you can use right away in your project.  I will list them all out below, but you can access many of them via the "Shortcodes" drop down button in the TinyMCE editor on any of your pages.

* [PDF Icon](#pdf-icon)
* [Bootstrap Columns](#bootstrap-columns)
* [Bootstrap Alerts](#bootstrap-alerts)
* [Bootstrap Media](#bootstrap-media)
* [List Groups](#list-groups)
* [Buttons](#buttons)
* [Modal Windows](#modal-windows)
* [Logged In Text](#logged-in-text)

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

### Bootstrap Alerts

Basic Example:

`[bs-alert type="success" dismissible="true"]Alert Content Here[/bs-alert]`

Bootstrap Alert Parameters:

| Parameter   | Description                                                                     | Required | Values                         | Default |
|-------------|---------------------------------------------------------------------------------|----------|--------------------------------|---------|
| type        | Wrap your text with one of the four contextual classes for basic alert messages | yes      | success, info, warning, danger | success |
| dismissable | Allow the view to "dismiss" or remove this alert.                               | yes      | true, false                    | false   |
| xclass      | Size of column on medium screens (greater than 992px)                           | optional | any text                       |         |
| data        | Data attribute and value pairs separated by a comma. Pairs separated by pipe    | optional | any text                       |         |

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

### Buttons

Basic Example:

`[button url="domain.com" class="primary" size=""]Button Text Here[/button]`

Parameters:

| Parameter | Description                       | Required | Values                                        | Default |
|-----------|-----------------------------------|----------|-----------------------------------------------|---------|
| url       | URL you want to link to           | yes      | any url                                       |         |
| class     | What type of button is this?      | yes      | default, primary, success, info, warning, danger, link | default|
| size      | What size of button               | yes      | lg, md, sm, xs                                | md      |
| style     | Custom CSS styles you wish to add | optional | any text                                      |         |

### Modal Windows

Basic Example:

`[modal button="Button Text" btnopenclass="success" title="This is the title" btncloseclass="warning" footer="Footer Text?" modalsize="" modalid="12"]Modal Text Here[/modal]`

Parameters:

| Parameter     | Description                                                                                 | Required | Values                                                 | Default       |
|---------------|---------------------------------------------------------------------------------------------|----------|--------------------------------------------------------|---------------|
| button        | The text of this button                                                                     | yes      | any text                                               | Click to Open |
| btnopenclass  | The class type of the open button                                                           | yes      | default, primary, success, info, warning, danger, link | default       |
| title         | Title text in the modal window                                                              | yes      | any text                                               |               |
| btncloseclass | The class type of the open button                                                           | yes      | default, primary, success, info, warning, danger, link | default       |
| footer        | Text in the footer of the modal window                                                      | optional | any text                                               |               |
| modalsize     | The size of the modal window                                                                | optional | default, large, small                                  | default       |
| modalid       | The ID of the modal window (must be unique if there are multiple modal windows on the page) | optional | any-text, no spaces allowed                            | modal-1       |

### Logged In Text

Basic Example:

`[loggedin no="I'm logged out"]Logged In people will see text here.[/loggedin]`

Parameters:

| Parameter | Description                               | Required | Values   | Default |
|-----------|-------------------------------------------|----------|----------|---------|
| no        | Text shown if user is logged out (public) | optional | any text |         |