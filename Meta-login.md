* [Meta SDK](https://developers.facebook.com/docs/facebook-login/web)
* [Register as Meta developper](https://developers.facebook.com/docs/development?locale=en_US#register)
* [Login button generator](https://developers.facebook.com/docs/facebook-login/web/login-button)
* [Meta app home page](https://developers.facebook.com/apps/900023678814368/use_cases/)
* [Login template](https://colorlib.com/wp/template/login-form-v3/)
* [Meta - access token](https://developers.facebook.com/docs/facebook-login/guides/access-tokens/)
* [Https requirement for Facebook Login](https://developers.facebook.com/blog/post/2018/06/08/enforce-https-facebook-login/)
* [Meta logout](https://developers.facebook.com/docs/reference/javascript/FB.logout/)


* Chat GPT Boostrap sample

```js
<!DOCTYPE html>
<html>
<head>
  <title>Meta API Identity Check</title>
</head>
<body>
  <div id="fb-root"></div>
  <script async defer crossorigin="anonymous" src="https://connect.facebook.net/en_US/sdk.js"></script>
  <script>
    // Load the SDK
    window.fbAsyncInit = function() {
      FB.init({
        appId      : 'YOUR_APP_ID', // Replace with your app ID
        cookie     : true,           // Enable cookies to allow the server to access the session
        xfbml      : true,           // Parse social plugins on this webpage
        version    : 'v12.0'         // Use this Graph API version for this call
      });

      // Check login status
      FB.getLoginStatus(function(response) {
        statusChangeCallback(response);
      });
    };

    // Called with the results from FB.getLoginStatus().
    function statusChangeCallback(response) {
      console.log('statusChangeCallback');
      console.log(response);

      // The response object is returned with a status field that lets the app know the current login status of the person.
      if (response.status === 'connected') {
        // Logged into your webpage and Facebook.
        checkIdentity();
      } else {
        // Not logged into your webpage or we are unable to tell.
        FB.login(function(response) {
          if (response.authResponse) {
            checkIdentity();
          }
        }, {scope: 'public_profile,email'});
      }
    }

    // Function to check user identity
    function checkIdentity() {
      console.log('Welcome! Fetching your information.... ');
      FB.api('/me', {fields: 'name,email'}, function(response) {
        console.log('Successful login for: ' + response.name);
        console.log('Email: ' + response.email);
      });
    }
  </script>
</body>
</html>

```