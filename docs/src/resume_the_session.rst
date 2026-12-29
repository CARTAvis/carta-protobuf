.. _resume-the-session:

Resume the session
------------------

The backend keeps nothing of a session after the connection is lost. The frontend keeps the whole state, and builds the session again with the usual messages. There is no separate message for it.

When the connection is lost, all requests that wait for an answer fail in the frontend, and an animation stops. After the reconnection:

#. The frontend sends :carta:ref:`REGISTER_VIEWER` with the earlier session ID, and checks the ICD version of the answer.
#. It opens the files again with their earlier file IDs, using :carta:ref:`OPEN_FILE`, :carta:ref:`CONCAT_STOKES_FILES` or :carta:ref:`REMOTE_FILE_REQUEST`.
#. It makes the generated images again, such as moment and PV images. If the source of one was closed, the frontend opens the source in the background and closes it at the end.
#. As soon as an image is there, the frontend sends its view, contours, vectors and analyses again.
#. It opens the catalogs again, with their filters and sorting.

If a file cannot be opened again, the user chooses another file, tries again, or leaves it out. An image that is left out is closed, together with the images that were made from it.

If the size or the date of a file has changed, the frontend drops the results that it has kept for it, and asks for them again.

.. uml::

    skinparam style strictuml
    hide footbox
    title Reconnection

    actor User
    box "Client-side" #EDEDED
    participant Frontend
    end box

    box "Server-side" #lightblue
    participant Backend
    end box
    activate Frontend
    Frontend -> Backend : REGISTER_VIEWER\n(earlier session ID)
    activate Backend
    Frontend <-- Backend : REGISTER_VIEWER_ACK
    loop For each file
        Frontend -> Backend : OPEN_FILE\n(earlier file ID)
        Frontend <-- Backend : OPEN_FILE_ACK
    end
    loop For each generated image, such as a moment image
        Frontend -> Backend : MOMENT_CALCULATION\n(earlier file IDs)
        Frontend <-- Backend : MOMENT_CALCULATION_ACK
    end
    Frontend -> Backend : SET_IMAGE_VIEW, REGION_ANALYSIS, ...
    Frontend <-- Backend : Tiles, results, ...
    deactivate Backend
    User <-- Frontend : Displays the images\nand the plots
    deactivate Frontend
