# Paul 
Learning how to work with the android framework and kotlin was a bit rough at the star, but it got better in the end. Finding the right way to write the drawing activity was really interesting. In the future, I must focus on learning how to write better tests.

# Michael 
Everything went pretty much as planned for this sprint. I learned how to use Firebase Real Time Database which I used for the chat. Initially I wanted to provide an interface for testing the database but It was too complicated to incorporate the full api of Firebase. Instead, I installed the Firebase emulator and everything was much easier for testing. the chat isn't graphically perfect, but this can be improved in future sprints. 

# Danny
My task was to implement the settings and soundtrack. The main difficulty I encountered was that the background music service I was designing had to be instantiated since the beginning of the launch of the app, which caused many crashes and issues. 

However, these were eventually overcome, everything ended well and the settings menu and soundtrack are now functional. This sprint helped me to familiarise myself with the basics of Jetpack Compose which I now prefer to directly manipulating xml files.

# David 

I tried to use dagger hilt to use dependency for testing but it end ups not working and I lost a lot of time for nothing. I wrote a audio recording that can record a mic, but I can not do testing on the CI because I don't know to change right permission during testing on the continuous integration. I figure out agora would be the easiest to the set video call between players. I wrote a login Activity but the delete button does not seems to work and I need dependencies for testing I should just use intends extras for now.
# Clara
I didn't encounter any major problems during this sprint. Mainly because my tasks were either uncomplicated or very similar to the one already done by Michael on which I was able to base myself. I mostly wasted time solving small problems whose source I didn't understand.

But this first sprint also helped me manage Android Studio and its features, which I think will be useful to me later. 

# Overall team 
We have stand up meeting every week to coordinate each other and we communicate daily on telegram.

We implemented almost all of the user stories we had assigned to this sprint, and we believe the remaining ones are still high-priority and should stay.

Our time estimates are getting better, however David should write his tests earlier in case the is problem on with the CI.
