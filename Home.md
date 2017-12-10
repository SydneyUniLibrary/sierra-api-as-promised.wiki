# sierra-api-as-promised

sierra-api-as-promised implements access to Sierra API versions 4 and 5.




## Sierra API version 4

* [[The Acquisitions API|v4 Acquisitions API]]
* [[The Authority API|v4 Authority API]]
* [[The Bib API|v4 Bib API]]
* [[The Branch API|v4 Branch API]]
* [[The Info API|v4 Info API]]
* [[The Item API|v4 Item API]]
* [[The Orders API|v4 Orders API]]
* [[The Patron API|v4 Patron API]]




## Sierra API version 5

* [[The Acquisitions API|v5 Acquisitions API]]
* [[The Authority API|v5 Authority API]]
* [[The Bib API|v5 Bib API]]
* [[The Branch API|v5 Branch API]]
* [[The Info API|v5 Info API]]
* [[The Item API|v5 Item API]]
* [[The Orders API|v5 Orders API]]
* [[The Patron API|v5 Patron API]]




## API design

See [[API design]]




## Authentication and bearer tokens

sierra-api-as-promised will take care of authenicating using `SIERRA_API_KEY` and `SIERRA_API_SECRET`
and obtaining a bearer token on your behalf. It will do this when you make the first API call.
It will reuse the bearer token until it expires, typically after 1 hour.
After the bearer token expires, the next API call will reauthenticate and obtain a new bearer token.




## Promises

sierra-api-as-promised uses [request-promise-any](https://github.com/request/request-promise-any) to make the Sierra API requests. request-promise-any in turn uses [promise-any](https://github.com/kevinbeaty/any-promise) to control which Promise library will be used. By default, the native ES6 promise library is used. By other Promise libraries, such as [bluebird](http://bluebirdjs.com/) can be used. [The promise-any documentation](https://github.com/kevinbeaty/any-promise) shows how to use a specific Promise library.