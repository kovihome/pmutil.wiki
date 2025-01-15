# Astrometry and photometry

### Command-Line Options

You can view the command-line switches with the command `ppl-photometry --help`.

```
ppl-photometry, version 1.2.0
Make photometry on calibrated FITS images.

Usage: ppl-photometry [OPTIONS]... [BASE_FOLDER]
Make photometry on calibrated FITS images.

Mandatory arguments to long options are mandatory for short options too.
  -c,  --color arg        set filter(s), arg is the color code, default color is 'Gi', 
                          for available color codes see below
  -n,  --name nameCode    set observer code for the AAVSO report
  -t,  --method method    magnitude calculation method ; values are: comp, gcx, lfit
  -h,  --help             print this page
  -w,  --overwrite        force to overwrite existing results
standardization:
  -m,  --make-std         create standard coefficients from a Standard Area and save them (for all color photometry)
  -s,  --use-std          use standard coefficients ; calculate standard magnitudes (for all color photometry)
  -a,  --adhoc-std        create standard coefficients and use them for calculate standard magnitudes 
                          (for all color photometry)
       --show-graph       show ensemble or standard coefficient graphs for diagnostic or illustration purpose
       --save-graph       save ensemble or standard coefficient graphs for diagnostic or illustration purpose
       --camera           set camera name ; this overrides DEF_CAMERA settings in ppl.cfg, 
                          but does not override the INSTRUME FITS header value
       --telescope        set telescope name ; this overrides DEF_TELESCOPE settings in ppl.cfg, 
                          but does not override the TELESCOP FITS header value
tranzient search:
   -z, --tranzi           source of the tranzient search ; cat – catalog, pm – photometry, img – image substraction
   -r, --ref-folder       reference folder

Available filter color codes are:
  Gi | G | gi | g         green channel
  Bi | B | bi | b         blue channel
  Ri | R | ri | r         red channel
  all | ALL | All         all channels, results 3 separate frame
```

For images stored in multiple directories (e.g., by object in separate sequence folders), specify the directories using the `BASE_FOLDER` parameter. The program examines all directories containing the specified value in their name.

### Explanation of Command-Line Options:

**General options**:

- **`-c` / `--color` `<color>`**  
  Specifies the color channel for processing. If set to `all`, all three channels will be processed. The default is `all`.

- `-n` / `--name` `name-code`  
  Observer code for the AAVSO report.

- `-t` / `--method method`  
  Magnitude calculation method. Options: \
  **comp**: Uses a single comparison star selected automatically based on the smallest error. \
  **gcx**: Uses the GCX robust averaging method for ensemble photometry (default).\
  **lfit**: General line fitting for ensemble photometry.

- `-h` / `--help`  
  Displays help information.

- `-w` / `--overwrite`  
  Forces the program to overwrite existing results.

**Standardization Options**:

- `-m` / `--make-std`  
  Calculates and saves standard coefficients from a standard area (applicable for all color photometry).

- `-s` / `--use-std`  
  Uses standard coefficients to calculate standard magnitudes (applicable for all color photometry).

- `-a` / `--adhoc-std`  
  Performs ad-hoc standardization: calculates coefficients and applies them to determine standard magnitudes (applicable for all color photometry).

- `--show-graph`  
  Displays diagnostic graphs for ensemble or standard coefficients. Pauses execution until the graph window is closed.

- `--save-graph`  
  Saves diagnostic graphs for ensemble or standard coefficients to files.

**Equipment Overrides**:

- `--camera`   
  Sets the camera name, overriding the DEF_CAMERA setting in ppl.cfg but not the INSTRUME FITS header value.

- `--telescope`  
  Sets the telescope name, overriding the DEF_TELESCOPE setting in ppl.cfg but not the TELESCOP FITS header value.

**Transient Search Options**:

- `-z` / `--tranzi`  
  Method for transient detection. Options:\
  **cat**: Based on a catalog.\
  **pm**: Based on photometry.\
  **img**: Based on image subtraction.

- `-r` / `--ref-folder`  
  Reference folder for transient search. Required for combined images in pm or img mode. Optional for sequences; if not specified, the best image in the sequence is used as the reference.

### Operation of `ppl-photometry`  

The script performs the following steps:  
1. **Astrometric Calibration**: Determines the astrometric parameters, center coordinates, and dimensions of the image using the `astrometry.net` program. The calibrated FITS file is saved with the `.ast.fits` extension. Astrometric data is added to the FITS file header.  

   > Note: `astrometry.net` runs offline, requiring the necessary index files to be pre-downloaded. Refer to the "[Downloading Offline Astrometry Files](./InstallExternalPackages#astrometrynet)" section for details.  

2. **Source Detection**: Extracts instrumental magnitudes and star coordinates using the `source-extractor` program. Results are saved in `<FITS-file-name>.cat`.  

3. **Reference Matching**: Filters stars based on the reference catalog (variables, comparison stars) using the `ppl-refcat` script. Matches are made by coordinate overlap.  

4. **Magnitude Calculation**: Determines actual magnitudes using comparison stars from the reference catalog. Methods include single comparison, ensemble photometry, or standardization.  

5. **Saving Results**: Saves results in an [AAVSO extended format](https://www.aavso.org/aavso-extended-file-format) file.  


### Standardization  
The program supports calculating standard magnitudes when photometry includes combinations such as `Bi+Gi`, `Gi+Ri`, or `Bi+Gi+Ri`.  

- **Standard Coefficient Calculation**: Requires an image of a standard area (SA) with known standard stars. Run photometry with the `-m` option to compute and save coefficients.  

- **Applying Standard Coefficients**: Use the `-s` option to calculate standard magnitudes from `Bi`, `Gi`, `Ri` brightnesses. Results are stored in the output file.  

- **Ad-Hoc Standardization**: Use the `-a` option for on-the-fly calculation and application of coefficients based on comparison stars in the current image. These coefficients are not saved but are included in the result file.  



