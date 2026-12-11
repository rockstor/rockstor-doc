.. _rpm_install:

Install on Vanilla openSUSE/SuSE SLES
=====================================

Our installer profiles (`<https://github.com/rockstor/rockstor-installer>`_),
and consequently our pre-built installers,
deviate only a little from openSUSE’s JeOS / Minimal appliance profiles.
As a result,
one can manually configure a Vanilla openSUSE/SuSE SLES install to host the `rockstor` rpm package.

.. warning::

    **For advanced users only**

    This install method is predominantly for developers or advanced users.
    Please note our undesirable **permissive** mode requirement of SELinux.
    Pull requests welcome with well-defined SELinux policies to facilitate **enforcement** mode.

This procedure, which is **not recommended or supported**,
constitutes adding the relevant Rockstor repository to a dedicated openSUSE / SuSE SLES install.

**The following are prerequisites:**

- A **"Standard"** install; i.e. **NOT Immutable**.
- No "Desktop" or "Server" Functions selected: our *rockstor* package will pull-in what is required.
- **SELinux in Permissive mode.** or unselected during install.
- OS version in installer core profiles; see: `rockstor-installer <https://github.com/rockstor/rockstor-installer>`_.
  'MicroOS' & 'Leap Micro' are not supported.
- Systemd multipathd.service must **NOT** be enabled: compatibility contributions welcome.
- Internet connection allowing PyPi access: required by the rockstor.build systemd service's initial invocation.

.. warning::

    Please note that Rockstor is not yet Multi-path controller compatible.

For recommended openSUSE versions see our `downloads page <https://rockstor.com/dls.html>`_.

.. _rpm_install_procedure:

Procedure
---------

Instantiate a Rockstor package repository; all are multi-arch.

.. note::

    In the following replace `leap/16.1` with your chosen OS version; if different.
    The executing user must be 'root',
    or have sudo privileges: such as the Agama installer created Administrator user.
    In the latter case precede all commands that follow on this page with "sudo".

.. code-block:: console

    rpm --import https://rockstor.com/ROCKSTOR-GPG-KEY
    zypper addrepo -f http://updates.rockstor.com:8999/rockstor-testing/leap/16.1/ Rockstor-Testing
    zypper --non-interactive --gpg-auto-import-keys refresh

Finally, install and enable/start Rockstor via its systemd services cascade.

.. note::

    In the following replace `X.X.X-X` with your preferred rockstor package version.
    For available `rockstor` package versions, per OS version, see our `downloads page <https://rockstor.com/dls.html>`_.

.. code-block:: console

    zypper in --no-recommends rockstor-X.X.X-X
    systemctl enable --now rockstor-bootstrap

Procedure last tested using a Leap 16.1 Agama installer downloaded from: https://get.opensuse.org/server/,
using rockstor-5.5.6-0 and the x86_64 architecture.

.. note::
    Visit our `friendly forum <https://forum.rockstor.com/>`_ for questions, and suggestions for improving these instructions.
    As always, pull requests are welcome: `rockstor-docs <https://github.com/rockstor/rockstor-doc>`_.


