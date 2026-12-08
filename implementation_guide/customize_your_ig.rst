Customizable IG design 
======================

.. important::

    This feature is available from the Team plan and up. `See the pricing page for details. <https://simplifier.net/pricing>`_




How a style works, its ``master.html``, ``settings.style`` and ``style.css``, and what to update in a custom style after a release, is explained in :doc:`guide_styles`.

Placeholders
^^^^^^^^^^^^
When you are customizing your stylesheet and editing the master HTML template you will notice we have some placeholders available in our templates. 

We have different types of placeholders.  

Information retrieved from the IG settings:
""""""""""""""""""""""""""""""""""""""""""""

* **guide-title** - Renders the guide title.
* **guide-version** - Renders the guide version.
* **guide-fhir-version** - Renders the FHIR version of the IG.

Customizable placeholders:
""""""""""""""""""""""""""
* **breadcrumbs** - Adds a site-wide table of contents. You can add this in the HTML template on the level of your choice. 
* **index:root** - Adds the table of content, with the **levels:x** you can determine how much of the sub-sub folders and pages you want in your table. See :ref:`ig_index_widget` for the full set of ``index`` widget options, including ``levels:x``.


Internal IG content placeholders:
""""""""""""""""""""""""""""""""""


* **page-title** - Renders page title as specified in the IG's tree table. 
* **page** - Renders the navigation index on the right side.
* **page-with-children** - Renders the index tree on the left side. 
* **footer** - Renders the Simplifier footer at the bottom of your IG pages. 
  
Style specific placeholders:
""""""""""""""""""""""""""""

In your Implementation guide you can select three differerent templates: the Ballotable(work in progress), TreeTable and Two Level Menu. If you have a Team plan and up you can customize these as you see fit. It will be worth noting that there a several placeholders specifically made for these templates. 
When using the TreeTable:

* **tree-navigation** - Adds a rendering of the tree to the left side of the IG page. 

.. image:: ../images/TreeIg.png
   :scale: 75%

When using the Two Level Menu:
""""""""""""""""""""""""""""""

* **dropdown-navigation** - Creates a navigation bar with all folders added as items. When a folder has a child page it will render as a dropdown menu. 
* **dropdown-navigation-with-title** - Creates a navigation bar similar to **dropdown-navigation** and adds the IG title as a 'home' button to the left of the navigation bar as seen in the image below. 

.. image:: ../images/TwoLevelIg.png
   :scale: 75%

.. _stylesheet_placeholders:

