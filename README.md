# 🏒 IHACT Officiating Calendar Sync CLI

This repo contains a Node.js command-line utility to sync the 🏒 officiating schedule spreadsheet to a Google Calendar

## Setup
After cloning the repo, create a `.env` file in the root folder to define the following environment variables (or otherwise simply type answers for CLI prompts at runtime):

```dotenv
# Enter the filename to the scheduling spreadsheet:
FILENAME=<absolute path to excel spreadsheet>

# Enter the Calendar ID - retrieve via Google Calendar API `https://www.googleapis.com/calendar/v3/users/me/calendarList`
CALENDAR_ID=<calendar id>

# Enter the Google Calendar API access token - goto
# https://developers.google.com/oauthplayground/#step1&scopes=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcalendar.events.owned&url=https%3A%2F%2F&content_type=application%2Fjson&http_method=GET&useDefaultOauthCred=unchecked&oauthEndpointSelect=Google&oauthAuthEndpointValue=https%3A%2F%2Faccounts.google.com%2Fo%2Foauth2%2Fv2%2Fauth&oauthTokenEndpointValue=https%3A%2F%2Foauth2.googleapis.com%2Ftoken&includeCredentials=unchecked&accessTokenType=bearer&autoRefreshToken=unchecked&accessType=offline&prompt=consent&response_type=code&wrapLines=on
ACCESS_TOKEN=<access token>
```

## Usage
Run the npm script `test`(see [package.json](package.json)):

```bash
npm run test
```

Review the output and if all is in order, run the npm script `start`:

```bash
npm run start
```
