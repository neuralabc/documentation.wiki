Using several transformations, the transformations are pushed onto a transformation stack. The transformation, that should be applied first has to be on top of the stack and therefore the last transformation pushed onto the stack.
 
# Deforming the moving image to fixed space (multi-level registration):
${ANTSPATH}antsApplyTransforms \
  -d 3 \
  -i movingImage.nii.gz \ 
  -r fixedImage.nii.gz \  
  -t movingToFixed_**secondLevel**_1Warp.nii.gz \
  -t movingToFixed_**secondLevel_**0GenericAffine.mat \
  -t movingToFixed_**firstLevel**_1Warp.nii.gz \
  -t movingToFixed_**firstLevel**_0GenericAffine.mat \  
  -o movingToFixedDeformed.nii.gz

# Fixed image space deformed to moving space:
${ANTSPATH}antsApplyTransforms \
  -d 3 \
  -i fixedLabels.nii.gz \
  -r movingImage.nii.gz \  
  -t [movingToFixed_**firstLevel**_0GenericAffine.mat, 1] \  
  -t movingToFixed_**firstLevel**_1InverseWarp.nii.gz \
  -t [movingToFixed_**secondLevel**_0GenericAffine.mat, 1] \  
  -t movingToFixed_**secondLevel**_1InverseWarp.nii.gz \
  -n GenericLabel[Linear] \
  -o labelsToMovingDeformed.nii.gz

The 1 after [*GenericAffine.mat,1] inverts the original affine matix
-n --interpolation: Linear, NearestNeighbor, Multilabel, Gaussian (described in help function of antsApplyTransforms)
