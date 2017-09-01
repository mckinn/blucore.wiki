
# Important Factoids

In 2 independent windows for local execcution
- heroku local -p 3000
- npm run build

To get things running in heroku in the cloud...

- git push heroku master
- heroku ps:scale web=1

# ToDo items from the past.
- We need to catch errors that happen in the addition of new users - currently we blow right past them with what amounts to a form reset.
- Potentially reverting to the original form only if we don't have an error.   Good old async programming.
- We also need to fix the school drop-down somehow !!!

