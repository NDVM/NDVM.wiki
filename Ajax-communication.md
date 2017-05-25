Ajax communication between node and browser:

Main: ([server/server.js](https://github.com/NDVM/NDVM/blob/master/server/server.js))
- **lib** ([server/ajax/library.js](https://github.com/NDVM/NDVM/blob/master/server/ajax/library.js))
    - lib/getall ``retrives library list and information on selected library``
    - lib/select ``sets the selected library``
    - lib/save ``saves library``
- **media** ([server/ajax/media.js](https://github.com/NDVM/NDVM/blob/master/server/ajax/media.js))
    - media/get ``retrieves all media (matching the filter) from library``
    - media/html5 ``html5 player (true/false)``
    - media/play ``playing back media file``
    - media/rate ``rating a media file``
    - media/extract ``generates thumbnails``
    - media/del ``delete media entries``
- **tag** ([server/ajax/tag.js](https://github.com/NDVM/NDVM/blob/master/server/ajax/tag.js))
    - tag/add ``add tag``
    - tag/set ``update tag``
    - tag/explode ``explode tag``
    - tag/del ``delete tag``
- **root** ([server/ajax/root.js](https://github.com/NDVM/NDVM/blob/master/server/ajax/root.js))
    - root/add ``add path to root collection of library``
- **sys** ([server/ajax/system.js](https://github.com/NDVM/NDVM/blob/master/server/ajax/system.js))
    - sys/dirlist ``querying directory structure``
    - sys/poll ``polling processes``
- **video-stream** ``streams the video to the html5 player``
- **\*** ([server/ajax/file.js](https://github.com/NDVM/NDVM/blob/master/server/ajax/file.js)) ``static file server``
    - cache ``provides data/``
    - \* ``provides the client files: client/``

Other files:
- ([server/ajax/envelope.js](https://github.com/NDVM/NDVM/blob/master/server/ajax/envelope.js)) ``takes care of exception handling and constructing JSON response``

---
Client side:

- (client/ajax/)
    - poll.js ``polling background processes``
    - service.js 
    - services.js ``web services``