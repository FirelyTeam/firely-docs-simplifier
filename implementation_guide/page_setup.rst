.. _ig_page_setup:

Page setup and reuse
====================

This page covers how individual guide pages are wired together: page headers, guide-wide variables, reusable templates, links, images, and formatting. Setting these up well saves you repeating yourself and keeps the guide consistent as it grows.

Page headers
------------

The YAML header of a page (the part between the ``---`` lines) sets properties that affect the whole page:

::

   ---
   topic: MyPatientPage
   subject: Patient
   expand: 2
   ---

- **topic**: a stable name you can link to from other pages (see `Linking to pages`_). Linking by topic keeps working even when the guide is published, exported, or copied.
- **canonical**, **subject** or **name**: the resource the page is about, so the widgets on the page need no parameter (see `The page's resource`_).
- **expand**: ``1``, ``2``, ... expands resource trees to that depth; ``yes`` expands fully. Works for StructureDefinitions and example instances.
- **lang**: sets the page language; all language-aware renderers pick it up automatically.

Any property that a rendering widget understands (such as ``view-modes``, ``view-modes-selected``, ``diff``, ``hybrid``, ``view-filters``, ``view-filters-selected``, ``view-filters-selected.obligation.actor``) can also be set in the header. In a widget such a property can stand alone (``{{tree, view-modes, diff}}``). In the header it always needs a value, ``yes`` (or ``no``): ``view-modes:`` or ``view-filters:`` without a value (or with an empty ``{}``) shows an error in the widgets, as on a widget. Several values are separated by spaces, as on a widget; a YAML list only works for the values of the obligations filter's fields, such as ``view-filters-selected.obligation.actor`` (see :ref:`the widget properties <ig_rendering_fhir>`):

::

   ---
   view-modes: yes
   view-modes-selected: diff
   view-filters: yes
   view-filters-selected: mustsupport binding
   ---

A property can also hold properties of its own, e.g. the custom filters of the page, which can only be defined in the header or in the guide's ``variables.yaml`` (see :ref:`the widget properties <ig_rendering_fhir>`):

::

   ---
   custom-view-filters:
     required:
       expression: "binding.strength = 'required'"
       name: required binding
   ---

The properties of the ``form`` widget, which renders a Questionnaire as a form, work the same way: ``form-style``, ``form-details`` and ``buttons`` in the header apply to every ``form`` widget on the page (see :ref:`the questionnaire widgets <ig_questionnaires>`):

::

   ---
   form-style: formal
   form-details: yes
   ---

.. note::

   A header that is not valid YAML, e.g. with a line ``hybrid`` without a value, is ignored as a whole: none of its properties apply, and the page gives no error.

.. _ig_page_resource:

The page's resource
~~~~~~~~~~~~~~~~~~~

A page about one profile or one example can name that resource in its header. The widgets on the page then need no parameter: ``{{tree}}``, ``{{json}}`` and the other widgets render the page's resource.

For a profile, give its canonical URL:

::

   ---
   topic: structuredefinition-ht-blood-pressure
   canonical: https://fake-acme.org/fhir/StructureDefinition/ht-blood-pressure
   expand: 2
   view-modes: yes
   ---

   {{tree}}
   {{dict}}

For an example, give its resource type and id:

::

   ---
   topic: example-ht-blood-pressure-williams-clinic
   subject: Observation/ht-blood-pressure-williams-clinic
   expand: yes
   ---

   {{tree}}
   {{json}}

- ``canonical``: the canonical URL of a profile, extension, value set or other conformance resource.
- ``subject``: a resource type and id, such as ``Observation/my-example``. A URL works as well, as a canonical URL.
- ``name``: the name of a resource.

The resource has to be in the guide's scope. A widget with a parameter of its own, such as ``{{tree:http://hl7.org/fhir/StructureDefinition/Patient}}``, still renders that resource. Naming the resource in the header is what makes templates work: one template, with widgets without a parameter, applied on every page that names its resource (see `Templating`_).

Variables
---------

A variable is a property with a name you pick yourself. Simplifier resolves a variable by looking, from most specific to most general:

