## Output Files

All output files are written out to the ```output``` directory. They are, as standard:

```
integrated_line_profile.out        model_properties.out        log_file.out                  
dust_grid.out                      grid.out                                        
```

Additional output files may be produced if certain flags in the input.in file are turned on. These are:

```
integrated_line_profile_binned.out modelled_line_fine_res.out los_line_profile.out  
multiple_los_line_profiles.out     multiple_los_bins.out
```

Descriptions of each file are given below.

#### integrated_line_profile.out        
The modelled line profile integrated over the entire domain (i.e. all escaped packets). Columns are wavelength (nm), velocity (km/s) and relative flux.

#### model_properties.out        
A summary of many useful properties of the model including dust optical depths, % absorbed packets, volume of the ejecta etc.

#### log_file.out                  
A log file listing some properties of the dust and any error messages thrown by the code. 

#### dust_grid.out                      
Comparable to the input file ```grid.in```, 3 columns listing the x, y and z coordinates of the cells in the cartesian grid with a fourth column listing the relative dust densities.

#### grid.out   
As per ```dust_grid.out``` but the fourth column lists the relative gas densities.
