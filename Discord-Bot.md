# Creating a Discord Bot - Step-by-Step Guide

## Prerequisites
- Discord Account: You'll need a Discord account to create and manage your bot.
- Developer Access: You'll need access to the Discord Developer Portal (https://discord.com/developers/applications).

## Step 1: Create a New Application
1. Go to the Discord Developer Portal.
   [Discord Developer Portal](https://discord.com/developers/applications)
3. Click on "New Application" and give it a name (this will be your bot's name).
4. Click "Create

![image](https://github.com/gyfantidis/gendox_documentation/assets/96373640/cc3f798a-5d1d-455e-9546-60fbf8f307dd)


## Step 2: Create a Bot User
1. In your newly created application, go to the "Bot" tab.
2. Click "Add Bot" (in new versions it is omitted).
3. Customize your bot's avatar and username if needed.
4. Under the "Token" section, click "Copy" to copy your bot's token (keep this token secure).
5. Set `PUBLIC BOT` as disable.
6. Set ALL `Privileged Gateway Intents`as enable.

 ![image](https://github.com/gyfantidis/gendox_documentation/assets/96373640/d8d43050-80be-46ac-9ca1-3a29b61a800b)


## Step 3: Invite Your Bot to a Server
1. Under the "OAuth2" tab, in the "OAuth2 URL Generator" section, select the required bot permissions.
2. Select bot as `scope`.
3. For `bot permissions` select : 
  - Read Messages/View Channels
  - Send Messages
  - Embed Links
  - Read Message History
  - Use Slash Commands
  - Use Embedded Activies
  - Use Embedded Activities

![image](https://github.com/ctrl-space-labs/gendox-core/assets/96373640/6c21acd8-855f-48ab-bf68-2fb46efa85c6)

4. Copy the generated OAuth2 URL.
5. Open the URL in your web browser and select a server to invite your bot.

   ![image](https://github.com/gyfantidis/gendox_documentation/assets/96373640/c586e529-7bb2-4416-a68a-bdaca0baaa38)


## Step 4: Set Up Your Development Environment
1. Add `JDA`, Maven's depedency
   
   ```code
        <dependency>
            <groupId>net.dv8tion</groupId>
            <artifactId>JDA</artifactId>
            <version>5.0.0-alpha.14</version>
        </dependency>
   ```   


## Step 5: Write Your Bot Code
1. Create a new script or project for your bot.
2. Use the Discord API library for your chosen programming language.
   [Discord API Documentation](https://discord.com/developers/docs/intro)
4. Authenticate your bot using the token you copied earlier.
5. Implement your bot's functionality, including responding to commands and events.

## Step 6: Test Your Bot
1. Run your bot code in your development environment.
2. Join the server where you invited your bot and test its commands and features.

## Step 7: Deploy Your Bot
1. Choose a hosting provider (e.g., Heroku, AWS, VPS) to deploy your bot.
2. Deploy your bot code to the chosen hosting environment.
3. Ensure your bot is running 24/7.

## Step 8: Keep Your Bot Secure
1. Keep your bot token secret and never share it.
2. Implement rate limiting and error handling in your code.
3. Stay updated with the Discord API and library updates.

## Step 9: Document Your Bot
1. Create documentation for your bot's commands and features.
2. Share your bot's documentation with users and collaborators.

## Step 10: Maintain and Enhance Your Bot
1. Listen to user feedback and make improvements to your bot.
2. Continuously update and maintain your bot's codebase.

## Additional Resources
- [Discord Developer Portal](https://discord.com/developers/applications)
- [Discord API Documentation](https://discord.com/developers/docs/intro)

This guide provides a basic overview of creating a Discord bot. You can expand upon it to include more detailed steps and examples depending on your specific bot's functionality and the programming language you're using.

