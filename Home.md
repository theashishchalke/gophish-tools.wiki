# GoEmailReporter

Gophish (https://getgophish.com) has an Email Reporting feature that allows users to report phishing emails sent by a GoPhish campaign which is then populated as part of the GoPhish campaign report. This is an important metric in understanding and rewarding good user behaviour, however there is no user side reporting client currently available from GoPhish. 

An Alternative to this is Users forward the suspicious email to an admin email box. The admin verifies and then updates the Email Reported metric on behalf of the user. Currently this is a manual process, requiring the admin to login to gophish -> retrieve the RID from the campaign, craft an HTTP Report request with the rid and then navigate to that url.

I wrote this **Python script** as an option for admins who can report on behalf of the user. Flow usecase as below:

> **EDIT**: Also uploaded a Jupyter Notebook. All config items set as input for running in the notebook.

1. User detects suspicious message and FORWARDs to admin email.
1. Admin can now:
> * a - Verify email and copy email address to report manually.
> * b - Verify email and extract email addresses to file to import in reporter.
> * c - Do nothing and let GoEmailReporter do it's magic.
1. Runs the Python script to report to gophish that user has reported message.

> **Disclaimer**: I'm still a newbie to python and programming in general. Most of this was compiled in an intense day of reading the api documentation, googling and persistence. ~~It may lack things like input validation, failure cases.~~ My original idea was to get it working. Improving it would be the next step.

> **Edit-1**: Uploaded a newer version, which is more secure. Does input validation, exit and securely imports the api from a config.py file.

> **Edit-2**: Uploaded a more newer version, which allows upload from file either csv or txt to push multiple requests simultaneously. 

> **Edit-3**: GoEmailReporter can now read your IMAP mail boxes and report users automatically when the script is run. This has been tested on iRedmail and GoDaddy mail accounts offering IMAP. I was not able to run this on Gmail due to Google blocking requests. :(

The script runs in the below fashion: [Updated]

1. Pulls a list of all available campaigns and displays them in the campaign id.
1. **Asks** the admin for the campaign name to pull the RID. (Could have gone campaign ID way too)
1. Admin enters campaign name.
1. Script uses the entered Campaign name to compare campaign ID and pulls JSON data via the RESTAPI
1. The Results section is parsed to a dictionary with UserEmail : RID format.
1. **Asks** the admin whether they want to manually enter the address, upload a file containing addresses or read emails from an imap inbox.
1. If admin chose option a - Manually enter the address
> 1. **Asks** the admin for the Users email address for whom Email Reporting has to be done.
> 1. Admin enters the email address.
> 1. Script pulls the RID against the email address and stores in a variable.
> 1. **Asks** the admin whether they want to Report - Y or N
> 1. If Y, Constructs the report URL with the RID fetched earlier and makes request. If N, exits.
1. If admin chose option b - Import address from file
> 1. **Asks** the admin to enter a file name, can be either txt or csv. Should be in the same directory.
> 1. Uses function fileimport to extract email addresses to a list with csv delimiters.
> 1. Main script takes extracted emails from list and imports only unique emails to a new list.
> 1. In a for loop for every email address in the uniqueemails list, constructs an http Report query by getting their RID from the dictionary and makes the request to the url.
1. If admin chose option c - Connect to email account and pull 
> 1. **Asks** the admin to enter a subject to search. Should be as specific as possible, partial searches allowed.
> 1. Imports mailbox user, password and hostname from config.py file and makes an imap connection.
> 1. Searches for mails in the inbox which are **UNREAD/UNSEEN** and match the **Subject** specified by the admin.
> 1. If mails are matched, extracts email addresses in the **from** field to a list, removes duplicates and constructs an http Report query by getting the RID from the dictionary and makes the request to the url.
> 1. Marks the message as **READ/SEEN** so as not to report the same ID again from the forwarded emails.

**Failure conditions:**
* Campaign name should be any character, minimum of 1. Else script exits with "Please enter a correct campaign name."
* If campaign name is entered, but not a valid campaign in GoPhish, exits with Key Error.
* Email address should be a valid email address in abc@xyz.jkl format. Else script exits with "Please enter correct email address."
* If email is in a proper format, but not a valid email in the GoPhish campaign, exits with Key Error.
* If answered no or anything else at the Y or N prompt, exits with "Canceled on User input."


> **Demo**: Manual Entry (Older version of the script)

![GoPhish Report](https://user-images.githubusercontent.com/40175903/67007513-34887780-f105-11e9-8ac0-910e63cffc21.gif)

> **Demo**: txt Upload

![txtupload](https://user-images.githubusercontent.com/40175903/67082244-60b00100-f1b6-11e9-8931-363d7a6527f8.gif)


> **Demo**: csv Upload

![csvupload](https://user-images.githubusercontent.com/40175903/67082250-63aaf180-f1b6-11e9-86cb-7165275669fa.gif)

> **Demo**: IMAP Read

![emailreader](https://user-images.githubusercontent.com/40175903/67619445-5d9dbc00-f819-11e9-95cc-c0604d625e70.gif)

## Installation:
If you need to use it in your environment:
* Install Python. Coded on Python 3.7.4
* pip install gophish

Edit the files and modify the below variables:
* In the config.py file: 
> * api_key = YOUR API KEY HERE
> * emailuser = 'MAIL_USERNAME_HERE'
> * emailpassword = 'MAIL_PASSWORD_HERE'
> * emailhost = 'MAIL_SERVER_HERE'
* gohost = Gophish admin url
* campaignurl = The Campaigns URL #All my Campaigns have the same URL. If yours has a different one, it could be retrieved via the api or user supplied input.

## Future:
* ~~Allow import email addresses from a text file.~~ Done!
* ~~Read email from a pop inbox and report automatically~~ Done via IMAP!
* Cleaner code. Move some functionality to functions to remove repeated code.
* GUI