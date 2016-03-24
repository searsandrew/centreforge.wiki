# Bootstrap

Centreforge comes pre-loaded with the latest version [Twitter Bootstrap 3](http://getbootstrap.com/) (We may add Bootstrap 4 in the future). We include the entire bootstrap library with our build including all of the CSS, Javascript, and add-ons so that you can utilize everything in your builds.

### Custom Bootstrap CSS

For those who like to alter their bootstrap CSS using the [Bootstrap Customizer](http://getbootstrap.com/customize/), fear not, for we have built a SASS compiler directly into our core theme utilizing WordPress' updated Theme Customizer API where you can change some of the main color's of your bootstrap build on-the-fly, directly within WordPress.  Right now we are only including the basic colors, but we are planning to add font sizes in the very near future!

To customize your CSS build within WordPress, navigate to Appearance > Customize in your WordPress admin section, then click on the "Colors" menu to reveal a list of colors that you can modify and compile.  
* Background Color
* Text Color
* Link Color
* Brand Primary
* Brand Success
* Brand Info
* Brand Warning
* Brand Danger

** Do Note that after you click save, it does take a few seconds to run the compiler.  Be patient and let the saving spinner complete before leaving the page to ensure everything finishes compiling.

### Load your own Bootstrap
Some of you may wish to strip out many of the JavaScript and CSS components manually and load in your own.  That's fine, no offense taken ;), we've enqueued the bootstrap CSS and JS in our functions file so you can easily deregister the files in your child theme and load in your own.

Here's what our code looks like:
    
    wp_register_style('bootstrapcss', get_template_directory_uri().'/css/bootstrap.min.css',false,'3.3.6','all');
    wp_enqueue_style('bootstrapcss');
    
    wp_register_script('bootstrapjs', 'https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js', array('jquery'),'3.3.5', true ); 
    wp_enqueue_script('bootstrapjs');

If you wish to remove our styles and / or scripts add this line of code to your functions.php file before registering your own:

    wp_dequeue_style( 'bootstrapcss' );
    wp_deregister_style( 'bootstrapcss' );

    wp_dequeue_script( 'bootstrapjs' );
    wp_deregister_script( 'bootstrapjs' );