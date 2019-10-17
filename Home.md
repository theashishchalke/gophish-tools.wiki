Gophish has a Email Reporting feature, however there is no user side reporting client. 

I wrote this Python script as an options for admins who can report on behalf of the user. Flow usecase as below:

1. User detects suspicious message and FORWARDs to admin email.
1. Admin verifies success. Copies the Users email address.
1. Runs the Python script to report to gophish that user has reported message.

**Disclaimer**: I'm still a newbie to python and programming in general. Most of this was compiled in an intense day of reading the api documentation, googling and persistence. It may lack things like input validation, failure cases. My original idea was to get it working. Improving it would be the next step.

The script runs in the below fashion:

1. Pulls a list of all available campaigns and displays them in the campaign id.
1. Asks the admin for the campaign name to pull the RID. (Could have gone campaign ID way too)
1. Admin enters campaign ID.
1. Script uses the entered Campaign ID to pull JSON data via the RESTAPI
1. The Results section is parsed to a dictionary with UserEmail : RID format.
1. Asks the admin for the Users email address for whom Email Reporting has to be done.
1. Admin enters the email address.
1. Script pulls the RID against the email address and stores in a variable.
1. Asks the admin whether they want to Report - Y or N
1. If Y, Constructs the report URL with the RID fetched earlier and makes request. If N, exits.

If you need to use it in your environment, modify the below variables:
* api_key = YOUR API KEY HERE
* host = Gophish admin url
* url = gophish admin url
* campaignurl = The Campaigns URL #All my Campaigns have the same URL. If yours has a different one, it could be retrieved via the api or user supplied input.

![GoPhish Report](https://user-images.githubusercontent.com/40175903/67007513-34887780-f105-11e9-8ac0-910e63cffc21.gif)