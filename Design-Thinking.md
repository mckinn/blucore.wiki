
# Password Reset

The simplest approach seem like it is...
1. go to a page to enter the email
1. we send an email with a link to the password reset entry
1. redirect to a page to enter the password, and include the secret in the link.
1. solicit the password and the new password
1. add the items on the response body like in a login, trusting the server-side to check the old and create the new.
   - the page should have the elements of the secret because of the secret contents in the URL, and those elements, plus the new password should be entered in to the POST payload used to reset the password.
1. send the credentials and the secret + userid to the server
1. server validates the secret and the user, and then executes change to the stored password for the user
1. send the user to login

# the normal sign-in flow
1. user enters user-id and password
2. creates a user object and calls the authservice
3. the authservice sign-in posts user and password to the server-side auth service
4. the server side auth service returns a token
5. the client side remembers the token