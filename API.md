# Routes

| URLs                           | Method | Info                                                |
| :----------------------------- | :----- | :-------------------------------------------------- |
| `/`                            | GET    | home : display API documentation                    |
| `/user`                        | GET    | Get user API doc                                    |
| `/user/all`                    | GET    | Get all users list                                  |
| `/user/all/{params}`           | GET    | Get users list with params                          |
| `/user/{id}`                   | GET    | Get user {id} details                               |
| `/user/{id}`                   | DELETE | Delete user {id}                                    |
| `/user/{id}`                   | PUT    | Create user {id}                                    |
| `/user/{id}`                   | POST   | Edit user {id}                                      |
| `/site`                        | GET    | Get site API doc                                    |
| `/site/all`                    | GET    | Get sites list                                      |
| `/site/all/{params}`           | GET    | Get sites list with params                          |
| `/site{id}`                    | Get    | Get the site's feed link                            |
| `/site{id}`                    | DELETE | Delete the site's feed link                         |
| `/site{id}`                    | PUT    | Add new feed link                                   |
| `/news`                        | GET    | Get news API doc                                    |
| `/news/all`                    | GET    | Get news API doc                                    |
| `/news/{site}/{params}`        | GET    | Get all news with params (pagination, etc...)       |
