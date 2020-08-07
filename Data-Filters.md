

## Filters to set up and modify the plugin usage

```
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