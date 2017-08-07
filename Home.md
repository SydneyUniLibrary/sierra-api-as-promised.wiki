# sierra-api-as-promised

sierra-api-as-promised implements access to Sierra API version 4.




## Sierra API version 4

You can access Sierra API version 4 via `require('@sydneyunilibrary/sierra-api-as-promised').v4`.

* [[The Acquisitions API|v4 Acquisitions API]]
* [[The Authority API|v4 Authority API]]
* [[The Bib API|v4 Bib API]]
* [[The Branch API|v4 Branch API]]
* [[The Info API|v4 Info API]]
* [[The Item API|v4 Item API]]
* [[The Orders API|v4 Orders API]]
* [[The Patron API|v4 Patron API]]




## API design

See [[API design]]




## Promises

sierra-api-as-promised uses [request-promise-any](https://github.com/request/request-promise-any) to make the Sierra API requests. request-promise-any in turn uses [promise-any](https://github.com/kevinbeaty/any-promise) to control which Promise library will be used. By default, the native ES6 promise library is used. By other Promise libraries, such as [bluebird](http://bluebirdjs.com/) can be used. [The promise-any documentation](https://github.com/kevinbeaty/any-promise) shows how to use a specific Promise library.