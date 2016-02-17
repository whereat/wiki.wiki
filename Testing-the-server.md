To test the server, we've been using wscat, a websocket client node application.

# Installing wscat

`npm install --global wscat`

# Using wscat

To connect to a running whereat-location-server, run 

`wscat -c localhost:5000/locations/websocket`

This should drop you into a console from which you can send and receive messages.