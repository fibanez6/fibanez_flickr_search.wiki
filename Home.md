# Fibanez Flickr Search

This project is a small Angular project (v1.4.8) to search for images on Flickr.

[Live](http://angular.fibanez.com/flickrSearch/#/)

## Technologies:  
* NodeJS v0.12.7  
* Bootstrap v3.3.6  
* Angular v1.4.8  
* Bower v1.6.5  
* Grunt v0.4.5  

## How to install it
    npm install
    bower install

## Add your Flickr API key

Add your Flickr API key in [/flickrSearch/services/flickr-services.js](https://github.com/fibanez6/fibanez_flickr_search/blob/master/flickrSearch/services/flickr-services.js#L9), where:

    self.api_key = "put_api_key";

## How to run it  
    grunt run-dev  -> Development 
or 

    grunt run-prod -> Production

## Browser  

Got to:  

    http://localhost:3000/flickrSearch/#/


[git]: http://git-scm.com/
[bower]: http://bower.io
[npm]: https://www.npmjs.org/
[node]: http://nodejs.org
[protractor]: https://github.com/angular/protractor
[jasmine]: http://jasmine.github.io
[karma]: http://karma-runner.github.io
[travis]: https://travis-ci.org/
[http-server]: https://github.com/nodeapps/http-server