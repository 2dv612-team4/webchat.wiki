
## Preconditions installation guide 

- Download and install the latest lts version of [Nodejs](https://nodejs.org/en/)(6.9) if not already installed.
- Install and start [mongodb](https://www.mongodb.com/) or have accses to a mongodb database link.

## Webchat installation guide 

- Download the latest release as zip [webchat.](https://github.com/2dv612-team4/webchat/releases)
- Unzip downloaded file.
- Open unziped folder in terminal. 
- Enter `npm install` in terminal and press enter.
- Type `MONGODB_URI=` ( your mongodb url ) in terminal folowed by `npm start`.
  - Example: `MONGODB_URI=mongodb://localhost/WebChat npm start`.
  - If everything worked the server should print `Server started on 4000` and `db open` in the terminal. 
- Open your browser and go to `http://localhost:4000/` where you can start chatting.

