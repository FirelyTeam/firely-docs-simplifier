.. _ig_building_framework:

Building a FHIR Implementation Guide
====================================

A FHIR Implementation Guide (IG) is more than a set of profiles. It is the specification that implementers build their systems against. So it has to be clear about what it covers, consistent in what it requires, and stable once it is released.

Building a FHIR Implementation Guide means translating a specific healthcare use case into a standardized, validated package of technical data profiles, value sets and clear implementation documentation so different healthcare systems can exchange data unambiguously.

Framework to structure the work
-------------------------------

The Simplifier Implementation Guide Framework brings this work together in one building cycle of ten steps, grouped into six phases: prepare, model, specify, prove, release and sustain. Each release feeds the next.

.. figure:: ../images/ig-building-cycle.png
   :width: 600px
   :figclass: figure-left
   :target: https://www.fire.ly/simplifier-ig-framework
   :alt: The implementation guide building cycle. Prepare: 01 Scope and reuse, 02 Requirements. Model: 03 Logical models, 04 Conformance resources. Specify: 05 IG authoring. Prove: 06 Technical validation, 07 Clinical validation. Release: 08 Package and publish, 09 Implementer testing. Sustain: 10 Maintain and version, which leads into the next release.

   The implementation guide building cycle: ten steps in six phases, from scope and reuse to maintain and version.

Support from Simplifier and AI
------------------------------

In Simplifier, the steps are supported by features such as :ref:`Quality Control <QC>`, the :ref:`Implementation guide editor <implementation_guide>`, :ref:`package releases <package_releases>` and the :ref:`issue tracker <issue_tracker>`.

The framework also shows where AI can help with drafting logical models, generating FHIR profiles, proposing terminology bindings, creating examples and writing documentation.

Learn more
----------

Read the `Simplifier Implementation Guide Framework <https://www.fire.ly/simplifier-ig-framework>`_ for an explanation of every step, examples from published guides, and guidance on where AI fits.
