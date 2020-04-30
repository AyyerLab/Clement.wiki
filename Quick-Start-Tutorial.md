Instructions for semi-automatic alignment of FM and EM images based on observable features are described below.

# 2D 

 * Open the GUI and load the FM image stack and EM montage. Assemble the EM montage.
   ![Load images][load]
   You can zoom and pan the image using the mouse and adjust the color scale using the bars on the right of each image. For the FM image, you can also choose which color channels to show and modify the color of each channel by clicking the square with the colors.
 * Pick a slice of the FM image using the arrow keys or select the maximum value projection through the stack. For the EM image, use the 'Select subregion' button to get the relevant slice from the montage.
   ![Select relevant parts][slice]
   After the relevant box is highlighted in orange on the EM image, unselect 'Select subregion' to zoom in.
 * Click the 'Define Grid' button and select the corners of the equivalent grid squares in each image. Once the four corners have been selected, unselect 'Define Grid'.
   ![Define grid square][grid]
   A box will appear, whose corners you can drag to adjust it. In this example, we have not drawn great boxes, but that is okay. Click 'Transform Image' on both sides. This modifies the image such that the selected grids become squares. You can now use the flips and rotates to make the features on both sides match approximately. In this case, we needed a single clockwise rotation. The specific choice will depend on exactly in which order you drew the box corners.
 * Now we will refine the alignment by aligning equivalent features on either side. Here, we have used the holes in the lacey carbon film, but one could also use fluorescent beads or other markers.
   
   Click 'Select points of interest' in the FM side and click on some features which are clearly visible in both images. Green circles will appear where you clicked on the FM image and cyan circles will appear on the EM image which are supposedly equivalent.
   ![Select points of interest][points]
 
   As you can see, the points do not match very well. But the cyan points are movable, so drag them to be match the FM points as close as you can. Feel free to zoom in. You can also select more points in other parts of the image to improve precision and be less sensitive to a single point being misaligned.
 
 * Once you are done, uncheck 'Select points of interest' and click 'Refinement'. You can select points again to see how well the refinement worked and repeat the previous step as many times.
   ![Refined alignment][refine]
 
 * Once you are satisfied with the point-wise alignment, you can click 'Merge' on the FM side. This produces a popup window showing the merged image where the EM image is now shown as an extra color channel.
   ![Merged, aligned images][merge]
 
   You can export the merged image, and soon you will be able to select points and export their stage positions on the EM image to collect high magnification data.

# 3D
 * Load the FM stack and the SEM image in the SEM tab.
 * Draw the grid squares and transform and align the images (as described for the 2D case above)

   ![Load images2][load2]

 * Go to the FIB tab on the EM side and load the FIB image. Transpose if necessary.
 * Specifiy the sigma angle for the FIB device
 * You can then calculate the grid square in the FIB projection now. It will most likely appear at a wrong    position because of different field-of-views of the SEM and the FIB. You can roughly align the grid square by specifying the x- and y-shift.

   ![FM FIB][fm_fib]

 * In order to do a FM-FIB correlation, one has to know the three-dimensional bead positions in the FM stack. Press 'Show peaks' on the FM side to calculate and show the bead positions. Uncheck the button if you like.

   ![Peaks][peaks_combined]

 * You can visually retrieve the z-position of the beads when you click the 'Z mapping' button. It will encode the z-position as different colors. Usually the tilt of the sample grid is larger than the height variations of the sample itself. This effect then appears as a color gradient throughout the image. You can correct for this by selecting the 'Remove tilt effect' check box.

   ![Z mapping][tilt_combined]

 * You can now click the 'Select points of interest button'. It is very important that, at this stage of the correlation procedure, you select beads in the FM image and do not click at random positions. Otherwise the z-position is not calculated correctly and the correlation will fail! 

 * Select enough beads throughout the entire ROI of the FM but make sure that the beads are within the FOV of the FIB image (which is usually much smaller than the FOV of the FM image)

 * Move the points in the FIB image to the corresponding beads. It can happen that some beads in the FM are not visible in the FIB image. They can be below the surface or hidden by other objects. If so, delete the point find a better bead.

    ![Beads][points]

 * (Optional) Specify the bead size in microns and click 'Auto-optimize'. This will fit circles with the correct bead size to the beads in the FIB image. For the majority of the beads this is expected to work well but for some the fitting can be a bit off. If so, adjust the positions manually.

   ![Load images][load]

 * Once you are done, uncheck the 'Select points of interest button' and click 'Refinement'. This will recalculate the grid box the in FIB image. The refinement precision is shown on the FIB side. You can click 'Show error distribution' to have a look at the refinement errors for all the beads you selected before.

   ![Load images][load]

[load]: https://github.com/kartikayyer/Clement/blob/master/images/load_images.png
[slice]: https://github.com/kartikayyer/Clement/blob/master/images/select_slices.png
[grid]: https://github.com/kartikayyer/Clement/blob/master/images/grid_transform.png
[points]: https://github.com/kartikayyer/Clement/blob/master/images/select_points.png
[refine]: https://github.com/kartikayyer/Clement/blob/master/images/refine.png
[merge]: https://github.com/kartikayyer/Clement/blob/master/images/merge_popup.png

[load2]: https://github.com/kartikayyer/Clement/blob/master/images/2d_corr.png
[fm_fib]: https://github.com/kartikayyer/Clement/blob/master/images/fm_fib.png
[peaks_combined]: https://github.com/kartikayyer/Clement/blob/master/images/peaks_combined.png
[tilt_combined]: https://github.com/kartikayyer/Clement/blob/master/images/combined_tilt.png
[points]: https://github.com/kartikayyer/Clement/blob/master/images/points.png
[circles]: https://github.com/kartikayyer/Clement/blob/master/images/fit.png
[err]: https://github.com/kartikayyer/Clement/blob/master/images/error.png