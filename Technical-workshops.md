## Workshop 0: API shortcuts and alternatives

* [IFTTT](https://ifttt.com/)
* [import.io](https://import.io/)
* [Kimono](https://www.kimonolabs.com/) - turn websites into structured APIs
* [Temboo](https://www.temboo.com/)
* [Zapier](https://zapier.com)
* [itDuzzit](http://cloud.itduzzit.com/)
* [Yahoo pipes](https://pipes.yahoo.com/pipes/)

Use one of the above tools to obtain some data or create a system that somehow changes your perspective on something in your life / the world.

## Workshop 1: accessing APIs

* Tools
  * [Basic unix commands](http://www.webmonkey.com/2010/02/learn_enough_unix_for_your_resume/#Basic_Commands)
  * [Chrome extension for viewing JSON](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc?hl=en)
  * [p5.js](http://p5js.org)
  * [jQuery](http://jquery.com/download/)
  * [node](http://nodejs.org)
  * [servi](https://github.com/antiboredom/servi.js) - [documentation](https://github.com/antiboredom/servi.js/wiki) 
* Tutorials
  * [Running a local http server](https://github.com/shiffman/The-Nature-of-Code-JTerm-2015/wiki/Local-Server-Tutorial)
  * [Loading data client-side with AJAX](https://github.com/lmccart/p5.js/wiki/Loading-external-files:-AJAX,-XML,-JSON)
  * [Instagram API how-to](https://github.com/robynitp/networkedmedia/wiki/Instagram-API-How-to)
* Examples
  * [basic callback (setTimeout)](https://github.com/lmccart/itp-critical-apis/blob/master/Using_APIs/00_callback_setTimeout.html)
  * [p5.js AJAX examples](https://github.com/lmccart/itp-critical-apis/tree/master/Using_APIs/01_ajax_p5_examples)
  * [jQuery AJAX examples](https://github.com/lmccart/itp-critical-apis/tree/master/Using_APIs/02_ajax_jquery_examples)
  * [servi API examples](https://github.com/lmccart/itp-critical-apis/tree/master/Using_APIs/03_servi_api_examples)
  * [servi general examples](https://github.com/lmccart/itp-critical-apis/tree/master/Using_APIs/04_servi_general_examples)
  * [node.js API examples](https://github.com/lmccart/itp-critical-apis/tree/master/Using_APIs/05_nodejs_api_examples)


## Workshop 2: web scraping
* Documentation
  * [node.js](https://nodejs.org/)
  * [cheerio](https://github.com/cheeriojs/cheerio) - jQuery-like HTML parsing node.js module
  * [request](https://www.npmjs.com/package/request) - node.js module for loading HTML
  * [mapbox.js](https://www.mapbox.com/mapbox.js/api/v2.1.8/)
  * [leaflet.js](http://leafletjs.com/)
  * [servi.js](https://github.com/antiboredom/servi.js/wiki) - framework for node.js apps
* Examples
  * [cheerio basic extraction](https://github.com/lmccart/itp-critical-apis/tree/master/02_Scraping/00_cheerio_simple/server.js)
  * [ITP - scraping 1](https://github.com/lmccart/itp-critical-apis/tree/master/02_Scraping/01_cheerio_request_itp/server.js)
  * [ITP - scraping 2](https://github.com/lmccart/itp-critical-apis/blob/master/02_Scraping/02_cheerio_request_itp2/server.js)
  * [ITP - scraping multiple pages](https://github.com/lmccart/itp-critical-apis/blob/master/02_Scraping/03_cheerio_request_multiple_itp/server.js)
  * [Craigslist - scraping 1](https://github.com/lmccart/itp-critical-apis/blob/master/02_Scraping/04_cheerio_request_craigslist/server.js)
  * [Craigslist - scraping multiple pages](https://github.com/lmccart/itp-critical-apis/blob/master/02_Scraping/05_cheerio_request_multiple_craigslist/server.js)
  * [Craigslist - store in db](https://github.com/lmccart/itp-critical-apis/blob/master/02_Scraping/06_cheerio_request_database/server.js)
  * [Craigslist - store in db 2](https://github.com/lmccart/itp-critical-apis/blob/master/02_Scraping/07_cheerio_request_database2/server.js)
  * [Craigslist - visualize with p5](https://github.com/lmccart/itp-critical-apis/blob/master/02_Scraping/08_cheerio_request_db_p5)
  * [Craigslist - visualize with mapbox.js](https://github.com/lmccart/itp-critical-apis/tree/master/02_Scraping/09_cheerio_request_mapbox)

## Workshop 3: intro to Heroku and Express

* Documentation
  * [Getting started with Heroku](https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction)
* Examples
  * [Hello world servi](https://github.com/lmccart/itp-critical-apis/tree/master/03_heroku_examples/00_servi_helloworld)
  * [Hello world express](https://github.com/lmccart/itp-critical-apis/tree/master/03_heroku_examples/01_express_helloworld)
  * [Sam Slover RESTful API demo code and notes](https://github.com/sslover/restful-api-node-express-mongodb-heroku-boilerplate)

## Workshop 4: working with Arduino
* Download [Arduino IDE](http://www.arduino.cc/)
* [Getting started](http://www.arduino.cc/en/Guide/ArduinoYun) with Arduino Yun
* [Getting started video tutorial](https://www.youtube.com/watch?v=9-hPhWHWnvs)
* ITP networks are a little tricky, here are instructions for [how to connect to itpsandbox](http://help.itp.nyu.edu/floor/wifi). Follow the directions under "Connecting to itpsandbox from a device that has no graphical interface".
* [Tutorial: setting up a pressure sensor](https://www.sparkfun.com/tutorials/389)
* [Tutorial: reseting an unresponsive Arduino Yun](http://playground.arduino.cc/Hardware/Yun#restoring_a_yun)
* Examples
  * [random blink server](https://github.com/lmccart/itp-critical-apis/tree/master/04_Arduino_Yun/00_get_value)
  * [pressure sensor send](https://github.com/lmccart/itp-critical-apis/tree/master/04_Arduino_Yun/01_set_value)
  * [pressure sensor send and visualize](https://github.com/lmccart/itp-critical-apis/tree/master/04_Arduino_Yun/02_set_value_p5)