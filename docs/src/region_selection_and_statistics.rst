.. _region-selection-and-statistics:

Region selection and statistics
-------------------------------

.. _Regions:

Regions
~~~~~~~

Only the frontend keeps the regions. Creating, changing or removing a region needs no message by itself. When a widget shows a result of a region, the frontend sends the shape of the region with the request. ``reference_file_id`` in :carta:ref:`RegionShape` says in which image's pixels the shape is, such as when the region was drawn on another matched image. The backend then transforms it.

.. _Region analyses:

Region analyses
~~~~~~~~~~~~~~~

:carta:ref:`REGION_ANALYSIS` asks for one calculation of one region, in one plane of one image:

-  ``statistics``: the statistics that need one pass over the pixels, such as the sum and the mean
-  ``quantiles``: the median and other statistics that need sorted values
-  ``spectrum`` and ``quantile_spectrum``: the same statistics for each channel
-  ``histogram``: of one channel, or of all channels. The bins have the same width in the values, or with ``asinh`` in their inverse hyperbolic sine, for a logarithmic axis
-  ``point``: the value and the spatial profiles of a pixel, or the profile along a line

A region with statistics, a spectrum and a histogram has three analyses. The region is left out for the whole image. The frontend calculates the other statistics from those that it gets, such as the flux density from the sum.

The answers are :carta:ref:`REGION_ANALYSIS_DATA` messages. A calculation that takes long sends its progress and partial results. The last message has a ``progress`` of 1, also after a failure.

.. uml::

    skinparam style strictuml
    hide footbox
    title Showing a spectral profile

    actor User
    box "Client-side" #EDEDED
    participant Frontend
    end box

    box "Server-side" #lightblue
    participant Backend
    end box
    User -> Frontend : Selects a region\nin the spectral profiler
    activate Frontend
    Frontend -> Backend : REGION_ANALYSIS
    activate Backend
    Frontend <-- Backend : REGION_ANALYSIS_DATA\n(partial)
    User <-- Frontend : Displays partial profile\nand progress bar
    Frontend <-- Backend : REGION_ANALYSIS_DATA\n(complete)
    deactivate Backend
    Frontend -> Frontend : Keeps the result
    User <-- Frontend : Displays profile
    deactivate Frontend

.. _Live analyses:

Live analyses
~~~~~~~~~~~~~

An analysis with ``is_live`` is calculated again when the image shows another channel. With ``is_following_stokes``, it also follows the Stokes parameter. The frontend chooses its ``analysis_id``. A new live analysis with the same ID replaces the earlier one, and :carta:ref:`CANCEL_REQUEST` with the ID of its newest request ends it. Without ``is_live``, the analysis answers once.

While the user moves a region, the frontend sends the analysis with ``is_draft`` for each new shape. The spectra of a draft have only the statistics on the screen, and the frontend does not keep them. When the user lets the region go, the frontend sends the analysis without ``is_draft``.

.. uml::

    skinparam style strictuml
    hide footbox
    title Moving a region

    actor User
    box "Client-side" #EDEDED
    participant Frontend
    end box

    box "Server-side" #lightblue
    participant Backend
    end box
    User -> Frontend : Moves region
    activate Frontend
    loop While the user moves the region
        Frontend -> Backend : REGION_ANALYSIS\n(is_draft)
        activate Backend
        Frontend <-- Backend : REGION_ANALYSIS_DATA
        deactivate Backend
        User <-- Frontend : Updates plots
    end
    User -> Frontend : Lets the region go
    Frontend -> Backend : REGION_ANALYSIS
    activate Backend
    Frontend <-- Backend : REGION_ANALYSIS_DATA
    deactivate Backend
    User <-- Frontend : Updates plots
    deactivate Frontend

.. _Cursor updates:

Cursor updates
~~~~~~~~~~~~~~

The cursor is a live analysis of a point. The answer has the value of the pixel and the profiles that the frontend asked for. It also has the coordinates of the pixel that was read, because only the backend knows them in a matched image. A spectral profiler that follows the cursor has a live spectrum of the same point.

.. _Per-cube histograms:

Per-cube histograms
~~~~~~~~~~~~~~~~~~~

A histogram of the whole cube is a ``histogram`` analysis with ``is_cube``. It can take a long time, so the backend sends the progress and partial results, and the frontend asks the user first. The user can cancel it.

.. uml::

    skinparam style strictuml
    hide footbox
    title Calculating a per-cube histogram

    actor User
    box "Client-side" #EDEDED
    participant Frontend
    end box

    box "Server-side" #lightblue
    participant Backend
    end box
    User -> Frontend : Selects per-cube histogram
    activate Frontend
    User <-- Frontend : Warns user of possible delay
    User -> Frontend : Confirms selection
    Frontend -> Backend : REGION_ANALYSIS
    activate Backend
    loop
        Frontend <-- Backend : REGION_ANALYSIS_DATA\n(partial)
        User <-- Frontend : Displays progress
    end
    User -> Frontend : (Cancels calculation)
    Frontend -> Backend : (CANCEL_REQUEST)
    Frontend <-- Backend : REGION_ANALYSIS_DATA\n(complete or ERROR_CANCELLED)
    deactivate Backend
    User <-- Frontend : Displays histogram
    deactivate Frontend
