OPRD-route
==========

|gold| |silver| |bronze|

.. |gold| image:: https://img.shields.io/badge/Gold-0%2F293%20routes-lightgrey
.. |silver| image:: https://img.shields.io/badge/Silver-0%2F1635%20routes-lightgrey
.. |bronze| image:: https://img.shields.io/badge/Bronze-0%2F1284%20routes-lightgrey

OPRD-route turns multi-step synthesis routes reported in the literature into structured, machine-readable data.
It starts with process chemistry papers from *Organic Process Research & Development* (OPRD) and then extends to the wider synthetic chemistry literature.

Routes developed for manufacturing hold information that reaction-level databases lose: the order of steps, the overall strategy and the choices that make a route practical at scale. Structured route data is needed to train and evaluate synthesis planning tools at the route level, and to compare the routes chemists design with the ones algorithms propose.

1. Candidate papers
---------------------

**A. Gold** (``papers/gold.csv``, 293 papers)

OPRD papers set aside by hand while collecting targets for OPRD-target, because their routes are high quality,
detailed and informative. Gold is the first priority for digitalization.

**B. Silver** (``papers/silver.csv``, 1635 papers)

All other OPRD papers (1997–2022) that report a multi-step route. They were screened by hand during target collection
but not selected for Gold.

**C. Bronze** (``papers/bronze.csv``, 1284 papers)

Papers from five synthetic chemistry journals (1997–2022): *The Journal of Organic Chemistry*, *Synthesis*, *Organic Letters*,
*Synthetic Communications* and the *Journal of the American Chemical Society*. An NLP model was applied to titles and abstracts
selected papers that report a multi-step route and then kept those classified as manufacturing-like rather than total synthesis-like.
Bronze has not been checked by hand and is dynamic: it will change as the NLP model is retrained and new
journals are added.

2. Digitalized routes
---------------------

Digitalized routes will be stored in ``routes/``, one JSON file per route, following the format of
the `Chemistry by Design dataset <https://github.com/chemistry-by-design/cbyd>`_.

Digitalization has not started yet. Gold routes will be added first.

