.. _data-cube-navigation:

Data cube navigation
--------------------

The frontend sends :carta:ref:`SET_IMAGE_VIEW` to show another channel or Stokes parameter, or another part of an image. It also sends this message after an image is opened, with the first channel and Stokes parameter. The backend answers with :carta:ref:`RASTER_TILE_DATA` messages.

Tiled rendering splits the image into individual square tiles (defaulting to 256 pixels in width), and renders the image progressively as tiles arrive from the backend. This is more efficient when exploring a large image, as it reuses data when panning and zooming around the image. Images are downsampled by a power of 2.

In addition, contour rendering can be used on files. The contours for an entire channel are generated when the frontend sends the :carta:ref:`SET_CONTOUR_PARAMETERS` command. The frontend subscribes to all :carta:ref:`CONTOUR_IMAGE_DATA` messages. Currently, contour renders are automatically updated when the user changes channel or plays an animation. Contours are delivered in separate chunks by the backend, so that the user can see the contours as they are delivered to the frontend, and can get an idea of how long the contour fetching will take.

.. _Zooming and panning:

Zooming and panning
~~~~~~~~~~~~~~~~~~~

The frontend can request specific tiles of an image to be delivered. Tiles are specified using the widely used a `tiled web map <https://en.wikipedia.org/wiki/Tiled_web_map>`__ convention (commonly used in GIS and online image viewer software). Each tile is defined by three coordinates: The layer, x and y coordinates. The zeroth layer consists of the entire image, down-sampled until it is stored in a single tile, with both width and height less than or equal to a chosen tile size (defaulting to 256 pixels, but this may increase in future to 512 pixels for large format screens). The tile size must be a multiple of four, due to the ZFP algorithm’s block size. Each subsequent layer doubles in width and height, to the point where the highest layer (*N*) contains the entire image in full resolution, split into fixed-size tiles (tiles along the right and top edges of the image will have reduced width and height respectively).

Tile coordinates (``layer``, ``x`` and ``y``) are encoded into a single 32-bit integer before sending. There are two primary reasons for this:

-  Using a struct as a key in a map on either frontend or backend would be more complicated, and require a custom hash function. JavaScript ``Map`` objects do not support this. Storing tiles within a map-of-maps-of-maps would be less efficient.
-  Encoding and decoding an array of structs in a protocol buffer object would be less efficient in terms of CPU time and network storage

The encoded integer consists of:

-  12 bits for the X and Y coordinate. This limits the implementation to at most 4096 tiles along either axis. With a default tile size of 256 pixels, this means images must be smaller than 1.04 million pixels in width and height.
-  7 bits for the layer coordinate. This limits the implementation to 128 layers. However, this limitation is artificial, since at most 12 layers will be required, given the above limitation of 4096 tiles
-  1 bit left over, because JavaScript bit shifting is done on signed integers, rather than unsigned

Encoding and decoding is a simple and lightweight process using some bit shifting. A single line JavaScript function to encode is:

``(x, y, layer) => (layer << 24) | (y << 12) | x;``

When a user zooms or pans, the frontend sends :carta:ref:`SET_IMAGE_VIEW` without ``new_plane``. The message has two lists of tiles:

-  ``new_tiles`` are the tiles that the frontend does not have and has not asked for. The backend delivers them in the order of the list, so the most important tiles come first.
-  ``visible_tiles`` are all tiles in view. The backend can leave out tiles of earlier messages that are not in view any more.

Tile data is delivered by the backend using the :carta:ref:`RASTER_TILE_DATA` stream. This allows the backend to send one or more raster tiles with the same compression format and quality to the frontend. Each time a tile is delivered to the frontend, the image is re-rendered.

.. uml::
    
    skinparam style strictuml
    hide footbox
    title Altering image view
    
    actor User
    box "Client-side" #EDEDED	
            participant Frontend
    end box
    
    box "Server-side" #lightblue
    	participant Backend
    end box
    User -> Frontend: Pans or zooms image
    activate Frontend
    Frontend -> Backend : SET_IMAGE_VIEW
    activate Backend
    Frontend <-- Backend : RASTER_TILE_DATA
    User <-- Frontend: Displays updated image
    Frontend <-- Backend : RASTER_TILE_DATA
    User <-- Frontend: Displays updated image
    Frontend <-- Backend : RASTER_TILE_DATA
    User <-- Frontend: Displays updated image
    deactivate Backend
    deactivate Frontend
    

.. _Channel navigation:

Channel navigation
~~~~~~~~~~~~~~~~~~

