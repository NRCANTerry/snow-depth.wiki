The intersection points are found by processing an intensity signal along the stake to find the transition from stake to snow. This page will detail what is shown on the intensity signal output (found in ```intersection/signals```).

This is an example intensity signal:

![mfdc4272stake3-2](https://user-images.githubusercontent.com/43354925/50236335-21433900-0388-11e9-86f1-99b1b7b2ac8d.JPG)

On the top row, we gave the input image in HSV colour space. On the bottom row, we have the intensity signal. On the x-axis is the point along the line and on the y-axis is the intensity (in the [0, 255] range). Each point on the line represents 1 mm (scaled using the tensor for the stake).

The first step of the intersection algorithm is to find the peaks in the intensity signal. These are represented by the orange "x"'s shown in the plot above. The algorithm then iterates through these peaks to find the first one that satisfies all conditions and thus is likely the peak on which the intersection point lies. The selected peak is marked with a green "x" (at ~575 on the x-axis in this case). The widths of all considered peaks are shown using green horizontal lines.

Once the peak has been selected, the intersection point along it can be determined. The threshold (intensity) for this point is determined by taking the average of the intensity at the peak's left edge and base. The left edge is shown on the plot with a yellow line and the left base is shown using a blue line. The stake's edge is found is used to refine this estimation. The edge's position along the line is shown with a pink line. 

Lastly, the point of intersection is shown on the plot. Two lines indicate the initial estimate and final point of intersection. The initial estimate represents the first point on the left side of the selected peak that had an intensity value less than the calculated threshold (using the average of the left edge and left base intensities). The initial estimate is shown using a magenta line. If there is a larger gradient peak nearby, the algorithm will attempt to refine the intersection estimate. This refined (and final) point of intersection is shown using a red line. Often the initial and final intersection estimates will be very close and the lines will overlap, as is the case in the image above. 