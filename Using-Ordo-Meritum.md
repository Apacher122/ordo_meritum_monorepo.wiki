# A Note
This platform was intended for my consumption only, but given the effort I've put into it, I'd like to share it with anyone who happens to come across it. With that in mind, this is a BYOK service. In other words, to actually get it to work, you're going to need an API key from any of the supported LLM providers.

# Prerequisites:
* Docker
* Go
* Node.js & npm
* An API Key from any supported LLM provider (Gemini and Cohere are currently the only working providers).

# Setup:

1. Clone the repo.
2. Set up environment variables: Create a .env file in the root directory and another file called docker-compose.override.yml 
      * I will put in some documentation soon that describes what should go in both.
3. Install frontend dependencies:
```
cd electron-frontend
npm install
cd ..
```
4. Run the server/background tasks:
docker compose up --build