## Requirements
* [WordPress](https://wordpress.org/) (4.8+)
* [Advanced Custom Fields](https://www.advancedcustomfields.com/) plugin
* [WP-CLI](https://wp-cli.org/)
* An [OTIS](https://otis.traveloregon.com/) account

## Installation steps

### 1. Install the plugin
The plugin can be installed manually by downloading an archive from Github to be extracted and placed in WP's `plugins` directory, or via Composer with a command similar to this:
```
composer require thinkshout/wp-otis "^1.0"
```

### 2. Configure data filters
WP-OTIS is configured via WordPress hooks that can be placed in a custom plugin or a theme. At minimum, you'll need to configure OTIS credentials.

#### Example usage of `wp_otis_rest_auth` hook
/*
* Set REST Auth params for OTIS API.
 */
add_filter( 'wp_otis_rest_auth', function ( $params ) {
	$params['username'] = ‘USERNAME GOES HERE';
	$params['password'] = ‘PASSWORD GOES HERE';
	return $params;
 } );

### 3. Activate WP-OTIS and run an initial import

`wp otis import` will trigger the initial import of POIs.