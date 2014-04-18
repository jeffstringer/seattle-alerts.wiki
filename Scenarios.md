***
***
### A user visits the MAIN page

_**Given**_ the visitor sees the main page, they will see a navbar with links to “Main”, “About”, “Contact”, “Sign Up”, “Sign In” pages:
<br><br>_**And**_ the visitor will see a brief description of the website in the header section.
<br>_**And**_ the visitor will see various points on a google map of Seattle which represent police/			fire responses within the last week.
<br>_**And**_ the visitor will see the most recent tweets from @SeattlePD and @SeattleFire.
<br>_**And**_ the visitor will see source of police/fire data in the footer section.

_**When**_ the visitor hovers the cursor over any of the points on the map
<br>_**Then**_ the site responds by providing a “box” of data above the icon with the address, brief description, and time/date of incident.
<br>_**When**_ the visitor clicks on any of the navbar links, they will be taken to the respective pages.

***

### A user visits the ABOUT page

_**Given**_ the visitor visits the about page, they will see a navbar with links to “Main”, “About”, “Contact”, “Sign Up”, “Sign In” pages.
<br><br>_**And**_ the visitor will view a paragraph providing more detailed information about the 			source of the data, the purpose of the site and more about the features.

***

### A user visits the CONTACT page

_**Given**_ the visitor visits the contact page, they will see a navbar with links to “Main”, “About”, “Contact”, “Sign Up”, “Sign In” pages.
<br><br>_**And**_ will see a sentence stating, “Have a question, comment or suggestion? Contact us!” 
<br>_**And**_ will see a form which has text fields for name, email and question/comment/				suggestion.
<br>_**And**_ will see source of police/fire data in the footer section.
<br><br>_**When**_ the user clicks on any link on the navbar takes the visitor the respective page.

***

### A user visits the SIGN UP page

_**Given**_ the visitor visits the sign in page, they will see a navbar with links to “Main”, “About”, “Contact”, “Sign Up”, “Sign In” pages.
<br><br>_**And**_ they will see a statement.  “By subscribing, you may choose to stay informed about 			incidents at your chosen address.”
<br>_**And**_ they will see text fields labelled first name, last name, username and password, 			password, password confirmation, email address, cell number, address [street (2 			lines), city, state and zip code] AND submit button.
<br>_**And**_ they will see radio button with the choice of incidents within 1, 2, or 5 miles of 			address.
<br>_**And**_ they will see “radio buttons” for their choice of fire, all police, assault, missing 			persons, theft, etc. 
<br><br>_**When**_ subscriber clicks on the submit button and successfully subscribes,
<br>_**Then**_ the site responds by displaying message, “Thank you for subscribing!  You will be 			informed according to your selections.  If you would like to change your request for information, log in again and make necessary changes.”
<br>_**When**_ the subscriber clicks on the button and unsuccessfully subscribes,
<br>_**Then**_ the site responds by displaying appropriate message such as
		name can’t be blank,
		passwords can’t be blank,
		password and password confirmation don’t match,
		choices missing, 
		distance missing.
		address missing. 
	
<br>_**When**_ the user clicks on any link on the navbar takes the visitor the respective page.

***

### A subscriber visits the SIGN IN page

_**Given**_ the visitor visits the sign in page, they will see a navbar with links to “Main”, “About”, “Contact”, “Sign Up”, “Sign In” pages.
<br><br>_**And**_ they will see 2 text fields labelled username and password.
<br>_**When**_ the subscriber successfully logs in,
<br>_**Then**_ the subscriber will see their information displayed,:
		username,
		email address, cell number, address [street (2 lines), city, state and zip 				code],
		notification preferences: fire/crime, distance from home, etc.
		EDIT BUTTON.
<br>_**When**_ the subscriber clicks on the edit button,
		the form sign-in form will reappear and be populated with information subscriber 			entered
		AND SUBMIT BUTTON.
<br>_**When**_ the subscriber clicks submit and successfully updates, 
<br>_**Then**_ the site responds by displaying message, “Your information has been updated!”
<br>_**When**_ the subscriber clicks on the button and unsuccessfully subscribes,
<br>_**Then**_ the site responds by displaying appropriate message such as
		name can’t be blank,
		passwords can’t be blank,
		password and password confirmation don’t match,
		choices missing, 
		distance missing.
		address missing.