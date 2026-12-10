.. _ig_rendering_fhir:

Rendering FHIR resources
========================

The IG editor lets you embed Simplifier content (resource trees, tables, raw resources, and more) using placeholder widgets. Type a widget in the editor, then refresh the preview with ``Ctrl + Enter`` or the Refresh button to make it visible.

Reference a resource by its **canonical URL** (recommended, as the link keeps working when the guide is exported or duplicated) or by its filepath. The rendered content comes from the guide's **scope**, which you set in the IG settings.

Finding resources (Intellisense)
--------------------------------

Simplifier has an Intellisense that helps you find what you want to reference. It is triggered automatically after you type a command, for example ``{{tree:``. Pick which suggestions you get from the **Intellisense** menu in the editor toolbar. The menu has two sections: one for resources and one for pages.

Resources (used by widgets such as ``{{tree:``, ``{{table:`` and ``{{link:``):

- **Canonical** (default): all canonical URLs in your guide's scope.
- **Names**: the names of the resources in your guide's scope.
- **Files**: all files in your scope, together with your package dependencies.

Pages (used by the ``{{pagelink:`` and ``{{page:`` widgets):

- **Paths** (default): the filepaths of the pages in your guide.
- **Topics**: the topics set in the YAML headers of your pages. Pages without a topic are not suggested. Linking by topic is the recommended way to reference pages (see :ref:`pagelinkingTopic`).

The list filters as you keep typing. Cycle through the resource modes by pressing ``Ctrl + I``, or by pressing ``F1`` and choosing 'Change intellisense mode'. The selected modes only change what Intellisense suggests; every valid render syntax works regardless.

Widgets
-------

The following widgets embed Simplifier content. Most take a canonical URL (or a resource id for examples). On a page that names its resource in the header, leave it out: ``{{tree}}`` then renders the page's resource (see :ref:`ig_page_resource`).

- ``{{tree:canonicalUrl}}`` renders a StructureDefinition as a tree, as seen on the resource overview tab.
- ``{{table:canonicalUrl}}`` renders the resource table.
- ``{{dict:canonicalUrl}}`` renders the *dictionary*: a table with the extended details of every element of a profile.
- ``{{json:canonicalUrl}}`` / ``{{xml:canonicalUrl}}`` render the resource as JSON or XML (the narrative is removed before rendering).
- ``{{narrative:canonicalUrl}}`` renders the resource's narrative. If the narrative is empty, the widget renders nothing.
- ``{{metadata:canonicalUrl}}`` renders a consistent table of metadata fields (see `Metadata`_).
- ``{{link:canonicalUrl}}`` links to the resource page on Simplifier. Add a title with ``{{link:canonicalUrl, title:'Base Patient'}}``.
- ``{{namingsystems:ProjectName}}`` lists all naming systems of a project in a table.
- ``{{render:canonicalUrl}}`` renders and parses any file type; ``{{source:canonicalUrl}}`` renders any file unparsed (preserving indentation and line breaks).
- ``{{form:canonicalUrl}}`` renders a Questionnaire as the form it describes, or a QuestionnaireResponse as the filled-in form (see `Questionnaires`_).
- ``{{index:root}}`` / ``{{index:current}}`` add an index (see `Index`_).

Tree and render properties
--------------------------

The ``tree``, ``dict`` and ``table`` widgets accept properties that control how they render a profile:

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Property
     - Values
     - What it does
   * - ``view-modes``
     - ``yes``, ``no``
     - Shows the ``diff``, ``hybrid`` and ``snap`` buttons.
   * - ``view-modes-selected``
     - ``diff``, ``hybrid``, ``snap``
     - The view to start in.
   * - ``view-filters``
     - ``yes`` (or ``all``), ``default``, ``custom``, ``obligation``, ``no``
     - Shows the filter menu and the obligations filter.
   * - ``view-filters-selected``
     - filter names, ``none``, ``last``
     - The filters to start with.
   * - ``expand``
     - ``yes`` or a number
     - How far the tree is expanded.
   * - ``lang``
     - a language code
     - The language of the rendering.

``view-modes`` and ``view-filters`` show a control the reader can use; ``view-modes-selected`` and ``view-filters-selected`` say what the widget starts with. The older ``diff``, ``hybrid``, ``snap`` and ``buttons`` still work (see `Older properties`_).

View modes
~~~~~~~~~~

- ``view-modes`` (or ``view-modes: yes``): show the ``diff``, ``snap`` and ``hybrid`` buttons, so the reader can switch between them. The views are explained under :ref:`resource rendering <resource-rendering>`. ``view-modes: no`` leaves the buttons out again.
- ``view-modes-selected``: the view to start with, ``diff``, ``hybrid`` or ``snap``. With ``view-modes`` the reader can still switch; without, the widget shows only that view.

::

   {{tree:http://hl7.org/fhir/StructureDefinition/Patient, view-modes}}
   {{tree:http://hl7.org/fhir/StructureDefinition/Patient, view-modes, view-modes-selected: diff}}
   {{dict:http://hl7.org/fhir/StructureDefinition/Patient, view-modes-selected: diff}}

Good to know:

- The reader's choice is remembered in a browser cookie, and the buttons start with it on this page and the next. ``view-modes-selected`` replaces that choice. Without either, the buttons start in ``snap``.
- ``view-modes`` only takes ``yes`` or ``no``: the view to start with goes in ``view-modes-selected``. ``show common`` is in the filter menu (``view-filters``).

Filters
~~~~~~~

- ``view-filters`` (or ``view-filters: yes``): add the filter menu, as on the resource pages (see :ref:`resource rendering <resource-rendering>`), and the obligations filter next to it. With ``view-modes`` they come after the view buttons. ``view-filters: no`` leaves them out again, e.g. for one widget on a page that turns them on for all.
- ``view-filters-selected``: the filters to start with, separated by a space. With ``view-filters`` the menu shows them checked and the reader can change them; without, the rendering simply shows only the elements that match.

::

   {{tree:http://hl7.org/fhir/StructureDefinition/Patient, view-modes, view-filters}}
   {{tree:http://hl7.org/fhir/StructureDefinition/Patient, view-filters, view-filters-selected: mandatory}}
   {{dict:http://hl7.org/fhir/StructureDefinition/Patient, view-filters-selected: mustsupport binding}}

A tree with ``view-modes`` and ``view-filters``, with ``must support`` checked. The last three filters in the menu are the guide's own (see `Custom filters`_).

.. image:: ../images/ig-filter-menu.png
   :alt: A profile tree in a guide with the obligations, filters and view buttons. The filter menu is open with must support checked; below the built-in filters are the guide's own filters required binding, fixed value and in logical model.

**How filters combine.** The filters in the menu combine with OR: the rendering shows every element that matches at least one of them. With ``mustsupport`` and ``binding`` you see the elements that are must support, have a binding, or both. The obligations filter is the exception: an element has to match it as well, so it narrows what the menu shows (see `Obligations filter`_).

**Which filters the menu offers.** Instead of ``yes``, give ``view-filters`` the filters to offer, separated by a space:

- ``all``: all of them, as ``yes``.
- ``default``: ``show common`` and the trait filters.
- ``custom``: the page's custom filters (see `Custom filters`_). On its own, the menu has only these, without ``show common``; on a page without custom filters there is no menu.
- ``obligation``: the obligations filter (see `Obligations filter`_).

``yes``, ``all`` and ``no`` stand alone.

::

   {{tree:http://hl7.org/fhir/StructureDefinition/Patient, view-filters: default obligation}}

**Filter names.** ``view-filters-selected`` takes ``mandatory``, ``binding``, ``invariant``, ``mustsupport``, ``modifier`` and ``mapping``, the custom filters of the page (see `Custom filters`_), and ``obligation`` (see `Obligations filter`_ for the actors and codes to start with). An unknown name shows an error with the names you can use. Two more values:

- ``none``: start with every filter off, instead of the reader's last choice.
- ``last``: start with the reader's last choice, as without the property.

Good to know:

- ``view-filters-selected`` replaces the filters the reader chose before.
- A filter to start with that the menu does not offer, e.g. ``mustsupport`` with ``view-filters: custom``, stays on and the reader cannot turn it off. The filters the reader checks in the menu then add the elements that match them, again with OR.
- Without ``view-modes``, the filters are on their own and the rendering keeps its view.

Expand and language
~~~~~~~~~~~~~~~~~~~

- ``expand``: fully expand the tree, or give a number for the level of expansion.
- ``lang``: switch the rendering to the given language, if available.

::

   {{tree:http://hl7.org/fhir/StructureDefinition/Patient, expand}}
   {{tree:http://hl7.org/fhir/StructureDefinition/Patient, expand: 2}}
   {{tree:http://hl7.be/fhir/be/StructureDefinition/Patient, lang: fr-BE}}

For a page or the whole guide
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A property in the page header applies to every widget on the page, and one in the guide's ``variables.yaml`` to every widget in the guide. A property on the widget itself overrides them.

::

   ---
   view-modes: yes
   view-filters: yes
   view-filters-selected: mustsupport
   ---

The filters to start with are the exception: they are taken as a whole, from the widget when it has ``view-filters-selected`` or one of its ``view-filters-selected.obligation`` properties, else from its page, else from the guide. They are not combined, so a widget with ``view-filters-selected: mustsupport`` does not start with the actors its page picks; give them on the widget as well.

Property values
~~~~~~~~~~~~~~~

- On a widget, ``view-modes`` and ``view-filters`` can stand alone, without a colon: they are the same as ``yes``. In the page header every property needs a colon and a value.
- A property with a colon needs a value: ``view-filters:`` without a value (in the header also ``view-filters: {}``) shows an error.
- ``true`` and ``false`` work as ``yes`` and ``no``.
- Several values are separated by spaces, also in the header. A YAML list shows an error, except for the values of the obligations filter's fields, which can contain a space (see `Obligations filter`_).

Older properties
~~~~~~~~~~~~~~~~

Widgets written before ``view-modes`` keep working:

- ``diff``, ``snap`` (or ``snapshot``) and ``hybrid`` set the view.
- ``buttons`` shows the view buttons, with a ``show common`` button when the widget has no ``view-filters`` or ``view-filters-selected``.

A view property sets the view the buttons start with, until the reader picks one; after that, the reader's choice wins. With ``view-modes`` or ``view-modes-selected`` on the widget, its page or the guide, these older properties are ignored.

Without a view property or ``view-modes-selected``, the ``tree`` shows the ``snap`` view. The ``dict`` and ``table`` start in ``snap`` as well once they have ``view-modes``, ``view-filters`` or ``view-filters-selected``; with none of these, they show every element, as they did before these properties existed.

Obligations filter
------------------

Profiles can state `obligations <https://hl7.org/fhir/extensions/StructureDefinition-obligation.html>`__ for their elements: what an actor, such as a sender or a receiver, has to do with them. With ``view-filters`` (or ``view-filters: obligation``) the widget gets an ``obligations`` button next to the filter menu. Its menu has:

- ``any obligations``: check it to see only the elements with an obligation.
- A checkbox per actor, and per obligation code, e.g. ``SHALL:populate``. Check some to see only the elements with an obligation for one of the checked actors and with one of the checked codes, both in the same obligation.
- ``(all)``, first among the actors, when the profile has an obligation without an actor. Such an obligation is for all actors, so it also shows when you check an actor; check ``(all)`` on its own to see only those.

Each shows how many elements it matches in the current view. The obligations filter and the filter menu work together: an element has to match both. In the ``diff`` view only the obligations the profile itself adds count.

The obligations filter with the actor ``ht-patient-app`` checked:

.. image:: ../images/ig-obligations-filter.png
   :alt: The obligations menu of a profile tree in a guide, with the actor ht-patient-app checked and the obligation codes below it. The tree shows only the elements with an obligation for that actor.

The reader's choice is remembered, as the filter menu's is. On another profile the actors and codes it does not have are left out; when none of the checked actors, or none of the checked codes, is left, the obligations filter starts off.

To start with the obligations filter, use ``view-filters-selected``:

::

   {{tree:http://example.org/fhir/StructureDefinition/my-patient, view-filters, view-filters-selected: obligation}}
   {{tree:http://example.org/fhir/StructureDefinition/my-patient, view-filters, view-filters-selected.obligation.actor: sender receiver}}
   {{dict:http://example.org/fhir/StructureDefinition/my-patient, view-filters-selected.obligation.actor: (all), view-filters-selected.obligation.code: SHALL:populate}}

- ``view-filters-selected: obligation`` (or ``view-filters-selected.obligation: yes``): on, with no actor or code checked.
- ``view-filters-selected.obligation.actor``: the actors to start with, each its canonical URL or the last part of it (``sender`` for ``https://example.org/fhir/ActorDefinition/sender``), or ``(all)`` for the obligations without an actor.
- ``view-filters-selected.obligation.code``: the obligation codes to start with, e.g. ``SHALL:populate``.

Separate the values with a space, and put a value with a space in it in quotes. In the page header the properties can also be nested:

::

   ---
   view-filters-selected:
     mustsupport: yes
     obligation:
       actor: [sender, (all)]
       code: [SHALL:populate]
   ---

An actor or code the profile does not have is kept: the menu shows it checked, so the reader sees why few or no elements show.

Custom filters
--------------

Besides the built-in filters, you can define filters of your own with a FHIRPath expression, under ``custom-view-filters`` in the page header or in the guide's ``variables.yaml``. Each filter has a name of your own, which you use with ``view-filters-selected``:

::

   ---
   custom-view-filters:
     required:
       expression: "binding.strength = 'required'"
       name: required binding
       description: Elements bound to a value set with required strength
     fixedvalue: "(fixed | pattern).exists()"
   ---

   {{dict:http://example.org/fhir/StructureDefinition/my-patient, view-filters-selected: required}}
   {{tree:http://example.org/fhir/StructureDefinition/my-patient, view-modes, view-filters}}

- ``expression``: the FHIRPath expression. Write it alone, as ``fixedvalue`` above, when the filter needs nothing else. Quote it, so that commas and colons in it are no problem.
- ``name``: its caption in the filter menu; by default the filter's name (``required``).
- ``description``: its tooltip in the filter menu, with the expression after it.

The filter menu shows the page's custom filters after the built-in ones, below a line; ``view-filters: custom`` shows only them.

A widget cannot define a custom filter: it picks the page's filters with ``view-filters-selected``. A ``custom-view-filters`` property on a widget shows an error that says where to define it.

An expression is evaluated on each element (an ElementDefinition), and the filter matches the elements it is true for, e.g. ``min >= 1``, ``binding.strength = 'required'`` or ``mustSupport = true and min >= 1``. For a condition across elements, write an expression on the profile instead: one that starts from its ``snapshot`` and selects the elements, e.g. ``snapshot.element.where((fixed | pattern).exists())``. Any expression that goes to ``snapshot`` is evaluated this way, also through a variable such as ``%resource``: on each element, ``%resource`` is that element itself, not the profile. This one selects the elements with a child that must be present:

::

   custom-view-filters:
     mandatorychild:
       expression: "defineVariable('parents', snapshot.element.where(min >= 1 and id.contains('.')).select(id.replaceMatches('[.][^.]+$', ''))).snapshot.element.where(id in %parents)"
       name: has mandatory child

Good to know:

- A filter's name has only letters, digits, ``-`` and ``_``. It cannot be one of the built-in filters' names, nor ``yes``, ``no``, ``true``, ``false``, ``none`` or ``last``, nor end in ``-diff``.
- An expression that does not compile shows an error in the widgets that use filters. An expression that fails on an element (e.g. ``single()`` on two values) does not match it. A misspelled element name is no error in FHIRPath: the filter then matches nothing.
- Prohibited elements (``max`` set to ``0``), and the elements in them, never match a filter.
- Evaluating FHIRPath on every element takes more time than the built-in filters. Keep the number of custom filters on a page small.

Try an expression in the `FHIRPath playground <https://simplifier.net/fhirpath>`__ first: for a StructureDefinition, its ``Filtered tree`` tab shows the tree with the expression as a filter, how many elements match, how long that took, and warnings about the expression.

.. _ig_questionnaires:

Questionnaires
--------------

A Questionnaire or a QuestionnaireResponse (STU3, R4, R4B and R5) renders as it does on its resource page (see :ref:`questionnaire-rendering`):

- ``{{render:canonicalUrl}}`` renders a Questionnaire as the tree of its items, as on its ``Overview`` tab, with the details of an item in the details panel. ``expand`` opens it further, as for the ``tree`` widget. A QuestionnaireResponse renders as the filled-in form, with the ``show details`` button. Both render this way also when they are examples, instead of showing their narrative.
- ``{{form:canonicalUrl}}`` renders a Questionnaire as the form it describes, as on its ``Form`` tab, or a QuestionnaireResponse as the filled-in form.

::

   {{render:http://example.org/fhir/Questionnaire/intake}}
   {{form:http://example.org/fhir/Questionnaire/intake}}
   {{form:QuestionnaireResponse/intake-response, buttons}}

A QuestionnaireResponse with ``{{form, buttons}}``, on a page that names it in its header (see :ref:`ig_page_resource`):

.. image:: ../images/ig-form-widget.png
   :alt: A QuestionnaireResponse in a guide, rendered as the filled-in form, with the show details button.

The ``form`` widget takes three properties:

- ``form-style``: the look of the form. ``cool`` (the default) is the look of the forms on Simplifier; ``formal`` is the look of the FHIR specification's tables, with the question, the answer and the details in columns of their own; ``none`` leaves the form unstyled. Any other name of letters, digits and dashes is a style of your own (see below).
- ``buttons`` (or ``buttons: yes``): add the ``show details`` button, so the reader can show and hide the details of each item, such as its link id, type and cardinality. ``buttons: no`` leaves it out again. As for a tree, the widget has no button unless you ask for it.
- ``form-details`` (or ``form-details: yes``): show the details at first. With ``buttons`` the reader can hide them; without, they are always shown. Without ``form-details`` the details start hidden, so a widget with neither property shows only the questions.

::

   {{form:http://example.org/fhir/Questionnaire/intake, form-style: formal}}
   {{form:http://example.org/fhir/Questionnaire/intake, buttons, form-details}}

**In the header.** The same properties in the page header or the guide's ``variables.yaml`` apply to every ``form`` widget on the page or in the guide, and a property on the widget itself overrides them. ``buttons`` in the header also gives every tree on the page its mode buttons; set it on the widget when you only want it for the form.

::

   ---
   form-style: formal
   form-details: yes
   ---

The values follow the rules of ``view-modes`` and ``view-filters`` (see `Property values`_): only on a widget can ``buttons`` and ``form-details`` stand alone, a property with a colon needs a value, a keyword (``cool``, ``formal``, ``none``, ``yes``, ``no``) is never quoted, and in the header ``true`` and ``false`` work as ``yes`` and ``no``. A wrong value shows an error in the widget, as does a ``form`` widget for a resource that is not a Questionnaire or QuestionnaireResponse, or for a DSTU2 one.

**A style of your own.** ``form-style: house-style`` gives the form the classes ``questionnaire-form style-house-style``: style it in your guide's stylesheet under ``.questionnaire-form.style-house-style``. Until you do, the form looks as with ``none``. The details and the button are hidden with the ``hidden`` attribute, so keep that working in your stylesheet:

::

   .questionnaire-form [hidden] { display: none !important; }

Good to know:

- An item's ``text`` shows as plain text. The ``rendering-xhtml`` and ``rendering-markdown`` extensions, which give it formatting, are not used.
- The ``tree`` widget renders a Questionnaire as a generic resource tree, not as the tree of its items: use ``render`` for that.
- Use one ``form`` widget per page: two forms on one page with the same link ids interfere with each other, e.g. picking an answer in one clears it in the other.

Metadata
--------

The ``metadata`` widget renders a table of metadata fields for the referenced resource:

::

   {{metadata:http://acme.org/StructureDefinition/profile-patient, render-metadata-title}}

The supported fields depend on the resource type:

- **Conformance resources**: ``url``, ``version``, ``publisher``, ``status``, ``experimental``, ``description``, ``purpose``, ``useContext``, ``contact``
- **MessageDefinition**: ``title``, ``event``, ``category``
- **StructureDefinition**: ``context`` (for extensions)

If no fields are specified, all non-empty fields are rendered in the FHIR-defined order. If fields are specified (``{{metadata:canonicalUrl, url, version, publisher}}``), only those are rendered, in the order listed. The optional ``render-metadata-title`` flag also displays a title with the resource type and ``name``.

.. _ig_index_widget:

Index
-----

The ``index`` widget renders a navigable index:

- ``{{index:root}}`` indexes the entire IG.
- ``{{index:current}}`` indexes the currently selected element.
- ``{{index:Home}}`` (any page URL key) indexes that specific page.

Add ``levels:<nr>`` to control how many levels of sub-folders and pages are included in the table of contents. For example, ``{{index:root, levels:2}}`` only lists two levels deep, hiding anything nested further below.

Tabs
----

You can group widgets into tabs on a guide page:

::

   <tabs>
       <tab title="Overview">
         {{tree:http://hl7.org/fhir/StructureDefinition/Patient}}
       </tab>
       <tab title="Xml" active="true">
         {{xml:http://hl7.org/fhir/StructureDefinition/Patient}}
       </tab>
   </tabs>

By default the first tab is active; use ``active="true"`` to activate another. Tabs can be customized further on the Team plan and up.

.. image:: ../images/IGtabs.png
   :scale: 75%

FQL
---

Where the widgets above render a fixed view of a resource, FQL gives you full control over *what* you surface. You write a query against the resources in your scope and pick exactly the elements you want: a single field, a computed value, or a whole table of profiles. Anything in the FHIR resources is reachable, so you are not limited to the fields a widget happens to expose. For the full language, see our :ref:`FQL documentation <fql>`, and :ref:`fql_examples` for queries you can paste into a guide page.

FQL tables
~~~~~~~~~~

The default output is a table, which is useful for overviews of the resources in your guide:

.. code-block:: html

   <fql>
       from
           StructureDefinition
       select
           name, type, kind, url
       order by
           name
   </fql>

Inline FQL values
~~~~~~~~~~~~~~~~~

With ``output="inline"`` the query renders its value as plain text instead of a table, so you can weave live resource data into a sentence. Combine this with hidden template pages (see :ref:`ig_page_setup`) to reuse one query across every resource page.

Create a hidden page ``fql-get-resource-base.page.md`` with a topic and a single inline query. The ``%canonical`` page variable resolves to the canonical URL of the page that includes it:

.. code-block:: html

   ---
   topic: fql-get-resource-base
   ---
   <fql output="inline">
       for Resource
       where url=%canonical
       select baseDefinition
   </fql>

Do the same for the description in ``fql-get-resource-description.page.md``:

.. code-block:: html

   ---
   topic: fql-get-resource-description
   ---
   <fql output="inline">
       for Resource
       where url=%canonical
       select description
   </fql>

Then include them anywhere in your text with the ``{{page:}}`` placeholder:

::

   This profile is based on {{page:fql-get-resource-base}} and is described as:
   {{page:fql-get-resource-description}}

Because the queries use ``output="inline"``, the values appear in the running sentence rather than as a separate block. The text stays in sync with the resources: change the profile's description and the page follows.

You can save FQL statements for reuse across pages and projects: the IG editor can save custom snippets to a ``.snippet.md`` file, usable on every page in that project and shareable across projects.

.. image:: ../images/IGEditorSnippets.png
   :scale: 75%

You can also keep a query in a ``.fql`` file and render it with ``{{render:my-query.fql, output:inline}}``.
