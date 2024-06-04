## Content
1. [Steps to add the Invest Now Modal with Elementor](https://github.com/RialtoTrading/rialtowiki/wiki/How-to-Implement-the-Invest-Now-Modal-in-WordPress#1-steps-to-add-the-invest-now-modal-with-elementor)
2. [Access to Rialto Demo WordPress Admin Panel](https://github.com/RialtoTrading/rialtowiki/wiki/How-to-Implement-the-Invest-Now-Modal-in-WordPress#2-access-to-rialto-demo-wordpress-admin-panel)
3. [Explanation about the new Invest Now URL](https://github.com/RialtoTrading/rialtowiki/wiki/How-to-Implement-the-Invest-Now-Modal-in-WordPress#3-explanation-about-the-new-invest-now-url)

## Important!
This document is using the `server` and the `access token` of the STAGING environment as example.

+ The prerequisites to implement the Invest Now modal into the new client's WordPress web site:

1. We should have the company ID for that client into the database.
2. We should have an Access Token to access API's resources for that client.

## 1. Steps to add the Invest Now Modal with Elementor

In order to add a button and the invest now nodal, we need to follow the next steps: 
+ Find the correct section where we will add the button, the recommendation is a common section like a header or footer
+ Edit the page and add the Invest now button, this button needs to have an specific css class, so we need to add the class in the button creation process.
+ Add a new section in the page, and inside there copy the snippets followed snippets: Styles, HTML and Scripts.
The next images are illustrative for the process

![add-button](https://user-images.githubusercontent.com/87658379/222172253-43031afb-2ecd-4cc9-a5dc-db53d7c469a1.jpg)

![add-snippet](https://user-images.githubusercontent.com/87658379/222172277-b49a63af-51b4-4d99-9775-19c5150f924e.jpg)

### Using Elementor Header & Footer Builder Plugin to add/edit Invest now Button

![imagen](https://github.com/RialtoTrading/rialtowiki/assets/1919217/f462b928-2221-4ae0-9788-2ec7ed192ab3)

![imagen](https://github.com/RialtoTrading/rialtowiki/assets/1919217/d261b1b7-eb73-49a6-8915-3785c56b5859)

![imagen](https://github.com/RialtoTrading/rialtowiki/assets/1919217/4bda292c-2bc6-4777-b83c-fecf6a78e48e)

+ Invest Now properties Button

- Link: empty
- Text: INVEST NOW
- Button ID: investBtn

![imagen](https://github.com/RialtoTrading/rialtowiki/assets/1919217/a2339071-916d-45e6-ab1e-c21b77f6ce02)


+ Add Custom CSS
![imagen](https://github.com/RialtoTrading/rialtowiki/assets/1919217/5709069c-082e-4574-9c73-45be5c23953a)

### Snippet

```html
<style>
html { overflow: scroll; overflow-x: hidden; }
::-webkit-scrollbar { width: 0; background: transparent; }
.invest-modal {
  display: none; 
  position: fixed; 
  z-index: 999; 
  left: 0;
  top: 0;
  width: 100%; 
  height: 100%; 
  overflow: auto; 

  background-color: rgb(0,0,0); 
  background-color: rgba(0,0,0,0.4); 
}

.invest-modal-content {
  background-color: #fefefe;
  margin: 0 auto; 
  padding: 0;
  border: 1px solid #888;
  width: 75%;
  height: 85%;
  margin-top: 6%;
  overflow-y: auto;
  zoom: 85%;
}

.close {
  color: #aaa;
  float: right;
  font-size: 28px;
  font-weight: bold;
  height: 35px;
}
.close:hover,
.close:focus { color: black; text-decoration: none; cursor: pointer; }
.p-m-5 { margin: 0!important; }
.card { overflow-x: hidden !important; }
</style>

<div id="invest-modal"  class="invest-modal">
  <div class="invest-modal-content">
    <div class="close">&times;</div>
    <iframe scrolling="auto"  style="margin: 0 !important; padding: 0; border: none; overflow-x:hidden; overflow-y: auto;" id="invest" allow="camera;fullscreen;accelerometer;gyroscope;magnetometer" allowfullscreen  width="99%" height="93%"
    src="https://rialto-primary-trading-ui-service-stage01.services.rialtomarkets.io/#/auth-investnow/1/eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJPTkJPQVJESU5HIiwiYXV0aCI6IlJPTEVfT05CT0FSRElORyIsImV4cCI6MjAwMDAwMDAwMH0.Nqspw5pvo4ryYWiujFmfUCFNEwo-x2F10bmzHOIlBLds9U4jkuDcWi1ufzJgND1nO9TvOjzrtBDdM36Qb0Rx4g/"+`${investURL}${encodeURIComponent(window.location.href)}`
    >
    </iframe>
  </div>
</div>
<script>
  function fn () {
    var page = document.getElementById("page");
    var iframe = document.getElementById("invest");
    var modal = document.getElementById("invest-modal");
    var btn = document.getElementById("investBtn");
    var span = document.getElementsByClassName("close")[0];
    var confirmationMessage = "Are you sure you want to close the Invest Now popup?"
    
    btn.onclick = function() {
    var scrHeight = window.innerHeight;
    var scrWidth = window.innerWidth;
    var isMobile = scrWidth <= 767;
    var investURL = "https://rialto-primary-trading-ui-service-stage01.services.rialtomarkets.io/#/auth-investnow/1/eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJPTkJPQVJESU5HIiwiYXV0aCI6IlJPTEVfT05CT0FSRElORyIsImV4cCI6MjAwMDAwMDAwMH0.Nqspw5pvo4ryYWiujFmfUCFNEwo-x2F10bmzHOIlBLds9U4jkuDcWi1ufzJgND1nO9TvOjzrtBDdM36Qb0Rx4g/"+`${encodeURIComponent(window.location.href)}`;
    
    if (isMobile) {
        window.location.href = investURL;
      
       return false;
    }
    iframe.src= investURL;
   
    window.setTimeout(function(){
        modal.style.display = "block";
        
        }, 70);
        
    }
    
    page.onclick = function(event) {
        if(modal.style.display == "block") {
            event.stopPropagation();
            return;
        }
        
    }
    span.onclick = function(event) {
      var confirmation = confirm(confirmationMessage);
      if(confirmation) {
          iframe.src = null;
          modal.style.display = "none";
      } else {
          return;
      }
    }
    window.onclick = function() {
      if (event.target == modal) {
        iframe.src = null;
        modal.style.display = "none";
      }
    }
}
window.addEventListener("DOMContentLoaded", fn); 
</script>
```

## 2. Access to BIOTEC-C WordPress Admin Panel

If you want to see a real example about invest now implementation visit: https://demo.rialtodigital.com/

![imagen](https://github.com/RialtoTrading/rialtowiki/assets/1919217/5ba334a6-b803-4bfe-8df9-18405a9693a6)


If you want to check up the code following the next steps:

1. Go to the WP Admin: https://demo.rialtodigital.com/wp-admin
2. Enter user/password: if you want the credentials, just send me a message via email to ADuarte@kopiustech.com
3. Go to Pages section and select Edit with Elementor option on Landing Page.

![imagen](https://github.com/RialtoTrading/rialtowiki/assets/1919217/bbe99faa-2d52-4874-b7d8-d0248aed7ea4)


4. Select element </> HTML to edit html code and here you can see the Styles, HTML and JS code on sidebar panel.


![image](https://github.com/RialtoTrading/primary-trading-ui/assets/1919217/670a4af8-b360-456d-b086-68b155480f05)

## 3. Explanation about the new Invest Now URL

+ The URI of the Invest now application into de code looks like this:

```js
    src="https://rialto-primary-trading-ui-service-stage01.services.rialtomarkets.io/#/auth-investnow/1/eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJPTkJPQVJESU5HIiwiYXV0aCI6IlJPTEVfT05CT0FSRElORyIsImV4cCI6MjAwMDAwMDAwMH0.Nqspw5pvo4ryYWiujFmfUCFNEwo-x2F10bmzHOIlBLds9U4jkuDcWi1ufzJgND1nO9TvOjzrtBDdM36Qb0Rx4g/"+`${investURL}${encodeURIComponent(window.location.href)}`
```

+ The anatomy of the Invest Now application URL is as follows:  

```
[scheme]://[host]/[auth-path]/#/[:companyId]/[:token]/[:wordpressURL]
```

```
https://rialto-primary-trading-ui-service-stage01.services.rialtomarkets.io/#/auth-investnow/1/eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJPTkJPQVJESU5HIiwiYXV0aCI6IlJPTEVfT05CT0FSRElORyIsImV4cCI6MjAwMDAwMDAwMH0.Nqspw5pvo4ryYWiujFmfUCFNEwo-x2F10bmzHOIlBLds9U4jkuDcWi1ufzJgND1nO9TvOjzrtBDdM36Qb0Rx4g/https://demorialtodigitaluat.com/
```

+ `[host]`: here goes the primary UI server URL. This url is provided by the DevOps responsible for production deployments.

+ `/auth-path`: This is a required route for the purpose of authentication via JSON Web Token.

+ `[:companyId]`: here goes ID related to the company, this ID is provided by the DBA of the Rialto.

+ `[:token]`: here goes the access token that allow access to resources of API. This value is provided by the developer responsible for the security of the API.

+ `[:wordpressURL]`: here goes the url of WP website, this value is useful in mobile perspective. If you put this js code `${encodeURIComponent(window.location.href)}` always get the browser location URL.

