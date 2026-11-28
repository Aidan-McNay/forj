Installation
==========================================================================

``forj_python`` is published on `PyPI <https://pypi.org/project/forj_python/>`_,
and can accordingly be installed with ``pip`` like other packages:

.. code-block:: bash

   pip install forj_python

.. note::
   Wheels are available for most platforms; see the PyPI page above. If
   your system isn't available, or when using ``--no-binary``, you will
   need to build from ``sdist``, which requires having `Rust/Cargo <https://doc.rust-lang.org/cargo/getting-started/installation.html>`_,
   as well as the `Maturin <https://pypi.org/project/maturin/>`_ backend

Development
--------------------------------------------------------------------------

During development, you may wish to install ``forj_python`` directly from
source, rather than a distribution. Similar to above, this will require
both Rust/Cargo and Maturin installed:

.. code-block:: bash

   cd forj-python/
   maturin develop

This will locally compile the requisite Rust crates and install ``forj_python``
in your current Python environment with ``pip``; if you don't wish this to
be global, using a virtual environment is recommended