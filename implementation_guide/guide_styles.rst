.. _guide_styles:

Custom guide styles
===================

.. important::

    Custom styles are part of the customizable IG design, available from the Team plan and up. `See the pricing page for details. <https://simplifier.net/pricing>`_

A guide's style decides how its pages look: the layout around the content, the navigation, the fonts and colors. Simplifier comes with built-in styles, such as Two Level Menu, TreeTable and FHIR Guide Base Template. A custom style is your own copy of one of them, stored in your project, which you can change as you like.

This page explains how to create a custom style, what to update in an existing one when Simplifier changes, and how the files of a style work together. Already have a custom style? Start with `Updating an existing custom style`_.

Creating a custom style
-----------------------

1. In the guide editor, open the guide settings and select the built-in style to start from.
2. Click **Customize** and give your style a title.
3. Pick the files to copy. Files that already exist in your project are not selected.

Simplifier copies the files to ``<guide folder>/styles/<style name>/`` in your project, where the style name is the title without spaces, and switches the guide to the new style. From then on, your guide uses your copy: Simplifier's updates to the built-in style don't reach it. See `Updating an existing custom style`_ for what to check after a release.

Updating an existing custom style
---------------------------------

A custom style is a copy, so it doesn't get the changes Simplifier makes to the built-in styles. After a release, check the release notes for changes to the master templates, and compare your files with the style you started from. The built-in styles are the reference: customize the same style again in a test guide to see the current files.

.. important::

   A change to ``master.html`` usually needs a change to ``settings.style`` as well. The live guide reads Simplifier's files straight from Simplifier, so it works without the change. A published version only has a copy of the folders in ``Include``, so a link to a folder that is not in it breaks there. Check a published version after changing your style.

Check your style for these:

.. list-table::
   :header-rows: 1
   :widths: 12 48 40

   * - Since
     - ``master.html``
     - ``settings.style``
   * - 2026.2
     - Links to ``styles/dependencies/...`` instead of ``styles/common/...``. See `From styles/common to styles/dependencies`_.
     - The ``styles/dependencies/...`` folders you link instead of ``styles/common``.
   * - 2026.6
     - ``{{ simplifier-rendering-dependencies }}`` in the ``<head>``, after jQuery, instead of direct links to Simplifier's ``main.min.css``, ``rendering.min.css``, ``stu3TreeTable.min.js`` and ``baseTreetable.min.js``. Direct links keep working, but files Simplifier adds later, such as the questionnaire forms and the versions banner of 2026.7, only come with the placeholder.
     - ``styles/dependencies/common`` and ``styles/dependencies/rendering``.
   * - 2026.6
     - Mermaid: ``<script src="{{content}}/styles/dependencies/mermaid@11.15.0/mermaid.min.js"></script>`` in the ``<head>``. See :ref:`mermaid_custom_style`.
     - ``styles/dependencies/mermaid@11.15.0``.
   * - 2026.7
     - ``{{ dynamic:versions-banner }}`` above ``{{ page }}``, to show the versions banner.
     - Nothing to add.

From styles/common to styles/dependencies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Until release 2026.2, the built-in styles loaded their files from ``styles/common`` (and the HL7 style from ``styles/dependencies/hl7``). Since then, each library has its own folder with its version in the name, such as ``styles/dependencies/jquery@2.1.1``, so that styles can use different versions side by side.

``styles/common`` is kept for custom styles copied before 2026.2, but it is no longer complete: it doesn't have the files Simplifier added since, such as the questionnaire forms and the versions banner. To move your style over, change the links in ``master.html``, and the folders in ``Include`` to match:

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - Old link
     - New link, and the folder for ``Include``
   * - ``styles/common/main.min.css``, ``styles/common/rendering/...``
     - ``{{ simplifier-rendering-dependencies }}``; ``styles/dependencies/common`` and ``styles/dependencies/rendering``
   * - ``styles/common/favicon.ico``
     - ``styles/dependencies/common/favicon.ico``
   * - ``styles/common/jquery/...``
     - ``styles/dependencies/jquery@2.1.1/...``
   * - ``styles/common/bootstrap/...``
     - ``styles/dependencies/bootstrap@3.3.6/...``
   * - ``styles/dependencies/hl7/jquery/jquery.min.js``
     - ``styles/dependencies/jquery@3.7.0/jquery.min.js``
   * - ``styles/dependencies/hl7/jquery/jquery-ui.css``
     - ``styles/dependencies/jqueryui@1.11.1/jquery-ui.css``
   * - ``styles/dependencies/hl7/bootstrap/...``
     - ``styles/dependencies/bootstrap@3.4.1/...``
   * - ``styles/dependencies/hl7/anchorjs/...``, ``.../clipboard/...``, ``.../prism/...``
     - ``styles/dependencies/anchorjs@4.1.0/...``, ``clipboard@2.0.0/...``, ``prism@1.21.0/...``
   * - ``styles/dependencies/hl7/custom.js``
     - ``styles/dependencies/hl7-custom/custom.js``
   * - ``styles/dependencies/hl7/respond/...``, ``.../html5shiv/...``
     - Remove: these were only for old versions of Internet Explorer.

