# How to generate approximately sized ROIs from a binary mask with `nighres` and `numpy`
```python
import numpy
import nighres as nr
import nibabel

m2 = nb.load('mask_file.nii.gz')
num_parcels = 1000 #checked 5000, and 10000 as well
distance_mm = 100.0 #if this is too small, you might miss some voxels
num_vox = d2.sum()
print(num_vox)
selected_vox_idxs = np.round(np.linspace(0,num_vox-1,num=num_parcels)).astype(int)

#select the mask locations based on the index you generated
#give each voxel a unique index (1-based)
vox_locs = np.array(np.where(d2))
initial_idx_mask = np.zeros(d2.shape).astype(int)
idx_val = 1
for idx in selected_vox_idxs:
    x = vox_locs[0,idx]
    y = vox_locs[1,idx]
    z = vox_locs[2,idx]
    initial_idx_mask[x,y,z] = idx_val
    idx_val += 1

intial_idx_mask_img = nb.Nifti1Image(initial_idx_mask,affine=m2.affine,header=m2.header)
intial_idx_mask_img.set_data_dtype(int)
res = nr.intensity.intensity_propagation(intial_idx_mask_img,domain=domain_mask,combine='min',target='zero',distance_mm=distance_mm)

# this is the number of voxels that are missing from the indexed mask that were originally in the binary mask (this can happen b/c things are not connected)
(res['result'].get_fdata()[m2.get_fdata().astype(bool)]==0).sum()
```

# How to extract summary values from ROIs identified in a parcel mask

# How to map summarized values (or their processing derivatives/statistics) back into the space from which they came