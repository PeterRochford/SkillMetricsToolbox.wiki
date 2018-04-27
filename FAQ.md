# Frequently Asked Questions
Q1. In the rare case where two model predictions compared against observations fall on the same point, is there a way for the two symbols to be seen on the target and Taylor diagrams?

A1. You can control the face color of the marker symbols using the alpha option to change the blending of symbol face color (0.0 transparent through 1.0 opaque). Try setting the face color to transparent (alpha = 0). This will allow symbols of different shape to be seen when lying over one another. Examples of how to do this can be found in Target Diagram Example 7 and Taylor Diagram Example 9.

Q2. Is there an easy way to check whether points within a target or Taylor diagram occupy the same location?

A2. Use the check_duplicate_stats function to find the pairs of points that reside within a certain percentage distance of each other (default is 1%), and then use the report_duplicate_stats function to report these pairs of points. Examples of their usage can be found in Target Diagram Example 7 and Taylor Diagram Example 9.

Q3. Is there a way to easily change the size of the fonts on the target and Taylor diagrams?

A3. This is possible by specifying default properties for the figure within your main program to dynamically change the font size of all the text. For example, to set all the text to use a font size of 18 pt include the following statement:

set(gcf,'DefaultAxesFontSize',18);

As shown in the example programs, you can also set the figure size and line width for the figures using the pair of statements:

set(gcf,'units','inches','position',[0,10.0,14.0,10.0]);
set(gcf, 'DefaultLineLineWidth', 1.5);

Of course, you can always choose to edit the functions in the SkillMetrics functions to tailor the diagram properties to your preferences.

Q4. When I use the Skill Metrics Toolbox to plot Taylor diagrams I get the error:

Attempt to reference field of non-structure array.

Error in setMarkerColor (line 38)
    hMarker = handle.MarkerHandle;

Error in plot_pattern_diagram_markers (line 158)
            setMarkerColor(h,option.markerColor,alpha); % Apply transparency to marker

Error in taylor_diagram (line 168)
        [hp, ht] = plot_pattern_diagram_markers(X,Y,option);

Error in taylor1 (line 74)
[hp, ht, axl] = taylor_diagram(sdev,crmsd,ccoef);

Is there a fix to this problem?

A4. This problem occurs with earlier Matlab releases such as R2013b. The hidden MarkerHandle graphics property does not exist or is not accessible. The setMarkerColor function has been modified to be smarter about testing for this case and to do nothing if it is encountered. The consequence is that the markers in the legend may not be consistent with those in the diagram, such as markers with empty faces in the diagram (alpha=0) but markers with filled faces in the legend (alpha=1). This updated function was made available as of 4/26/2018.