The files in the new folders are the same as in the old ones, so your guide looks the same. For a style copied from Two Level Menu, ``Include`` changes like this:

.. code-block:: text

   Before:
   "Include": [ "styles/common", "styles/twolevelmenu" ]

   After:
   "Include": [
     "styles/twolevelmenu",
     "styles/dependencies/common",
     "styles/dependencies/rendering",
     "styles/dependencies/mermaid@11.15.0",
     "styles/dependencies/jquery@2.1.1",
     "styles/dependencies/bootstrap@3.3.6"
   ]

The files of a style
--------------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - File
     - What it does
   * - ``master.html``
     - The template of every page: the ``<head>`` with scripts and stylesheets, and the layout around the page content.
   * - ``style.css``
     - Your own styling, loaded after everything else.
   * - ``settings.style``
     - The style's name and description, and the folders a published guide needs.
   * - ``preview.png``
     - Optional. The picture shown in the list of styles, best at 250 by 150 pixels.
   * - ``images/``
     - Optional. Images the style uses, such as a logo or ``favicon.ico``.

Edit them in the guide editor, or as files in your project.

master.html
-----------

The master template holds everything around the content of a page. Simplifier fills in its placeholders when it renders a page. A typical template looks like this:

.. code-block:: html

   <head>
       <link rel="shortcut icon" href="{{content}}/{{style-folder}}/images/favicon.ico" />
       <!-- The libraries of the style -->
       <link href="{{content}}/styles/dependencies/bootstrap@3.4.1/bootstrap-fhir.css" rel="stylesheet" />
       <script src="{{content}}/styles/dependencies/jquery@3.7.0/jquery.min.js"></script>
       <script src="{{content}}/styles/dependencies/bootstrap@3.4.1/bootstrap.min.js"></script>
       <script src="{{content}}/styles/dependencies/mermaid@11.15.0/mermaid.min.js"></script>
       <!-- What Simplifier needs to render FHIR content -->
       {{ simplifier-rendering-dependencies }}
       <!-- Your own styling, last -->
       <link href="{{content}}/{{style-folder}}/style.css?v={{version}}" rel="stylesheet" />
   </head>
   <body>
       {{ dropdown-navigation-with-title }}
       {{ dynamic:versions-banner }}
       {{ page }}
       {{ footer }}
   </body>

The placeholders that load files:

- ``{{content}}``: where the guide's static files are served from. It differs between the live guide, a published version and an export, so always start a link to a style or library file with it.
- ``{{style-folder}}``: the folder of your style, e.g. ``styles/MyStyle``.
- ``{{version}}``: changes whenever your project changes. Add it as ``?v={{version}}`` to your own files, so readers get a new version of them instead of one from their browser cache.
- ``{{ simplifier-rendering-dependencies }}``: the stylesheets and scripts Simplifier uses to render FHIR content: trees and their filters, tables, questionnaire forms and the versions banner. Put it in the ``<head>``, after jQuery, as Simplifier's scripts use jQuery.
- ``{{ dynamic:versions-banner }}``: the versions banner of a published guide, usually just above ``{{ page }}``. An older version says so and links to the latest version; the live guide says it is a preview. It needs ``{{ simplifier-rendering-dependencies }}`` to show.

The placeholders for the page and the navigation, such as ``{{ page }}``, ``{{ page-title }}``, ``{{ breadcrumbs }}`` and ``{{ tree-navigation }}``, are listed under :doc:`customize_your_ig`.

settings.style
--------------

``settings.style`` is a JSON file. This is the one of the Two Level Menu style:

.. code-block:: json

   {
     "Name": "Two Level Menu",
     "Include": [
       "styles/twolevelmenu",
       "styles/dependencies/common",
       "styles/dependencies/rendering",
       "styles/dependencies/mermaid@11.15.0",
       "styles/dependencies/jquery@2.1.1",
       "styles/dependencies/bootstrap@3.3.6"
     ],
     "CanCopy": true,
     "Description": "This style only shows the actual content of a page. All navigation is in the top level menu which has dropdown menus."
   }

