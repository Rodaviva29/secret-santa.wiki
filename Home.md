## Technical Requirements

- *WA Business Account for WA API** (free/paid)
- Phone Number without WhatsApp in use

- **Node.js:** v18.0.0 or higher
- **npm:** v6.0.0 or higher

- **pm2:** Optional but recommended. (JS manager)

## Installation

1. Clone the repository: `git clone https://github.com/Rodaviva29/wa-secret-santa.git`
2. Install all dependencies: `npm install`.
3. Change the file `.env.example` to `.env`.
4. Configure the necessary environment variables in `.env`.

5. Start the application: `npm start` or check 6.
6. If you are using pm2 as JS manager, you can use `pm2 start index.js --name name_of_your_choice` instead.

7. Default running Port is 4943, go to **localhost:4943** to check the website!

Some important commands to be ready to go with pm2: pm2 logs/list/start/stop/restart <name_of_your_choice>.
Also you can simple install pm2 with the command: `npm install pm2 -g`.


## WA Setup

It's critical that you create your WA Business Account and add a fresh number you have available without WhatsApp.
When you create a new Meta Business Account, create an App (Business Category) and go to WA Category (API) and add your number.
In that same page, you can go to Message Templates and get API Token.

## Enviroment (.env) Configuration

1. As said, you need to change the default environment file to .env (default is .env.example)

`WA_API_TOKEN`: Your WA TOKEN to use. Watch this video to know you to get a Permanent API Token: https://www.youtube.com/watch?v=gqiBzFlF44c.

`WA_TEMPLATE_NAME:` Your template name when the users get their secret santa friend name through WhatsApp.

`WA_TEMPLATE_LANGUAGE:` Your template language, you can choose that in template configuration (available languages: https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates/supported-languages/, default is: `en`)