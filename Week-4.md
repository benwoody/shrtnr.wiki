# Week 4

### Be sure to email me your groups project idea and your lightning talk idea before class!

## Homework (due before next class):
* Add JSON endpoint to the LinksController
  - Add API endpoint for #show action
  - Expected return(contract):
`LinksController#show` or `Api::V1::LinksController#show`
```
{ "short_url": "http://shrt.nr/abc123",
  "long_url": "http://www.benwoodall.com",
  "clicks": 6,
  "user": {
      "name": "ben",
      "email": "mail@benwoodall.com"
   }
}
```
* Add JSON endpoint to the UsersController
  - Add API endpoint for #show action
  - Expected return(contract):
`UsersController#show` or `Api::V1::UsersController#show`
```
{
  "user": {
      "name": "ben",
      "email": "mail@benwoodall.com",
      "links" : [
         {
            "short_url": "http://shrt.nr/abc123",
            "long_url": "http://www.benwoodall.com",
            "clicks": 6
         },
         {
            "short_url": "http://shrt.nr/xyz789",
            "long_url": "http://www.google.com",
            "clicks": 3
          }
        ]
    }
}
```

* Create a way to regenerate the api_key in the settings page.
  - It should alert that this will obsolete previous keys

## Slides: 
[https://speakerdeck.com/benwoodall/uw-advanced-rails-week-4](https://speakerdeck.com/benwoodall/uw-advanced-rails-week-4)

## Videos:
[Video 1](https://www.dropbox.com/s/8x5ibdzmsud07nu/Meet%20Now%204-23-15%2C%206.03%20PM.mov?dl=0)
[Video 2](http://uweoconnect.extn.washington.edu/p5jx69s6hui/)

## Extra:
* [JSONlint](http://jsonlint.com/)
* [JSON-api](https://github.com/json-api/json-api)
* [JBuilder](https://github.com/rails/jbuilder)