Stylesheet specific placeholders: 
""""""""""""""""""""""""""""""""""
We do not recommend you alter these unless you have a specific desire to use an older style sheet for a specific version of your guide. 

* **content** - Provides the api for where we resolve the static files. Default templates are resolved from the webserver file server, if a CSS is available we resolve from there. 
* **style-folder** - Provides the folder of your custom style sheet.
* **version** - Specifies the specific version of you style sheet. By default it will select the latest version. 
* **simplifier-rendering-dependencies** - Loads the CSS and JavaScript that Simplifier uses to render FHIR content in your guide, such as tree tables. The default styles use it since release 2026.6. If your custom style was copied from a default style before that, you can replace its own references to these files with ``{{ simplifier-rendering-dependencies }}``, so files that Simplifier adds later reach your guide as well. To show :doc:`Mermaid diagrams <simplifierMermaid>` in a custom style, see :ref:`mermaid_custom_style`.
* **dynamic:versions-banner** - Shows the versions banner of a published guide: an older version says so and links to the latest version, and the live guide says it is a preview. Put it where the banner goes, usually just above ``{{ page }}``. Its script comes with ``{{ simplifier-rendering-dependencies }}``, so the template needs that placeholder as well. The default styles have it since release 2026.7; see :ref:`guide_styles` to add it to a custom style.

Consolidated Metadata Table in Implementation Guides
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

It's now easier to create a consistent table with all the metadata of resources within your Implementation Guides.
Just use the new ``{{metadata:canonicalUrl}}`` widget and a consistent table will be shown with the resource metadata.

.. note::

    A full metadata table with one single widget.

Do you want to customize which fields are included?
Just provide a list as the second attribute, for example:

.. code-block:: text

    {{metadata:canonicalUrl, url, version, publisher}}

CSS-editor
^^^^^^^^^^

From the Team plan and up, the feature "Custom Layout" is available. Here you can create your own custom master template (HTML) and choose your own layout (CSS). When you click on the dorpdown icon in the IG-editor, the CSS-editor will be opened. 

.. image:: ../images/IGEditorSettings.png   
   :scale: 75%

With this editor you can edit your Style Sheet to make overall changes in the overall look and feel of your IG. For example, you may change the color of the navigation bar to blue or add your own logo to it. It is also possible to reset your changes by going back to the original CSS or download the original CSS as a separate file, so you can compare the differences with your own code.

Custom Preview for Your Own Styles in the IG Editor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Want your Implementation Guide to match your branding precisely?
The IG editor already allows you to adjust your own CSS and HTML templates.
Release 2026.1 adds the ability to set a custom preview image for your custom styles.
This preview appears in the list of available styles, so team members can quickly see which look and feel corresponds to which style.

To configure this, add a file called ``preview.png`` in:

.. code-block:: text

    guides/<your guide>/styles/<your style>/

For the best result, use an image size of 250 by 150 pixels.

Here below are a couple of examples that you can use to configure the lay-out of your IG:

.. code-block:: CSS

  /* Change menu bar font color (title, menu & submenu) */
  #ig-viewer .ig-view-content #ig-view-twolevelmenu .header .navbar a {
      color: white;
  }

.. code-block:: CSS
     
    /* Change menu bar background color (only main menu) */
    #ig-viewer .ig-view-content #ig-view-twolevelmenu .header .navbar {
          background-color: red;
    }

.. code-block:: CSS

    /* Change menu bar font color (only main menu) */
    #ig-viewer .ig-view-content #ig-view-twolevelmenu .header .navbar-nav > li > a {
        color: green;
    }

.. code-block:: CSS

    /* Change menu bar hoover item background color and font color (only main menu) */
    #ig-viewer .ig-view-content #ig-view-twolevelmenu .header .navbar-nav > li > a:hover {
        background-color: black;
        color: red;
    }

.. code-block:: CSS

    /* Change menu bar background color (only submenu) */
    #ig-viewer .ig-view-content #ig-view-twolevelmenu .header .navbar .dropdown-menu {
        background-color: yellow;
    }

.. code-block:: CSS

    /* Change menu bar font color (only submenu) */
    #ig-viewer .ig-view-content #ig-view-twolevelmenu .header .navbar .dropdown-menu a {
      color: black;
    }

.. code-block:: CSS

    /* Set logo by using an external image */
    #ig-viewer .ig-view-content #ig-view-twolevelmenu .header a.navbar-brand {
        color: transparent;
        background: url('http://image.png');
        background-position: left center;
        background-size: contain;
        background-repeat: no-repeat;
    }
    
.. code-block:: CSS 

    /* Set the font color of your headers */
    h1, h2, h3, h4{
        color: #DF0101;
    }
    /* Set a background color to level 2 headers */
    h2{
        background-color: #eeecec;
        padding: 0.5em;
    }

Numbered headings
^^^^^^^^^^^^^^^^^^

You can have Simplifier automatically number every heading in your guide. In the IG editor, open **Settings** (the gear icon) and on the **Settings** tab set **Use numbered headings?** to **Yes**. This numbers all Markdown headings (``#`` through ``######``) throughout the guide.

Numbering is continuous across the whole guide, not per page. Each page first gets a number based on its position in the table of contents (for example ``2.24``), and the headings on that page extend it (``2.24.1``, ``2.24.1.1``, and so on). Folder/index pages number their own headings under a ``.0`` branch (``2.24.0``) so they do not collide with the child pages below them. Pages hidden from the table of contents are skipped.

With numbering enabled, each page may have only one top-level heading. Simplifier shows an inline error if a page has two top-level headings, or a heading above the established top level.

Formatting per page
"""""""""""""""""""

You can change how numbers are formatted for a page through its YAML header:

::

   ---
   page-nr-format: Roman
   page-nr-separator: "."
   page-nr-casing: Lower
   ---

- **page-nr-format**: ``Number`` (default), ``Roman``, or ``Alpha``.
- **page-nr-separator**: the separator between levels (default ``.``).
- **page-nr-casing**: ``Upper`` (default) or ``Lower`` (applies to Roman and Alpha).

Start numbering on the home page
""""""""""""""""""""""""""""""""

By default the Home folder is the root of your guide, so numbering starts on the first section below it rather than on the home page itself. To have the numbering start at ``1`` on your landing page, move your guide content into a single sub-folder and point the guide's root table of contents at it:

1. Move all guide content out of ``Home/`` into a new folder, for example ``ig/``, and rename the landing page to ``home.page.md``.

2. Point the top-level ``toc.yaml`` at that folder:

   .. code-block:: yaml

      - name: Table of Contents
        filename: ig

3. In the folder's own ``toc.yaml``, list the pages in order with the home page first:

   .. code-block:: yaml

      - name: Home
        filename: home.page.md
      - name: Specification
        filename: specification
      - name: Downloads
        filename: downloads.page.md

4. Add an ``Index.page.md`` in the folder so the root node renders a table of contents:

   .. code-block:: text

      # {{page-title}}

      {{index:children}}

5. Update any internal links (and, if you list one, your downloads package name) to the new path.

This adds one extra navigation item for the root ("Table of Contents") node. Hide it with a CSS rule that matches its link back to the guide root (replace ``ig`` with your folder name):

.. code-block:: CSS

   /* Hide the Table of Contents menu item (links back to the guide root, e.g. .../ig?version=current) */
   .header .nav.navbar-nav li > a[href$="/ig"],
   .header .nav.navbar-nav li > a[href*="/ig?"] {
       display: none !important;
   }

Search page
^^^^^^^^^^^

You can add a search page to your guide using a Google Custom Search Engine. Create one at https://cse.google.com and set your IG's URL as the domain to be searched. Then paste the snippet into a page (replace the ``cx`` value with your own engine id):

.. code:: html

   <script async src="https://cse.google.com/cse.js?cx=YOUR-CSE-ID"></script>
   <div class="gcse-search"></div>

Results appear once Google has indexed your IG, which can take a little while after you create it.