To change the channel or the Stokes parameter, the frontend sends :carta:ref:`SET_IMAGE_VIEW` with ``new_plane`` and the tiles that it needs. The backend answers with a frame: all data of the new plane, between two :carta:ref:`FRAME_SYNC` messages. The data are the tiles, the histogram that the image is drawn with (:carta:ref:`PLANE_HISTOGRAM`), and the contours and vectors if these are set. All of them have the same ``frame_id``.

Unlike when zooming and panning, the frontend waits for the end of the frame before it shows the new plane. The end says for each plane whether it failed or was dropped. The live analyses of the image are calculated again after the plane changes, see :ref:`region-selection-and-statistics`.

.. uml::

    skinparam style strictuml
    hide footbox
    title Altering image channel

    actor User
    box "Client-side" #EDEDED
    participant Frontend
    end box

    box "Server-side" #lightblue
    participant Backend
    end box
    User -> Frontend : Changes channel\nor Stokes
    activate Frontend
    Frontend -> Backend : SET_IMAGE_VIEW\n(with new_plane)
    activate Backend
    Frontend <-- Backend : FRAME_SYNC (start)
    Frontend <-- Backend : RASTER_TILE_DATA
    Frontend <-- Backend : RASTER_TILE_DATA
    Frontend <-- Backend : PLANE_HISTOGRAM
    Frontend <-- Backend : FRAME_SYNC (end)
    User <-- Frontend : Displays updated\nimage
    Backend -> Backend : Calculates\nlive analyses
    Frontend <-- Backend : REGION_ANALYSIS_DATA
    deactivate Backend
    User <-- Frontend : Displays updated\nplots
    deactivate Frontend

.. _Channel map:

Channel map
~~~~~~~~~~~

A channel map shows several channels of an image, each in a panel. The frontend sends :carta:ref:`SET_CHANNEL_MAP_VIEW` with the channel of each panel, and with the channels and tiles that it does not have yet. Each channel comes as a frame of its own. The channel of the image itself stays as it is. The frontend confirms the frames with :carta:ref:`FRAME_RECEIVED`, so that the backend does not send more than the frontend can take.

Images that are drawn together, such as matched images or the layers of a color blending, have a map each. The same position in ``visible_channels`` is the same panel in all of them, and -1 is a panel for which an image has no channel. The backend goes from panel to panel, so that the layers of a panel come together.

Contours and vectors come after the tiles of a channel, in frames of their own. The frontend names the channels whose lines it does not have. After a change of the settings or of the Stokes parameter, the backend sends the lines of all channels in view again. If the contours of a map have too many vertices, a level stops in all channels, and its last part has the reason.

.. _Animation:

Animation
~~~~~~~~~

The frontend starts an animation with :carta:ref:`START_ANIMATION`. This message has the images that take part, each with its places at the steps and its tiles in view, the number of steps, the first step, and the frame rate. The backend answers with :carta:ref:`START_ANIMATION_ACK`, and then sends a frame for each step at a regular interval. A frame has the data of all images that are shown: tiles, histograms, contours and vectors. The live analyses of the images are updated too. They can leave out channels if they are slower than the animation.

The frontend sends :carta:ref:`FRAME_RECEIVED` when it is done with a frame. This keeps the backend from sending frames faster than the frontend can show them. The message also confirms the earlier frames of the same animation.

If the user zooms or pans during an animation, or if an image comes into view, the frontend sends :carta:ref:`SET_IMAGE_VIEW` without ``new_plane``. The backend uses the new tiles from the next frame on.

To stop, the frontend sends :carta:ref:`STOP_ANIMATION`, and then :carta:ref:`SET_IMAGE_VIEW` with the channel that it shows.

.. uml::

    skinparam style strictuml
    hide footbox
    title Animation playback

    actor User
    box "Client-side" #EDEDED
    participant Frontend
    end box

    box "Server-side" #lightblue
    participant Backend
    end box
    User -> Frontend : Requests animation\nplayback
    activate Frontend
    Frontend -> Backend : START_ANIMATION
    activate Backend
    Frontend <-- Backend : START_ANIMATION_ACK
    loop For each step
        Frontend <-- Backend : FRAME_SYNC (start)
        Frontend <-- Backend : Tiles, histograms, contours\nand vectors of the images
        Frontend <-- Backend : FRAME_SYNC (end)
        User <-- Frontend : Displays updated images
        Frontend -> Backend : FRAME_RECEIVED
        Frontend <-- Backend : REGION_ANALYSIS_DATA
    end
    User -> Frontend : Stops playback
    Frontend -> Backend : STOP_ANIMATION
    Frontend -> Backend : SET_IMAGE_VIEW
    Frontend <-- Backend : RASTER_TILE_DATA
    deactivate Backend
    deactivate Frontend
