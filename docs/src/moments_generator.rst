.. _moments-generator:

Moments generator
-----------------

The moment generator should allow users to generate moment images from a cube interactively with the GUI. The interactivity should happen with a spectral line profile plot as usually we need information from spectral line profiles (line spectral/intensity distributions) to decide the control parameters of the moment generator. This could happen with the existing spectral profile widget, or, with a dedicated moment generator widget/dialogue with a spectral line profile plot.

CARTA should provide the following kinds of moments (sensible name in bold) as supported by CASA:

-  moments = -1 - **mean value of the spectrum**
-  moments = 0 - **integrated value of the spectrum**
-  moments = 1 - **intensity weighted coordinate**; traditionally used to get "velocity fields"
-  Moments = 2 - **intensity weighted dispersion of the coordinate**; traditionally used to get "velocity dispersion"
-  moments = 3 - **median value of the spectrum**
-  moments = 4 - **median coordinate**
-  moments = 5 - **standard deviation about the mean of the spectrum**
-  moments = 6 - **root mean square of the spectrum**
-  moments = 7 - **absolute mean deviation of the spectrum**
-  moments = 8 - **maximum value of the spectrum**
-  moments = 9 - **coordinate of the maximum value of the spectrum**
-  moments = 10 - **minimum value of the spectrum**
-  moments = 11 - **coordinate of the minimum value of the spectrum**

The newly generated moment images (multiple moments can be generated at the same time) should be loaded and appended (and match spatially) in CARTA. The frontend chooses the file IDs of the new images. CARTA should also support the capability to export the images as files in the following formats:

-  CASA image format
-  FITS image format
-  HDF5-IDIA schema image format (TBD; post v1.4)

We create temporary moment images in the backend. Then if users want to keep the results, the “save image” option in the file menu should be used where filename and file type can be defined. If users don’t do the “save image” step, those images should be deleted when the session is closed.

The interactivity with the spectral profile widget should include the following:

#. Text fields to specify spectral ranges to generate moments. This includes:

-  Channel
-  Velocity
-  Frequency
-  Stokes

These text fields (except Stokes) are linked to the selection via the cursor directly on the spectral plot. Users can drag on the spectral plot to define a range in the spectral axis.

2. Text fields to define masks for the intensity values. Users can define a range of intensity values to be included in the moment calculations. For example, usually we will apply a threshold (e.g., >= 5-sigma) to the cube to compute moment 1 and moment 2. These text fields are linked to the selection via the cursor directly on the spectral plot. Users can drag on the spectral plot to define thresholds for moments.

As image cubes might be extremely large, the moment generator in CARTA should support an accurate progress bar (CASA provides "multiple" 0-100% progress bars which is misleading and does not provide useful information) and most importantly, the ability of cancellation.

The frontend sends :carta:ref:`MOMENT_CALCULATION` with the image, the range of channels, the Stokes parameter, the shape of the region, and a file ID for each moment. The answer says for each moment whether it could be made, so one that fails does not take the others with it.

.. uml::

    skinparam style strictuml
    hide footbox
    title Generate moment images

    actor User
    box "Client-side" #EDEDED
    participant Frontend
    end box

    box "Server-side" #lightblue
    participant Backend
    end box
    User -> Frontend : Requests moment images
    activate Frontend
    Frontend -> Backend : MOMENT_CALCULATION
    activate Backend
    loop
        Frontend <-- Backend : REQUEST_PROGRESS
        User <-- Frontend : Updates progress bar
    end
    Frontend <-- Backend : MOMENT_CALCULATION_ACK
    deactivate Backend
    loop For each new image
        Frontend -> Backend : SET_IMAGE_VIEW
        activate Backend
        Frontend <-- Backend : FRAME_SYNC (start)
        Frontend <-- Backend : RASTER_TILE_DATA
        Frontend <-- Backend : PLANE_HISTOGRAM
        Frontend <-- Backend : FRAME_SYNC (end)
        deactivate Backend
    end
    User <-- Frontend : Displays images
    deactivate Frontend

.. uml::

    skinparam style strictuml
    hide footbox
    title Cancel the generation of moment images

    actor User
    box "Client-side" #EDEDED
    participant Frontend
    end box

    box "Server-side" #lightblue
    participant Backend
    end box
    User -> Frontend : Requests moment images
    activate Frontend
    Frontend -> Backend : MOMENT_CALCULATION
    activate Backend
    Frontend <-- Backend : REQUEST_PROGRESS
    User <-- Frontend : Updates progress bar
    User -> Frontend : Cancels
    Frontend -> Backend : CANCEL_REQUEST
    Backend -> Backend : Stops calculation
    Frontend <-- Backend : MOMENT_CALCULATION_ACK\n(ERROR_CANCELLED)
    deactivate Backend
    deactivate Frontend

PV images work in the same way, with :carta:ref:`PV_CALCULATION` and :carta:ref:`PV_CALCULATION_ACK`. For a PV preview, the frontend sends a :carta:ref:`PV_PREVIEW_REQUEST` each time the line or a setting changes. A new request with the same ``preview_id`` replaces the earlier one, and the backend answers each request that was not replaced with :carta:ref:`PV_PREVIEW_IMAGE`. :carta:ref:`CLOSE_PV_PREVIEW` ends the preview.
