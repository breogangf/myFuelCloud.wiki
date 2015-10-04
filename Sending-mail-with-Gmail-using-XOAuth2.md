Sending mail with Gmail using XOAuth2

nodemailer is the most popular module for sending mail from node.js.
It supports bunch of futures; SMTP, XOAuth2, XOAuth, SES, and DKIM,..etc.
I write down an article to let you know how to send an email with Gmail SMTP without spam mark.

Step1 : Installation:
$> npm install nodemailer


Step2 : Register your Application at Google APIs Console
XOAuth2 is similar with OAuth2, so you need to register your application to Google.
Jump to Google APIs Console, then create a project if you don't have, and open "API Access" page.

In this here, when you create a client ID, put "https://developers.google.com/oauthplayground" into the text box for Redirect URIs.

![](http://2.bp.blogspot.com/-G_ASnkKaEHE/UbjH6PiG1RI/AAAAAAAALNs/CsMiKc25fvk/s1600/Screen+Shot+2013-06-12+at+12.04.32+PM.png)


Then you must be obtained your client ID & client secret.

![](http://1.bp.blogspot.com/-lZ1xKlfoR5k/UbjJIXLeMVI/AAAAAAAALN4/7dP5kyVdYU8/s1600/Screen+Shot+2013-06-12+at+12.15.44+PM.png)

Step3 : Open Google OAuth2.0 Playground.
You will obtain refreshToken & accessToken on this step at Google OAuth2.0 Playground.
Open the page from https://developers.google.com/oauthplayground, then click the gear button on the right-top.

![](http://3.bp.blogspot.com/-lbkEDg5dzOc/UbjKl8SDu8I/AAAAAAAALOM/lasRQpIxM6s/s1600/Screen+Shot+2013-06-12+at+12.21.43+PM.png)


Set your client ID & client secret that obtained on step2, and select "Access token location:" as "Authorization header w/ Bearer prefix". Then close it.

And set up the scopes. Put "https://mail.google.com/" into the textbox below the service scope list.

![](http://4.bp.blogspot.com/-YQUxwQGhnB0/UbjMt7u22pI/AAAAAAAALOc/FhCm8ORKlVQ/s1600/Screen+Shot+2013-06-12+at+12.27.51+PM.png)

Then click [Authorize APIs] button.

Step4 : Obtain the "refresh token".
After OAuth2.0 authorization, click [Exchange authorization code for tokens] button.
You can get your refresh token.

![](http://1.bp.blogspot.com/-r9a7dqft9VI/UbjOLZ9RlbI/AAAAAAAALO0/ObqI4CGgpAA/s1600/Screen+Shot+2013-06-12+at+12.36.34+PM.png)

Step5 : Write down a snippet
Finally, it's time to write a code with node.js.

`var nodemailer = require("nodemailer");`

`var smtpTransport = nodemailer.createTransport("SMTP", {`
  `service: "Gmail",`
  `auth: {`
    `XOAuth2: {`
      `user: "your_email_address@gmail.com", // Your gmail address.`
                                            `// Not @developer.gserviceaccount.com`
      `clientId: "your_client_id",`
      `clientSecret: "your_client_secret",`
      `refreshToken: "your_refresh_token"`
    `}`
  `}`
`});`

`var mailOptions = {`
  `from: "your_email_address@gmail.com",`
  `to: "my_another_email_address@gmail.com",`
  `subject: "Hello",`
  `generateTextFromHTML: true,`
  `html: "<b>Hello world</b>"`
`};`

`smtpTransport.sendMail(mailOptions, function(error, response) {`
  `if (error) {`
    `console.log(error);`
  `} else {`
    `console.log(response);`
  `}`
  `smtpTransport.close();`
`});`

Copy above snippet, then change identifications and save the code into a file.

Step6 : Send a mail
$> node mysendmail.js

Congratulation! You must be got a mail. ****
