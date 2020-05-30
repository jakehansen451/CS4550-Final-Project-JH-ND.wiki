Welcome to the CS4550-Final-Project-JH-ND wiki!

To use our prototype, please open a browser in a private mode to avoid any issues with google sign in that are currently work in progress and open this [link](https://webdev-tutor-me.herokuapp.com/). 

At some point you will be asked to sign in with your google account and grant access to the calendar read and write functionality. Please, use only personal (not husky email) due to the permissions issue.

To choose from the available tutors, visit [search](https://webdev-tutor-me.herokuapp.com/search). Click on the ones you are interested in. You will be redirected to results upon hitting search calendar link. Choose a time slot available and click select. This will bring you to the details page where you can modify the appointment configurations and click Schedule Meeting will add this to your primary calendar.

Addendum: Due to time constraints and the complexity of the parsing algorithm, we weren't able to complete a mapping from the events returned by the Google Calendar API to a list of free times to select from. However, you can see that a list of actual scheduled events from the user's calendar returned via the Google Calendar API are logged in the console. 
Additionally, to follow good design practices, none of this logic should live in the React code. Users could get access to personal information in other user's calendars. Instead, all of this should be done by our server, when it is implemented.