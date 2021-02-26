# Setup

### Prerequisites 
Go to /client folder and create a .env file and paste the following key into it:
> REACT_APP_GOOGLE_API_KEY=AIzaSyC144idz9U8N6FQaSWBWd0LGLgDpbWz3a4  

Go to /server folder and create a .env file and paste the following key into it: 
> DB_CONNECTION=mongodb+srv://Jonathan:Jonathan123@cluster0.2rpdj.mongodb.net/<dbname>?retryWrites=true&w=majority
### Startup
1. Open 2 powershell terminals, one for the client and one for the server
2. The first powershell terminal needs to:
* cd server
* npm install
* npm start
3. The second powershell terminal needs to:
* cd client
* npm install
* npm start