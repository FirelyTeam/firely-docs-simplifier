.. _mermaid:

Mermaid Support
===============

Simplifier renders `Mermaid <https://mermaid.js.org>`_ diagrams: flowcharts, sequence diagrams, class diagrams and the other diagram types Mermaid supports, written as text. You can write a diagram directly on a guide page, or keep it as a file in your project and show it wherever you need it. In the `Mermaid playground <https://simplifier.net/mermaid>`_ you can check that a diagram looks as expected before you add it, and share it with a link.

.. _mermaid_custom_style:

Before you start: custom styles
-------------------------------

The default guide styles load Mermaid since release 2026.6, so with one of them you can skip this section.

If your guide uses a :ref:`custom style <guide_styles>` that you copied before 2026.6, it does not load Mermaid yet, and your diagrams show as text. Update two files of your style:

1. In ``master.html``, add this line to the ``<head>``, next to the other scripts:

   .. code-block:: html

      <script src="{{content}}/styles/dependencies/mermaid@11.15.0/mermaid.min.js"></script>

2. In ``settings.style``, add the Mermaid folder to ``Include``:

   .. code-block:: text

      "Include": [
        ...
        "styles/dependencies/mermaid@11.15.0"
      ]

Step 2 is easy to forget, because the live guide works without it. A published version only gets the folders in ``Include``, so without it, its diagrams show as text. See :ref:`guide_styles` for how a style's files work.

In-Line Diagrams
----------------

To write a diagram directly on a guide page, put it in a ``<mermaid>`` tag.

Example:

.. code-block:: text

   <mermaid>
   sequenceDiagram
     Client->>Server: GET Patient/123
     Server-->>Client: Patient
   </mermaid>

The ``Insert snippet`` menu of the IG editor has Mermaid examples to start from.

File-Based Diagrams
-------------------

You can also add Mermaid files to your project, like any other file. Supported file extensions are:

* ``.mmd``
* ``.mermaid``

The page of a Mermaid file in your project shows the diagram.

Rendering Diagrams
------------------

To display a Mermaid file in your guide, use the ``{{render}}`` placeholder.

Syntax:

.. code-block:: text

   {{render:diagrams/flow.mmd}}

The same placeholder shows the diagram in the summary text on a project's ``Introduction`` page, and in issues and comments. A diagram in a tab that is closed when the page loads is drawn when the tab opens.

When a diagram has a syntax error, Simplifier shows the error message instead of the diagram.
