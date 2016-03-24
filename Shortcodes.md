# Shortcodes

Centreforge comes pre-loaded with several handy shortcodes that you can use right away in your project.  I will list them all out below, but you can access many of them via the "Shortcodes" drop down button in the TinyMCE editor on any of your pages.

### PDF Icon

This appears to be broken at the moment.  (Issue #16)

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
