## Config page

Enter these Mastodon handles and click somewhere else. Check, if you get the expected response (wording not exact, check semantics i.e. meaning) listed:

| Mastodon handle                | Expected warning/error/response                              | Reason                              |
|:-------------------------------|:-------------------------------------------------------------|:------------------------------------|
| `` (empty)                     | Warning: "Please enter a Mastodon handle."                   | initial state when first installed  |
| `username`                     | Error: "Invalid Mastodon handle."                            | syntax check                        |
| `@chaos.social`                | Error: "Invalid Mastodon handle."                            | syntax check (empty username)       |
| `rugk@`                        | Error: "Invalid Mastodon handle."                            | syntax check (empty server)         |
| `rugk@example.com`             | Error: "Entered server is no Mastodon instance"              | Mastodon server verification        |
| `test@mastodon.social/test`    | Error: "Entered server is no Mastodon instance"              | Mastodon server verification        |
| `iNA5gz7@mastodon.social`      | Error: "Entered Mastodon user does not exist on that server" | Mastodon user verification          |
| `bla@http.badssl.com`          | Error: "Mastodon server could not be contacted"              | Network error (HTTPS requirement)   |
| `bla@samefakedomain.example`   | Error: "Mastodon server could not be contacted"              | Network error (DNS)                 |
| `test@https://httpbin.org/status/500`    | Error: "Verification failed"                                 | Server error (HTTP 500/server down) |
| `test@https://httpbin.org/status/400`    | Error: "Verification failed"                                 | Server error (HTTP 400 Bad Request) |
| `test@https://httpbin.org/status/200`    | Error: "Verification failed"                                 | Server error (no JSON response)     |
| `rugk_testing@mastodon.social` | No error                                                     | valid testing account               |
| `rugk@chaos.social`        | No error                                                     | valid account                       |

Note some server requests may take some time, so the old error is shown in the meantime, that is about to be expected for now.

## Redirects

**Prerequirement:** Setup a valid Mastodon handle in the config.

The examples below are written for the account `rugk_testing@mastodon.social`. In your test, only the server URLs may be different.

### Mastodon

#### Follow

1. Go to https://mastodon.social/@Gargron/100114728075404707.
2. Click "Follow" button.
3. **Expected:** You get redirected to `https://mastodon.social/authorize_interaction?uri=Gargron@mastodon.social` (eventually after login):  
  ![](mastoRedirectFollow.png)
  
#### Interact

1. Go to https://mastodon.social/@Gargron/100114728075404707.
2. Click either the "Reply", "Boost" or "Fav" button.
3. **Expected:** You get redirected to `https://mastodon.social/web/statuses/100114728075404707` (eventually after login):  
  ![](mastoRedirectInteract.png)

**In addition**:
* Do check the same with (ref [#71](https://github.com/rugk/mastodon-simplified-federation/issues/71))…
  * https://types.pl/@emacsomancer/108431355656120911 (a custom fork of Mastodon)
  * https://mellified.men/@srol/108472559455355925 (unauthenticated API access to toots disabled)

#### In both cases

…try a right-click on an empty page. **Expected:** You should not be able to navigate back.

### GNU Social

**Note:** This is currently quite unreliable, as GNUSocial instances often do not trigger a redirect, but actually often open a popup on the site itself, where you are supposed to enter your ID.
Unfortunately, this is not yet supported by this add-on.
As a workaround, you can try opening the "Subscribe" button (link) in a new tab.

1. Go to https://gnusocial.no/rms.
2. Click on the "subscribe" button at the top right:  
  ![](gnuSocialSubscribe.png)
3. **Expected:** You get redirected to `https://mastodon.social/authorize_interaction?uri=rms@gnusocial.no` (eventually after login):  
  ![](gnuSocialRedirectFollow.png)
4. (test for [`e2c4dd0b`](https://github.com/rugk/mastodon-simplified-federation/commit/e2c4dd0b158d89bd38014e17dccb0daf7df2388f)) Click the back button of your browser.  
    **Expected:** You should be at https://gnusocial.no/rms again.

### Pleroma

#### Follow from user page

1. Go to https://pl.vinzv.space/users/vinzv.
2. Click on the "Remote follow" button.
3. **Expected:** You get redirected to `https://mastodon.social/authorize_interaction?uri=vinzv@pl.vinzv.space` (eventually after login).
4. (test for [`e2c4dd0b`](https://github.com/rugk/mastodon-simplified-federation/commit/e2c4dd0b158d89bd38014e17dccb0daf7df2388f)) Click the back button of your browser.  
    **Expected:** You should be at https://pl.vinzv.space/users/vinzv again.

#### Follow from foreign page

1. Go to https://fediverse.network/fediverse.network.
2. Click on “Follow changes at @fediversenetwork@fediverse.network”:  
   ![](pleromaFediverseNetworkFollow.png)
3. **Expected:** You get redirected to `https://mastodon.social/authorize_interaction?uri=fediversenetwork@fediverse.network`
4. (test for [`e2c4dd0b`](https://github.com/rugk/mastodon-simplified-federation/commit/e2c4dd0b158d89bd38014e17dccb0daf7df2388f)) Click the back button of your browser.  
   **Expected:** You should be at https://fediverse.network/fediverse.network again.
 
### Friendica

1. Go to https://squeet.me/profile/nasa.
2. Click on “Connect” or “Verbinden”:  
   ![](friendicaVerbinden.png)
3. **Expected:** You get redirected to https://social.wiuwiu.de/authorize_interaction?uri=nasa@squeet.me
4. Click the back button of your browser.  
   **Expected:** You should be at https://squeet.me/profile/nasa again.
