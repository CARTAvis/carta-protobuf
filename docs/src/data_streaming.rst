.. _data-streaming:

Data streaming
--------------

Many data flows are a request with one answer, such as a file list or a moment calculation. Others give several messages for one request, because the results take time or because they change with the image that is shown. The header of each message has the ID of the request that it belongs to, so the frontend always knows what a result is for.

The backend keeps no regions and no requirements. Each request has everything that its calculation needs: the image, the channel, the Stokes parameter, the shape of the region and the settings. The frontend keeps the complete results, and does not ask again for a result that it has.

Two kinds of data come without a new request:

-  **Live analyses.** A :carta:ref:`REGION_ANALYSIS` with ``is_live`` is calculated again whenever the image shows another channel, also during an animation. See :ref:`region-selection-and-statistics`.
-  **The data of a shown plane.** After a new channel or Stokes parameter, the backend sends the tiles and the histogram of the plane, and its contours and vectors if these are set. All messages of one step have the same ``frame_id``, between two :carta:ref:`FRAME_SYNC` messages. See :ref:`data-cube-navigation`.

Some examples of data streams:

-  :carta:ref:`SET_IMAGE_VIEW` with ``new_plane``: a frame with the tiles, the histogram, the contours and the vectors of the plane. The live analyses of the image follow.
-  :carta:ref:`SET_IMAGE_VIEW` without ``new_plane``: only the new tiles, such as after a zoom.
-  :carta:ref:`START_ANIMATION`: a frame for each step, and the live analyses of the images.
-  :carta:ref:`REGION_ANALYSIS`: one or more :carta:ref:`REGION_ANALYSIS_DATA` messages with the progress, and partial results if the calculation takes long.
-  :carta:ref:`SET_CONTOUR_PARAMETERS` and :carta:ref:`SET_VECTOR_OVERLAY_PARAMETERS`: the contours or vectors of the image, in parts.

.. _Progress and cancellation:

Progress and cancellation
~~~~~~~~~~~~~~~~~~~~~~~~~

Long requests send :carta:ref:`REQUEST_PROGRESS` with the ID of the request. An analysis has its progress in :carta:ref:`REGION_ANALYSIS_DATA` instead.

The frontend stops a request with :carta:ref:`CANCEL_REQUEST`. This message has no answer of its own. The request that it stops still gets its one answer: a success if the calculation was already done, and ``ERROR_CANCELLED`` otherwise.
