## Config page

Enter these Mastodon handles and click somewhere else. Check, if you get the expected response (wording not exact, check semantics i.e. meaning) listed:

| Mastodon handle                                | Expected warning/error/response                              | Reason                              |
|:-----------------------------------------------|:-------------------------------------------------------------|:------------------------------------|
| `` (empty)                                     | Warning: "Please enter a Mastodon handle."                   | initial state when first installed  |
| `username`                                     | Error: "Invalid Mastodon handle."                            | syntax check                        |
| `rugk@example.com`                             | Error: "Entered server is no Mastodon instance"              | Mastodon server verification        |
| `test@mastodon.social/test`                    | Error: "Entered server is no Mastodon instance"              | Mastodon server verification        |
| `invalidusername4235345345345@mastodon.social` | Error: "Entered Mastodon user does not exist on that server" | Mastodon user verification          |
| `bla@http.badssl.com`                          | Error: "Mastodon server could not be contacted"              | Network error (HTTPS requirement)   |
| `bla@samefakedomain.example`                   | Error: "Mastodon server could not be contacted"              | Network error (DNS)                 |
| `test@httpstatuses.com/500`                    | Error: "Verification failed"                                 | Server error (HTTP 500/server down) |
| `test@httpstatuses.com/400`                    | Error: "Verification failed"                                 | Server error (HTTP 400 Bad Request) |
| `test@httpstatuses.com/200`                    | Error: "Verification failed"                                 | Server error (no JSON response)     |
| `rugk_testing@mastodon.social`                 | No error                                                     | valid testing account               |
| `rugk@social.wiuwiu.de`                        | No error                                                     | valid account                       |

## Redirects

**Prerequirement:** Setup a valid Mastodon handle in the config.

TODO  
