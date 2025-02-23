# Voxel Object
## Notes
The Voxel Object node is responsible for handling the voxel mesh, rendering, damage, and debris generation.
## Properties
### **Main** - No subgroup
* **`Invulnerable`**: Prevents VoxelObjects from taking damage
* **`Darkening`**: Toggle damage darkening affect
### Debri - Debri generated when voxels are destroyed
* **`Debri Type`**
  - **`None`**: No debri will generate
  - **`Rigid Body`**: Generate Static Bodies for debri, relistic but heavy performence impact
  - **`Multimesh`**: Generate a multimesh for debri, primitive physics with no collision but little performence impact.
* **`Debri Weight`**: Debri gravity
* **`Debri Density`**: Percent of destroyed voxels turned into debri
* **`Debri Lifetime`**: Amount in seconds before debri is destroyed
### Dithering - Random noise added to voxel object
* **`Dark Dithering`**: Amount of darkening
* **`Light Dithering`**: Amount of lightening
* **`Dithering Bias`**: Ratio of lighting to darkening
* **`Dithering Seed`**: Seed used when dithering
### Experimental - Unstable and/or Unoptimized features
* **`Remove Floating Voxels`**: Destroys voxels not connected to the voxel main body
### Resources - Stores primary resources
* **`Voxel Resource`**: Contains information about voxels
* **`Destruction Resource`**: Contains debri along with voxel health
## Methods
### `populate()` - Recreates mesh, generally called after dithering is changed
# Voxel Damager
## Notes
The Voxel Damager node is responsible for storing damage information and calling the damage function for each voxel.
Requires a CollisionShape3D as a child node with a SphereShape.
## Properties
### **Main** - No subgroup
* **`Debri Type`**
  - **`Blacklist`**: ALL voxel objects EXCEPT the specified group will be damaged
  - **`Whitelist`**: ONLY voxel objects WITH the specified group will be damaged
* **`Group`**: Group to Blacklist|Whitelist
### Damage - Damage to voxels
* **`Base Damage`**: Initial damage
* **`Damage Curve`**: Damage decay from left(center of damager) to right(end of damager)
### Power - Velocity of launched debri divided by debri weight
* **`Base Power`**: Initial power
* **`Power Curve`**: Damage decay from left(center of power) to right(end of power)
* **`Debri Knockback`**: Toggle StaticBody voxel debri knockback
## Methods
### `hit()` - Damages Voxels in voxel damager