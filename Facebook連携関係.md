ハスミのアカウントでつくりました

仮のURL `matsue-tranquillo.shimaneoss.org`

boduタグの直前に埋め込むスニペット

```
<script>
  window.fbAsyncInit = function() {
    FB.init({
      appId      : '1682786925380212',
      xfbml      : true,
      version    : 'v2.7'
    });
  };

  (function(d, s, id){
     var js, fjs = d.getElementsByTagName(s)[0];
     if (d.getElementById(id)) {return;}
     js = d.createElement(s); js.id = id;
     js.src = "//connect.facebook.net/en_US/sdk.js";
     fjs.parentNode.insertBefore(js, fjs);
   }(document, 'script', 'facebook-jssdk'));
</script>
```