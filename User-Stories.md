**_Focus Mode_** 

As a user who wants to improve their focus, I want to control my phone usage within a certain time frame and be able to see the times when I disabled my phone. When the user activates Focus Mode, a countdown begins. During the countdown, if the user exits the app or puts it in the background, it will be considered a failure to focus. The phone will not be locked during the focus period. After the focus countdown ends, a settlement screen will appear, showing the user's total focus duration.

Acceptance Criteria:

1. Users log into the program, and the backend stores personal information including the user's WeChat nickname, avatar, total focus time, farm data, coin data, and achievement data. Ads will be inserted when the program is loaded.
2. Upon logging in, users are directed to the main page which is the Focus Mode. Users can slide a slider to select a focus duration or customize their own focus time. By clicking on different animals, users can choose from various animal categories (initially only sheep are available) where each category corresponds to different focus durations (e.g., 5 minutes, 15 minutes, 30 minutes, 1 hour, 2 hours correspond to different types of sheep).
3. After the user makes a selection, the program enters the countdown page. If the program runs in the background or is exited during the countdown, it will be considered a focus failure (unless the user uses an exemption). Upon logging in again, it will be considered a focus failure, and a dialog box will pop up: "Your animal has gone missing" (some animals trigger different outcomes), providing the user with the total focus duration for that session.
4. If the user does not exit during the focus time, a dialog box will appear at the end of the countdown asking if they want to continue focusing. Upon ending the focus session, a settlement poster will be generated displaying the focus duration, with share and exit buttons below. The selected animal will arrive at the farm and receive a coin reward. For every extra 10 minutes of focus, the user will receive a 100-coin bonus.
5. If the user continues focusing after the countdown ends, a regular timer will start. Every 5 minutes of regular timing will earn an additional 100 coins. The regular timing page includes an exit button, allowing the user to leave at any time without consuming an exemption.

Size: L

**_Farm System_** 

As a user, I often give up on staying focused due to lack of motivation and interaction. I hope to unlock different achievements and receive corresponding illustrations (with hidden plots) when my accumulated focus time reaches a certain amount. Achievements can be exchanged for coins and unlock new animals (including hidden ones). Users can interact with animals when entering the farm, with different animals having different effects.

Acceptance Criteria:

1. Upon entering the farm page, the right sidebar includes options for sharing, illustrations, and a store.
   * Clicking on illustrations will bring up a popup including sections for sharing, animals, and achievements. Locked parts in the illustrations will be masked with gray icons, while unlocked ones will be displayed in color. Hidden animals or achievements will be masked with black icons.
   * The store will display the user's coin balance and items available for purchase using coins, such as different animal species (cows, horses, chickens), which can be selected in the Focus Mode after purchase.
   * The achievement section in the illustrations explains how different achievements can be unlocked to receive various coin rewards or hidden animal rewards.
2. The main farm interface is divided into different areas where animals of different species are placed. Clicking on an animal model may trigger one of the following behaviors:
   * The animal makes a sound (plays audio).
   * The animal performs an action to interact with the user (different actions for different animals, implemented via GIFs).
3. The left area of the main farm page displays the user's WeChat name, avatar, total focus time, and level.
4. Users can navigate back to the Focus Mode page by clicking on the bottom navigation bar.

Size: L

**_Friend Sharing Feature_**

 After the Focus Mode session ends, the user can share the settlement screen with friends, showcasing the focus duration. Users can also share their farm, achievement illustrations, and animal illustrations with WeChat friends or Moments.

Acceptance Criteria:

1. The poster generated at the end of the Focus Mode session will include buttons for sharing with friends and sharing to Moments.
2. The farm's right sidebar includes a share button. Clicking on it will bring up a dialog box with options to share with friends or on Moments. Sharing the farm will take a screenshot of the user's farm page to generate a poster for sharing.
3. The illustrations page includes a share button. Sharing will track the user's collection progress and generate a poster accordingly.
4. All posters will include attractive copy to attract new users, images, and the QR code for the mini-program.

Size: S