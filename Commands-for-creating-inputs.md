### dielectric constant with RPA

vise vs -t dielectric_dfpt -d ../structure_opt -uis IBRION 2 LRPA True

### dielectric dependent hybrid functional

vise vs -t band -x pbe0 -d ../band --file_transfer_type WAVECAR c -uis ALGO Subrot NELM 1 LWAVE False AEXX **$((1/dielectric_constant))**

### dos with several volumetric files

vise vs -t dos -d ../structure_opt -uis LVTOT True LAECHG True LELF True KPAR 1

### making all the input files for defect directories

for i in \`file *_*_* perfect | grep dir | cut -d: -f1\`;do cd $i; vise vs -t defect ; cd ../;done

### phonon calc with DFPT 

Construct supercell POSCAR
vise_util mpp -u POSCAR_unitcell

then run

vise vs -t dielectric_dfpt --options kpt_mode uniform -uis LEPSILON False