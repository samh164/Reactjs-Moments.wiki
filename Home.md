Welcome to the Reactjs-Moments wiki!

This app is like a social media app where you can post your moments. To create a moment you fill in the Textfields on the left, this form includes 4 textfields, image upload button, submit button and clean incase you make a mistake a want to clear all fields. The image is uploaded using react-file-base64. Before a post is added I have a spinner added which look like a loading screen for a post to be made.

When a moment is created an ID is created for the post. This helps with the edit feature as it is very vital for each post to have a separate ID. 3 dots on the post is where you can edit your post. once pressed it will bring all your credentials back over to the form and the form changes from 'creating a moment' to 'editing a moment(name of moment)'. once you are done editing the form will clear and the post will update.

In the post I added a timeframe to tell you when the post was created this was by using the moment library and started the timer from now for when the post was created.

for another update element I have added a like feature. This like feature can go to infinite if the same user clicks it over and over again. For me to control just one user gets to like it once a load of authentication and profile pages would be needed. currentId is used to control update on the post.

The credentials of the app were secured in a environment variables file. Usually when uploading to github you would not include the Database credentials so you would create an example file for people to follow. I just kept my credentials on it as they are not sensitive just basic.

spent more time debugging than app actually working. Always the small typos that get you so I made a constants folder by defining the actions types and made them into strings so it was easier to debug.

Background was taken from svgbackgrounds.com

Tutorial I followed: https://www.youtube.com/watch?v=ngc9gnGgUdA&t=2808s

Once you delete the post the loader will come up and you will have to create a new post. This delete function goes off the currentId if the ID matches the post will delete.

There is a handler function so if you create a post it will clear the form or if you update the post it will clear the form. Once cleared it will reset to an empty string as told in the code in form.js.

The like and update actions are basically the same so LIKE is not mentioned as much in the code as it is included with the Update.

For my backend i used Heroku and front end I used netlify to host the application.

Heroku - https://momentsproj.herokuapp.com/posts
Netlify - https://momentsproj.netlify.app/