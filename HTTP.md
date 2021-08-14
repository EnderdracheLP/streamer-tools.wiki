<h2> Retrieving data </h2>

#### Endpoints

The HTTP endpoints for retrieving Data are as follows, 
- `http://[Your Quests ip]:53502/data` <br> will give you the standard json output with all the information.
- `http://[Your Quests ip]:53502/positions` <br> will give you saber and head positions as json. May crash the game
- `http://[Your Quests ip]:53502/cover/cover.jpg` <br> coverImage as jpg file.
- `http://[Your Quests ip]:53502/cover/cover.png` <br>coverImage as png file.
- `http://[Your Quests ip]:53502/cover/base64` <br> for receiving the image as jpg encoded in base64 starting with the `data:image/jpg;base64,` header.
- `http://[Your Quests ip]:53502/cover/base64/png` <br> for receiving the image as png encoded in base64 starting with the `data:image/png;base64,` header.
- `http://[Your Quests ip]:53502/info` <br> Shows the same info as [Multicast](https://github.com/EnderdracheLP/streamer-tools/wiki/Multicast#-getting-mod-info-and-connection-information-) (mod version, ...) as Json

##### Image Data Format

- Base64 Encoded Images will be sent as `text/html`.

Example `data:image/jpg;base64,/9j/4AAQSkZJRgABAQA...=`

- The `cover.jpg` and `cover.png` endpoints will send the data as `image/filetype` where filetype is the type of the image for example `image/jpg` 