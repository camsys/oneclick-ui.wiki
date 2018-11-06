## 1. Clone The Project
```
git clone https://github.com/camsys/oneclick-ui.git
```

## 2. Install Dependencies
`cd oneclick-ui` All the following commands should be run from the root of the project directory

`brew install node@8` Later versions can interfere with running Grunt.

`sudo gem install haml -v 4.0.7` (Tested with haml 4.0.7: haml 5 will NOT work)

`sudo gem install compass`

`npm install`

`sudo npm install -g grunt`

`sudo npm install -g bower`

`bower install` 

If asked to specify a version of angular, install the latest version (This was last tested with 1.7.5)

## 3. Run your rails server on port 3000

```
rails s
```

## 4.  Grunt Serve
```
grunt serve --environment=UTA --host=QA --port=9914 --livereload=3573 --localhost=127.0.0.1:3000 --force
```
### Explanation of Terms
* environment: determines which brand to use e.g., UTA, GTC, etc.
* host: use QA for local testing
* port: which port should the front-end be served from?
* localhost: the location of your backend server
* force: ignore warnings
