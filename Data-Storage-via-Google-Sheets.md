# Data Storage via Sheets
In this documentation, you will learn all you need to know about how sheets works together with the Shepherd repo to retrieve and update information.

## How to install the library to use sheets
Copy and paste the following command into any terminal or git bash to install the required libraries:

```pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib```

## How does sheet.py work?
sheet.py contains a class with many different methods that we use to either pull information from the sheet or update information in the sheet.
There are some main methods in the sheet.py file that allow Shepherd to do the things mentioned above:
* get_match(match_number) - this method allows us to retrieve the match information given a match code 
* __read_online_scores(match_number) - this method allows for Shepherd to retrieve the score of a given match
* __write_online_scores(match_number, blue_score, gold_score) - this method allows Shepherd to update the information in the sheet to reflect a score that was just gotten by a team