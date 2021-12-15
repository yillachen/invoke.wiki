Invoke uses two screens only at this time: Home & Reading.

The Home Screen is where the User sees an eye icon for instructions on how to use the app.
The Reading Screen is available only after every card is randomly chosen and revealed.

The Hierarchy of the Screens:
- App.js — loads the branded fonts
- index.js - houses the NavigationContainer, Stack.Navigator, and Stack.Screen components.
- /src/screens/Home.js - loads the Cards component (/src/modals/Cards.js), Modals for each card, and How-To.
- /src/screens/Reading.js - gets the props passed from Home to create an all-in-one 3-card balanced spread reading.