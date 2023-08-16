# **Configuration**
The configuration of the "laravel-g4t-swagger-auto-generate" package plays a crucial role in defining how your API documentation is generated. The swagger.php configuration file, located in the config directory of the package, offers various options to customize the behavior of the Swagger documentation generation process. Let's dive into the available configuration options:


// config/swagger.php

    /*
    |--------------------------------------------------------------------------
    | API Title
    |--------------------------------------------------------------------------
    |
    | The title of your API documentation.
    |
    */

    'title' => 'My Laravel API Documentation',

    /*
    |--------------------------------------------------------------------------
    | API Version
    |--------------------------------------------------------------------------
    |
    | The version of your API.
    |
    */

    'version' => '1.0',

    /*
    |--------------------------------------------------------------------------
    | Base Path
    |--------------------------------------------------------------------------
    |
    | The base path of your API endpoints.
    |
    */

    'base_path' => '/api',

    /*
    |--------------------------------------------------------------------------
    | API Routes
    |--------------------------------------------------------------------------
    |
    | Define the routes that you want to include in the Swagger documentation.
    | You can use wildcards and route names to specify routes.
    |
    */

    'routes' => [
        'api/*', // Include all routes under the 'api' middleware group
    ],

    /*
    |--------------------------------------------------------------------------
    | API Information
    |--------------------------------------------------------------------------
    |
    | Additional information about your API, such as contact information and
    | description. This will be displayed in the Swagger documentation.
    |
    */

    'info' => [
        'contact' => [
            'email' => 'contact@example.com',
        ],
        'description' => 'This is an API documentation for the My Laravel API.',
    ],

    /*
    |--------------------------------------------------------------------------
    | Security Definitions
    |--------------------------------------------------------------------------
    |
    | Define security schemes for your API. You can use apiKey, basicAuth, etc.
    |
    */

    'security' => [
        'apiKey' => [],
    ],

    // ...other configuration options


In this configuration file, you can modify the 'title', 'version', 'base_path', and 'routes' options to fit your project's specifics.
 
Additionally, the 'info' section allows you to provide contact information and a description that will be displayed in the Swagger documentation.

The 'security' section enables you to define security schemes if required.

Remember to tailor the configuration settings to your project's requirements and consider adding explanatory comments for each option to guide users and contributors effectively.




