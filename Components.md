All Front End React Components

## Splash Page "/"
### Contains:
* Logo
* Log in link
* Sign up link
* Search bar "Find your next event: <Location>", Search Button
* Gallery of events near <Location>
* Event Cards
* Browse events by Category
* Small category cards (picture / event.category)

### Functionality:
* Only appears to unauthenticated users
* Scrolls

## Splash Page Event Cards:
## Contains:
* size 250x350
* event image 248x140
* event details div
* Date time in contrasting color h3
* Event title (full) black h2 
* Event group (cutoff by elipses at end of line)
* up to 3 profile pics overlapping followed by the number of attendees
* No navigation bar
* Tooter

## Navigation bar
### Contains: 
* Logo
* Profile picture 
* Profile dropdown access

## Login page "/Login
### Contains:
* Form
  * Email address:
  * Password:
  * Login button active if state of form data validated
* Not a member? Signup!

## Signup page "/Signup
### Contains:
* Form
  * Name
  * Email
  * Password
* Already a member? Login!
* No navbar?

## Authenticated User Home Page "/"
### Contains:
* Navigation bar
* header:
  * Find you next event
  * # of events in your groups
  * # of events near you
* Search bar
  * Search input
  * location input (city or postal code)
  * groups/calendar toggle
    * calendar toggle lists cards filled with text in list format separated by date
      * Filters on Right:
        * All upcoming events
        * Your groups only
        * Your events only
      * Calendar Widget
        * Selecting date on calendar starts list at that date
    * groups toggle list:
      * Your groups cards
      * Suggested Groups

## Event Cards:
### within User Home page Calendar Toggle
* Date, WEDNESDAY, JANUARY 24 h4 above the day's list
* Subordered by time
* Time on left '8:15 AM' format
* Group Name h4
* Event Name h2
* 'Online event' if virtual (no address if not)
* # Members going

## Your Groups Cards:
### within User Home page Groups Toggle 
* 228x180 group picture
* Gradient light at top dark at bottom
* Group name H1 contrasting color
* # members p

## Suggested Groups Cards:
### within User Home page Groups Toggle
* 309x180 group picture
* same as Your Groups Cards
* FRIENDS PROFILE PICTURES BELOW?


