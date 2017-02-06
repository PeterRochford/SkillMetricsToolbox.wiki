# Target Diagram Options

The appearance of target diagrams can be controlled via several options and are listed below for convenience of reference. The format for their use is "option" followed by "value". For example, to produce a target diagram that labels the points and changes the axis options for BIAS and CRMSD, the command would appear as (cf. target2.m)

[hp, ht, axl] = target_diagram(bias,crmsd,rmsd, 'markerLabel',label, 'ticks',-50.0:10.0:50.0);

## General Options

.. list-table::
   :widths: 15 10
   :header-rows: 1

   * - Metric
     - Description