1. the arguments of the placeholder call itself
2. the page's YAML header
3. ``variables.yaml`` in the root of your guide
4. the built-in guide properties

The first match wins, so a page header overrides ``variables.yaml``, which overrides the built-ins.

These variables are always available: ``guide-title``, ``guide-description``, ``guide-version``, ``guide-fhir-version``, and ``scope`` (the project or package the guide renders against).

Defining variables
~~~~~~~~~~~~~~~~~~

The ``variables.yaml`` file in the root of your guide acts like an invisible page: instead of content, it holds variables you define once and reuse across the guide. Add it from the IG editor tree. Write plain YAML, without ``---`` fences:

::

   patient-profile: http://example.org/StructureDefinition/MyPatient
   ballotStatus: draft

You can also use it for guide-wide settings, such as the tree ``expand:`` option (for example ``expand: yes`` to expand every level, or ``expand: 3`` for the third level).

The same keys work in a page's YAML header, where they apply to that page only:

::

   ---
   topic: MyPatientPage
   ballotStatus: final
   ---

Only simple key/value pairs are read; nested YAML and lists are ignored. Keep to letters, digits, and underscores in your own variable names, so they stay usable in FQL and PlantUML.

Using variables
~~~~~~~~~~~~~~~

- On any page, and in the guide's master template: ``{{variable: ballotStatus}}``. Intellisense lists the variables it knows about.
- In an FQL query: ``%ballotStatus`` (see :ref:`FQL page variables <fql_syntax>`).
- In a PlantUML diagram: ``!$ballotStatus``. Dashes in a name become underscores here, so ``guide-title`` is ``!$guide_title``.

Reusing variables across pages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A page header variable is also visible in whatever that page pulls in with ``{{page:}}``, which is what makes templating work: the template reads the variables, each page sets them. You can pass one-off values in the call itself:

::

   {{page: yourTemplatingPage, ballotStatus: draft}}

This is how you describe several resources on one page while writing the layout only once. Two hidden template pages, each with a topic and no scope of its own:

``fql-get-resource-description``

::

   ---
   topic: fql-get-resource-description
   ---

   <fql output="inline">
   from
       StructureDefinition
   where
       url = %canonical
   select
       description
   </fql>

``resource-lm-view-tree``

::

   ---
   topic: resource-lm-view-tree
   ---

   <tabs>
      <tab title="Tree view" active="true">
         {{tree, hybrid}}
      </tab>
      <tab title="Mappings">
         {{page:fql-get-lm-mappings}}
      </tab>
      <tab title="Xml">
         {{xml}}
      </tab>
      <tab title="Json">
         {{json}}
      </tab>
   </tabs>

And the visible page that applies them once per resource, passing the canonical in the call:

