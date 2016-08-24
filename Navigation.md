**Please Note:** *We are rebuilding the Prebuilt Nav Headers to be 100% Customizer friendly*.

Centreforge uses a [Walker](https://codex.wordpress.org/Class_Reference/Walker) to build up a Bootstrap friendly navigation out of the box. By default Centreforge comes with three prebuilt nav menus. These menus are; standard, fixed, and top. They have a configuration available to be the default color or inverse. 

## Customizer
Using the Nav Walker is easy, simply select the nav you want to use in the WordPress customizer. You can add a logo to the brand by uploading the logo in the customizer as well. If you do not upload a logo, the Navigation will default to using your site name in place of the branding.

## Custom Nav Walker
You can add a custom Nav Walker by duplicating the `nav-bootstrap.php` file in your child theme to fit your needs. See the WordPress documentation on Walkers for Syntax specifications. We recommend renaming the child theme version, the Customizer will auto-detect the new Nav file and include it in your navigation options. You can, however, keep the name the same and it will gracefully follow the default WordPress Parent-Child theme relationship.