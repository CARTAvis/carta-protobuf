.. _image-fitting:

Image fitting
-----------------

Users can fit multiple 2D Gaussian components to the selected file with the image fitting widget. The frontend sends :carta:ref:`FITTING_CALCULATION` with the plane of the image, the shape of the region, the initial values, and other settings. During the fitting, the backend sends :carta:ref:`REQUEST_PROGRESS`. When the fitting is complete, the backend answers with :carta:ref:`FITTING_CALCULATION_ACK`. The frontend chooses the file IDs of the model and the residual image, and leaves them out if it does not want these images.

Users can cancel the requested fitting with the progress widget. The frontend sends :carta:ref:`CANCEL_REQUEST`, and the backend still answers with :carta:ref:`FITTING_CALCULATION_ACK`.

The sequence diagram is shown below:

.. uml::
    
    skinparam style strictuml
    hide footbox
    title Image Fitting
    
    actor User
    box "Client-side"
    participant Frontend
    end box
    
    box "Server-side" #lightblue
    participant Backend
    end box

    User -> Frontend : Set fitting parameters
    activate Frontend
    Frontend -> Backend : FITTING_CALCULATION
    activate Backend
    Backend -> Backend : Setup 2D Gaussian fitting
    loop
        Backend -> Backend : One fitting iteration
        Frontend <-- Backend : REQUEST_PROGRESS
    end
    User -> Frontend : (Cancels the requested fitting)
    Frontend -> Backend : (CANCEL_REQUEST)
    Frontend <-- Backend : FITTING_CALCULATION_ACK
    deactivate Backend
    User <-- Frontend : Displays fitting results
    deactivate Frontend

