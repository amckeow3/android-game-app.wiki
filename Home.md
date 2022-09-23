Welcome to the Group 2 Uno Card Game App Wiki! 

See the app mockup here: https://drive.google.com/file/d/1Ok0wrRx_QOrp9lePCBYwdDxSGWbwvHKx/view?usp=sharing
See the demo video here: https://youtu.be/mJD_H6xxKvU

Team members: Kristin Pflug and Adrianna McKeown

Firebase built-in authentication features were implemented to handle user login and registration. We decided on the email and password authentication method for simplicity. We also used Firebase Firestore to manage the game data and signaling between the different players.

This UNO card game is meant for two users. The cards are numbered from 0 to 9, and colored Red, Green, Yellow, and Blue. There are 2 special cards namely, the Skip (One of each color) and Draw 4 (4 cards). At the beginning of the game each user is dealt 7 cards, and the top card of the remaining deck is flipped over and set aside to begin the discard pile. 

:warning: Game Rules :warning:<br />
- Play one card matching the discard in color, number, or symbol
- Play a Wild Draw Four card, which can be played on any color/symbol/number and you will need to select a color.
- Draw the top card from the deck, then play it if possible
- Each user is only able to see their cards, and the top card on the discard pile. The user is also able to draw 1 card during their turn.
- The game is played by the two users and ends when a users finishes their cards.