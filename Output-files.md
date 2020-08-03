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

Descriptions of each file are given below:


#### integrated_line_profile.out        
The modelled line profile integrated over the entire domain (i.e. all escaped packets). Columns are wavelength (nm), velocity (km/s) and relative flux. The wavelength grid will have the number of divisions specified in the ```input.in``` input file.


#### model_properties.out        
A summary of many useful properties of the model including dust optical depths, % absorbed packets, volume of the ejecta etc.


#### log_file.out                  
A log file listing some properties of the dust and any error messages thrown by the code. 


#### dust_grid.out                      
Comparable to the input file ```grid.in```, 3 columns listing the x, y and z coordinates of the cells in the cartesian grid with a fourth column listing the relative dust densities.


#### grid.out   
As per ```dust_grid.out``` but the fourth column lists the relative gas densities.

----
The following files are written out under certain conditions:

#### integrated_line_profile_binned.out 
If using observed data, this file describes the modelled line profile but bins the packets into the same velocity bins as the observed profile. This makes for much more straightforward comparison with the observed data, calculation of &chi;<sup>2</sup> etc. * Note that columns are different to ```integrated_line_profile.out``` and are velocity (km/s), relative flux, and relative (Monte Carlo) error. 


#### los_line_profile.out  
If using a line of sight, this file describes the modelled line profile along the z-axis. Only packets that escape within a cone of angle &pi;/12 around the z-axis are collected. Columns are wavelength (nm), velocity (km/s), relative flux.

#### multiple_los_line_profiles.out     
If dividing the domain into multiple lines of sight, this file lists the modelled line profiles for each line of sight. If, for example, 20 divisions in each of &phi; and &theta; are specified, then 400 individual line profiles will be written to this file, concatenated one after the other. 

#### multiple_los_bins.out
To be used in conjunction with multiple_los_line_profiles.out, the columns in this file list the number of the line of sight, the number of the division in &phi;, the number of the division in &theta;, the corresponding value of &phi;, and the corresponding value of &mu;=cos &theta;.


#### modelled_line_fine_res.out 
If using observed data, this file describes the modelled line profile and the mapping from the velocity grid with the number of division specified by the user (ideally this is higher than the number of divisions in the observed data) to the observed data velocity grid. Columns are velocity (km/s; divisions specified by user), relative flux, corresponding number of observed velocity bin, corresponding velocity of observed velocity bin (km/s). 