::

   ---
   topic: LogicalModelsOverview
   expand: yes
   ---

   # Page describing multiple resources

   ## Endpoint

   {{page: fql-get-resource-description, canonical: http://example.org/fhir/StructureDefinition/lm-Endpoint}}

   {{page: resource-lm-view-tree, canonical: http://example.org/fhir/StructureDefinition/lm-Endpoint}}

   ## ExecutionOrder

   {{page: fql-get-resource-description, canonical: http://example.org/fhir/StructureDefinition/lm-ExecutionOrder}}

   {{page: resource-lm-view-tree, canonical: http://example.org/fhir/StructureDefinition/lm-ExecutionOrder}}

The ``canonical`` from the call sets the scope for the included page, so ``{{tree}}`` needs no parameter and the query picks the same value up as ``%canonical``. ``expand: yes`` in the header applies to every tree on the page.

.. note::

   Widget parameters are read literally, so ``{{tree: %patient-profile}}`` and ``{{tree: {{variable: patient-profile}}}}`` do not work. To point a widget at a different resource per page, set the scope in the page header (``subject``, ``canonical``, or ``name``) and leave the widget's parameter empty, as described under `Templating`_. The same goes for options such as ``expand``, ``buttons``, and ``diff``.

Templating
----------

With the ``{{page:}}`` placeholder you can render a hidden page as a template, so all your resource pages share one consistent layout.

1. **Create a hidden template page** (not available in legacy guides) and give it a topic. Use widgets without a scope, for example a tabbed tree/XML/JSON view. The preview on the template page itself shows errors because it has no scope; that is expected and does not affect pages that apply the template.

   ::

      ---
      topic: yourTemplatingPage
      ---

2. **Set the scope on each resource page** via its YAML header (``subject``, ``canonical``, or ``name``; see `The page's resource`_).

3. **Apply the template** on a resource page with the ``{{page:}}`` placeholder, referencing the template's topic (or its location):

   ::

      {{page: yourTemplatingPage}}
      {{page: Home/IG folder/pagename}}

   The placeholder renders the template, filling its widgets (``{{tree}}``, ``{{xml}}``, ``{{json}}``, ...) from the resource page's scope.

.. _pagelinkingTopic:

Linking to pages
----------------

Use the ``pagelink`` placeholder to link to another page in your guide, on any page and in the guide's master template. Linking by **topic** is recommended: it keeps working even when a page's URL key or folder structure changes, or when the guide is exported or copied.

Set a topic in the page's YAML header:

::

   ---
   topic: yourpagename
   ---

Then link to it:

- Standard: ``{{pagelink:yourpagename}}``
- Custom text and hint: ``{{pagelink:yourpagename, text:Link Title, hint:Mouseover Text}}``
- To a specific section, add an anchor. Give the target heading a custom id (``# Target Heading {#your-anchor-name}``), then link with ``{{pagelink:path/to/page.md, anchor:your-anchor-name}}``.

Linking to resources and examples
---------------------------------

The recommended way to link to a resource or example is by resource id, so the link keeps working when the guide is exported or duplicated. Always provide the resource type. The ``link``, ``xml``, and ``json`` widgets all work this way:

::

   {{link: Patient/child-example}}
   {{json: Patient/child-example}}

To link to a profile, use its canonical URL: ``{{link:http://hl7.org/fhir/StructureDefinition/Patient}}`` (add ``, title:'Base Patient'`` for custom link text). The profile's package must be in your IG scope.

Images
------

Upload an image to a project and render it with the ``render`` widget, selecting the project and image URL key (Intellisense helps you pick them):

::

   {{render:demo/simplifier-logo-png}}

You can also use standard markdown image syntax for external images.

Formatting, tables, and lists
-----------------------------

Standard markdown works for text formatting, tables, and lists. For example, a table:

::

   |Header|Header|Header|
   |-|-|-|
   |content|content|content|

And lists::

   - Item 1
   - Item 2
     - Sub item 2.1

   1. First
   2. Second

For dynamic tables, use :ref:`FQL tables <ig_rendering_fhir>`; for diagrams, see :doc:`PlantUML <simplifierPlantUML>` and :doc:`Mermaid <simplifierMermaid>`.

Numbered headings
-----------------

You can have Simplifier automatically number every heading in your guide. In the IG editor, open **Settings** (the gear icon) and on the **Settings** tab set **Use numbered headings?** to **Yes**. This numbers all Markdown headings (``#`` through ``######``) throughout the guide.

Numbering is continuous across the whole guide, not per page. Each page first gets a number based on its position in the table of contents (for example ``2.24``), and the headings on that page extend it (``2.24.1``, ``2.24.1.1``, and so on). Folder/index pages number their own headings under a ``.0`` branch (``2.24.0``) so they do not collide with the child pages below them. Pages hidden from the table of contents are skipped.

With numbering enabled, each page may have only one top-level heading. Simplifier shows an inline error if a page has two top-level headings, or a heading above the established top level.

Formatting per page
~~~~~~~~~~~~~~~~~~~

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
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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

Searching the guide
-------------------

Pages can't run scripts, so a search box from another service doesn't work in a guide. Link to the Simplifier search instead, filtered on your guide. The link opens the search on Simplifier, outside the guide:

::

   [Search this guide](https://simplifier.net/search?guide=my-guide-url-key)

Replace ``my-guide-url-key`` with the URL key of your guide, the last part of ``https://simplifier.net/guide/<URL key>``.
