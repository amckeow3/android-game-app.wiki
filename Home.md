Welcome to the Group 2 Uno Card Game App Wiki!

See the app mockup here: https://drive.google.com/drive/folders/1ItCcooTsoa9eGxN-GVsIwKSxB_Wh4sry?usp=sharing See the app demo video here: https://youtu.be/9kS6vwhpiFU

Team members: Kristin Pflug and Adrianna McKeown

The login and registration screens were implemented using the built-in Firebase Authentication features. We decided on the email and password authentication method for simplicity. 

The side drawer navigation is implemented for added convenience to both the user and for us. For the user, all the main app pages are in one place, allowing for easier navigation through the app. For us, it made handling screen transitions between fragments easier and more efficient. Instead of using multiple buttons and listeners to switch between the different fragments, we used a single switch case and the built-in method from the navigation drawer to handle menu items from the MainActivity class.