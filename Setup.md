# Setup

### Prerequisites 
Go to `/client` folder and create a `.env` file and create the following variables:
```
REACT_APP_GOOGLE_API_KEY=GOOGLE_MAPS_API_HERE
REACT_APP_SPOTIFY_CLIENT_ID=SPOTIFY_API_CLIENT_ID_HERE
REACT_APP_SPOTIFY_CLIENT_SECRET=SPOTIFY_CLIENT_SECRET_HERE
```
- Get your Spotify keys from their [dashboard](https://developer.spotify.com/dashboard/login) and add `http://localhost:3000/home` as a redirect URI
- Get your [Google Maps key](https://developers.google.com/maps/gmp-get-started)

Go to `/server` folder and create a `.env` add the following values: 
```
DB_CONNECTION=mongodb://<username>:<password>@<hostname>/<dbname>
SPOTIFY_CLIENT_ID=ID_HERE
SPOTIFY_CLIENT_SECRET=SECRET_HERE
```
- Follow [these steps](https://docs.atlas.mongodb.com/getting-started/) to create your MongoDB Atlas account
### Startup
1. Open 2 powershell terminals, one for the client and one for the server
2. The first powershell terminal needs to:
* `cd server`
* `npm install`
* `npm start`
3. The second powershell terminal needs to:
* `cd client`
* `npm install`
* `npm start`