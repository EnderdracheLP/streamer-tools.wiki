### Retrieving data
**HTTP Endpoints**

The HTTP endpoints for retrieving Data are as follows,
- `http://[Your Quests ip]:53502/data` will give you the standard json output with all the information.
- `http://[Your Quests ip]:53502/cover/cover.jpg` for the coverImage as jpg file.
- `http://[Your Quests ip]:53502/cover/cover.png` for the coverImage as png file.
- `http://[Your Quests ip]:53502/cover/base64` for receiving the image as jpg encoded in base64 starting with the `data:image/jpg;base64,` header.
- `http://[Your Quests ip]:53502/cover/base64/png` for receiving the image as png encoded in base64 starting with the `data:image/png;base64,` header.
