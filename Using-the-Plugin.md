## A cron listing to run every 15 minutes

```
0,15,30,45 * * * * cd /var/www/ocva/web && wp otis import --all 2>&1
```

## Filters to set up and modify the plugin usage

```
/*
* Set REST Auth params for OTIS API.
 */
add_filter( 'wp_otis_rest_auth', function ( $params ) {
	$params['username'] = ‘USERNAME GOES HERE';
	$params['password'] = ‘PASSWORD GOES HERE';
	return $params;
 } );
/**
 * Alter filter params for OTIS API to limit the API to events or deals.
 */
add_filter( 'wp_otis_listings', function ( $params ) {
	$params['type'] = 'Events|Deals';
	$params['set'] = 'toonly';
	$params['region'] = 'Oregon Coast';
	return $params;
} );

```