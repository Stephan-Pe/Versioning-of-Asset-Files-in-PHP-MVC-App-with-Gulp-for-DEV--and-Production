# Versioning your CSS and JS in PHP MVC with [Gulp](https://gulpjs.com/)

### Create a function to make gulp rev-manifest.json accessible 

```php

namespace Core;

use Twig\Extension\AbstractExtension;
use Twig\TwigFunction;

class AssetExtension extends AbstractExtension
{
    private $manifest;
    private $dev;

    public function __construct($manifestPath, $dev = false)
    {
        $this->dev = $dev;
        if (file_exists($manifestPath)) {
            $this->manifest = json_decode(file_get_contents($manifestPath), true);
        }
    }

    public function getFunctions()
    {
        return [
            new TwigFunction('asset', [$this, 'getAssetPath']),
        ];
    }
     // returns the correct asset path, unhashed in dev mode and manifest with hashed name in production
    public function getAssetPath($file)
    {
        if ($this->dev) {
            return "/" . $file; // no hash in dev
        }
        return "/" . ($this->manifest[$file] ?? $file);
    }
}

```
## Tell Twig (in this example i am using twig as template engine, rendering HTML files to view) to use function

```php
        
        $env = $_SERVER['APP_ENV'] ?? 'prod';
        $dev = $env === 'dev';

        // echo "Environment in View: " . $env . "\n"; // debug the output if .env is available
        // exit;

        if ($twig === null) {
            $loader = new \Twig\Loader\FilesystemLoader(dirname(__DIR__) . '/App/Views');
            // $twig = new \Twig\Environment($loader);
            $twig = new \Twig\Environment($loader, [
                'cache' => $dev ? false : dirname(__DIR__) . '/cache/twig',
                'debug' => $dev
            ]);
            $twig->addExtension(new AssetExtension(dirname(__DIR__) . '/public/rev-manifest.json', $dev));
            if ($dev) {
                $twig->enableDebug();
            }
  ```
## After bundling make versioned files and write to rev-manifest with [gulp-rev](https://www.npmjs.com/package/gulp-rev) and [gulp-rev-delete-original](https://www.npmjs.com/package/gulp-rev-delete-original)

### [Gulp](https://github.com/Stephan-Pe/gulp_ES6) is implemented as type module in this case

```js
import gulp from "gulp";
import rev from "gulp-rev";
import revDel from "gulp-rev-delete-original";

const { dest } = gulp;

function gulpMakeVersion() {
  return gulp
    .src(["public/css/*.css", "public/js/main.min.js"], { base: "public" })
    .pipe(dest("public/"))
    .pipe(rev())
    .pipe(revDel()) //deletes original file
    .pipe(dest("public/"))
    .pipe(rev.manifest())
    .pipe(dest("public/"));
}

export default gulpMakeVersion;
```
## load assets in base HTML file. PHP will serve and Twig will load the right files if your setup is correct

For example main.min.js on dev-mode and main-randomHash.min.js on production mode

```html
	
	<link rel="stylesheet" type="text/css" href="{{ asset('css/styles.css') }}" />


	<script type="module" src="{{ asset('js/main.min.js') }}"></script>
	
```
## In your public folder there should be a rev-manifest after running gulpMakeVersion()

```json
{
  "css/styles.css": "css/styles-a11325ed23.css",
  "js/main.min.js": "js/main-a111c03865.min.js"
}
```
## package.json browser-sync in php development (If you run your App on a vhost url in xampp, mamp etc..., forcing https) [vhost example for linux](https://github.com/Stephan-Pe/Windows-to-Linux-lampp-stack). Replace mysite.test with your implemented URL 

```json
 "scripts": {
    "dev": "echo APP_ENV=dev > .env && cross-env NODE_ENV=dev gulp serve",
    "prod": "echo APP_ENV=prod > .env && cross-env NODE_ENV=prod gulp"
  }
  ```

### Browser sync can be set up to serve the page on your virtuall domain (mysite.test:3000). Your browser will block the page if you don't pass a valid certificate. Don't forget to watch PHP files, Browser-sync will notice the changes

```js
import browserSync from 'browser-sync';
export const bs = browserSync.create();

// initialize BrowserSync proxy 
export function serveFiles(done) {
    bs.init({
        proxy: "https://mysite.test", // virtual host address
        host: "mysite.test",
        open: "external",
        https: {
            key: "C:/xampp/apache/crt/mysite.test/server.key",
            cert: "C:/xampp/apache/crt/mysite.test/server.crt"
        }, 
        notify: false // Optional: removes the "Connected to BrowserSync" toast
    });
    done();
}
```
### In your index.php (the Router table) load the corresponding variables so that twig loades the right files

```php
// Set the application environment for dev/prod settings before all other settings
$envFile = file_exists(__DIR__.'/../.env') ? parse_ini_file(__DIR__.'/../.env') : [];
$_SERVER['APP_ENV'] = $envFile['APP_ENV'] ?? 'prod';
// after secure session start you can
// Load .env if exists (for local switching)
$envFile = file_exists(__DIR__.'/../.env') 
    ? parse_ini_file(__DIR__.'/../.env')
    : [];

// Determine environment
$appEnv = $_SERVER['APP_ENV'] 
    ?? $envFile['APP_ENV'] 
    ?? 'prod'; // fallback

define('APP_ENV', $appEnv);

// Create dev flag
$dev = APP_ENV === 'dev';
```
### The .env file in root directory

```
APP_ENV=prod  

```
Happy coding 🤓