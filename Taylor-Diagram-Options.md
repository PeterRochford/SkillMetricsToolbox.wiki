An exhaustive list of options is available to customize the appearance of the Taylor diagram and are listed below for convenience of reference. The format for their use is "option" followed by "value". For example, to produce a Taylor diagram that also shows the observational standard deviation, the command would appear as (cf. taylor2.m)

[hp, ht, axl] = taylor_diagram(sdev,crmsd,ccoef,'styleOBS','-','colOBS','r','markerobs','o','titleOBS','observation');

These options can also be obtained by calling the target diagram function without arguments:
::

>> taylor_diagram

General Options
---------------

.. list-table::
   :widths: 2 10

   * - numberPanels
     - 1 or 2: Panels to display (1 for positive correlations, 2 for positive and negative correlations). Default value depends on correlations (CORs).
   * - overlay
     - 'on' / 'off' (default): Switch to overlay current statistics on Taylor diagram. Only markers will be displayed.

Marker Options
--------------

.. list-table::
   :widths: 2 10

   * - MarkerDisplayed
     - 'marker' (default): Experiments are represented by individual symbols
   * - 
     - 'colorBar': Experiments are represented by a color described in a colorbar

Options when MarkerDisplayed is 'marker'
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 2 10

   * - markerLabel
     - Labels for markers
   * - markerLabelColor
     - Marker label color (Default: black)
   * - markercolor
     - Marker color
   * - markerLegend
     - 'on' / 'off' (default): Use legend for markers

Options when MarkerDisplayed is 'colorbar'
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 2 10

   * - nonRMSDs
     - 'on' / 'off' (default): Values in RMSDs do not correspond to total RMS Differences. (Used to make range of RMSDs values appear above color bar.
   * - titleColorBar
     - Title of the colorbar.

RMS Axis Options
----------------

.. list-table::
   :widths: 2 10

   * - tickRMS
     - RMS values to plot gridding circles from observation point
   * - colRMS
     - RMS grid and tick labels color. (Default: green)
   * - showlabelsRMS
     - 'on' / 'off' (default): Show the RMS tick labels
   * - tickRMSangle
     - Angle for RMS tick labels with the observation point. (Default: 135 deg.)
   * - styleRMS
     - Linestyle of the RMS grid
   * - widthRMS
     - Line width of the RMS grid
   * - titleRMS
     - 'on' / 'off' (default): Set axes to be 

Diagram Options
---------------

.. list-table::
   :widths: 2 10

   * - circles
     - define the radii of circles to draw (default of (maximum RMSDs)*[.7 1], [.7 1] when normalized diagram)
   * - circleLineSpec
     - Circle line specification (default dashed black, '--k')
   * - circleLineWidth
     - Circle line width
   * - obsUncertainty
     - Observational Uncertainty (default of 0)
   * - normalized
     - 'on' / 'off' (default): normalized target diagram