- ``Name``: the title in the list of styles. When you customize a style, Simplifier sets it to the title you give.
- ``Description``: the text shown with the style.
- ``CanCopy``: whether the style can be customized.
- ``Include``: the folders a published or exported guide gets a copy of. List every ``styles/dependencies/...`` folder that ``master.html`` links to. A library you link but don't include works in the live guide, but not in a published version.

Your style's own folder is always included, but only its images and its ``.css``, ``.html`` and ``.style`` files.

The folders you can link to and include are the ones Simplifier provides under ``styles/dependencies``:

.. list-table::
   :header-rows: 1
   :widths: 30 45 25

   * - Folder
     - Files
     - Used by
   * - ``common``
     - ``main.min.css``, ``dynamicBanner.min.js``, ``favicon.ico``
     - all styles
   * - ``rendering``
     - ``rendering.min.css``, ``baseTreetable.min.js``, ``stu3TreeTable.min.js``, ``questionnaire.min.js``
     - all styles
   * - ``mermaid@11.15.0``
     - ``mermaid.min.js``
     - all styles
   * - ``jquery@2.1.1``
     - ``jquery.min.js``, ``jquery.js``
     - Two Level Menu, TreeTable, Ballotable
   * - ``jquery@3.7.0``
     - ``jquery.min.js``
     - FHIR Guide Base Template, HL7
   * - ``bootstrap@3.3.6``
     - ``bootstrap.min.css``, ``bootstrap.min.js`` (and unminified)
     - Two Level Menu, TreeTable, Ballotable
   * - ``bootstrap@3.4.1``
     - ``bootstrap-fhir.css``, ``bootstrap.min.js``
     - FHIR Guide Base Template, HL7
   * - ``jqueryui@1.11.1``
     - ``jquery-ui.css`` (only the stylesheet)
     - FHIR Guide Base Template, HL7
   * - ``prism@1.21.0``
     - ``prism.css``, ``prism.min.js``, for code highlighting
     - FHIR Guide Base Template, HL7
   * - ``anchorjs@4.1.0``
     - ``anchor.min.js``, for links to headings
     - FHIR Guide Base Template, HL7
   * - ``clipboard@2.0.0``
     - ``clipboard.min.js``, for copy buttons
     - FHIR Guide Base Template, HL7
   * - ``hl7-custom``
     - ``custom.js``, the scripts of the HL7 layout
     - FHIR Guide Base Template, HL7

``common`` and ``rendering`` are loaded by ``{{ simplifier-rendering-dependencies }}``; include them, but don't link their files yourself.

If ``settings.style`` is not valid JSON, the style is left out of the list of styles. Check the commas and quotes after editing it.

style.css
---------

``style.css`` is where your own styling goes. Load it last in the ``<head>``, so it overrides the styles before it. In the guide editor, the CSS editor opens it, and can show or download the original to compare with (see :doc:`customize_your_ig`).

Write your rules for the classes in your own ``master.html`` and for the content of the pages. Avoid restyling the classes of Simplifier's renderings, such as the trees and the filter menu: they can change in a release.

How files reach your readers
----------------------------

Browsers keep the guide's files for up to a week. So that a change reaches readers straight away, each file needs a version in its link:

- Simplifier's files, loaded by ``{{ simplifier-rendering-dependencies }}``, carry a version of their content. After a release, readers of the live guide get the new ones right away.
- Your own files get one when you add ``?v={{version}}``, as in the example above.
- The libraries in ``styles/dependencies``, such as jQuery and Bootstrap, have the version in their folder name, so they don't change.

A published version of a guide keeps a copy of its style and of the folders in ``Include``, as they were when you published it. Changes to your style, and Simplifier's updates, reach a published guide when you publish a new version.

jQuery and Bootstrap
--------------------

Each built-in style loads its own versions of jQuery and Bootstrap, in ``master.html``:

.. list-table::
   :header-rows: 1
   :widths: 50 25 25

   * - Style
     - jQuery
     - Bootstrap
   * - FHIR Guide Base Template, HL7
     - 3.7.0
     - 3.4.1
   * - Two Level Menu, TreeTable, Ballotable
     - 2.1.1
     - 3.3.6

The Simplifier website itself moved to jQuery 4 and Bootstrap 5 in release 2026.7; the guide styles did not, so your guide looks and works as before.

To move a custom style to another version of a library, change it in two places: the links in ``master.html``, and the folder in ``Include`` of ``settings.style``. A new major version of Bootstrap also changes its classes and markup, so check the CSS and the HTML of your template as well.
