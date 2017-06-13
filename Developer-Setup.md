1. Clone The Project

`git clone <uuu>`

2. 

Although the app doesn't use ruby, build process requires haml rubygem installed.

You may need to install node.js first. 

`brew install node`

`sudo gem install haml -v 4.0.7` (Tested with haml 4.0.7: haml 5 will not work)

`sudo gem install compass`

`npm install`

`sudo npm install -g grunt`

`sudo npm install -g bower`

`bower install` 

If asked to specify a version of angular, install the latest version (This was last tested with 1.6.4)

`grunt serve --force` (to test if it's working). There may be errors, but as long as a browser opens to a blank page, you are ok.

3. Run your rails server on port 3000

rails s

4.  

`grunt serve --environment=UTA --host=QA --port=9914 --livereload=3573 --localhost=127.0.0.1:3000 --force`