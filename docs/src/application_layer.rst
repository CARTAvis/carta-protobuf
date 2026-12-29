.. _application-layer:

Application Layer
-----------------

Interface communication messages fall into three overall categories:

-  **Control messages** (along with any associated acknowledgement responses), which are used to modify the state of the backend from the frontend, such as opening a file or changing the view of an image. Each of these messages has zero or one acknowledgement. Message names for this category follow the naming convention :f2b:`MESSAGE_NAME` and :b2f:`MESSAGE_NAME_ACK`
-  **Request messages** (along with the required responses), which are used to ask the backend for information or for a calculation, such as a file list or moment images. Each request has exactly one final answer, also after an error or a cancellation. Before it, the backend can send progress messages. The answer has the ID of the request in its header. Message names for this category follow the naming conventions :f2b:`MESSAGE_NAME_REQUEST` and :b2f:`MESSAGE_NAME_RESPONSE`, or :f2b:`MESSAGE_NAME` and :b2f:`MESSAGE_NAME_ACK`
-  **Data flow messages**, which give several results for one message of the frontend. Examples are image tiles, contours and the results of live analyses. There is no prescribed message naming convention. See :ref:`data-streaming`.

Each answer has an :carta:ref:`Outcome`, with an error code, a text for the user, and notes about a success that the user should know. An answer without it is an error of the protocol. The only exception is :carta:ref:`REGISTER_VIEWER_ACK`, because programs of all ICD versions have to read it. :carta:ref:`ERROR_DATA` is only for errors that belong to no answer.

**Implementation note:** A newer request can make an earlier one useless. For example, moving the cursor across the image sends many :carta:ref:`REGION_ANALYSIS` messages with the same ``analysis_id``, and each replaces the one before. The backend should drop work that was replaced, that was cancelled, or whose file was closed.

**Message definitions shown in** :f2b:`blue` **are used for frontend ->backend communication. Message definitions shown in** :b2f:`red` **are used for backend->frontend communication.**

