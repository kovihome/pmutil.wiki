# Tips and tricks using pmutil

## Saving and reusing command line

When running **ppl** commands, the command line is saved into a shell script file named according to the command (e.g., `calibrate`, `photometry`, `refcat`, `tranzient`). These scripts are executable, allowing the command to be rerun with the original parameters.  

**Example:**  
```
ppl-refcat -o "Z UMi" -u 20200331_z_umi/
```

Afterward, the execution can be repeated with:  
```
20200331_z_umi/refcat
```
---

## Managing image creation time

For DSLR cameras – unless specifically set otherwise – the raw file will record the image timestamp in local time. However, the processing expects the time to be in UT. During the raw -> FITS conversion, the calibration program automatically converts the timestamp to UT.

If the image already contains a UT timestamp, you can inform the program not to modify the timestamp using the command-line option:  
```
ppl-calibrate -t UT
```

If your images are always taken in UT and you don't want to specify the option every time, modify the `IMAGE_TIME="LT"` setting in the **ppl-calibrate** configuration file to: `IMAGE_TIME="UT"`. This will set UT as the default image timestamp.
If you occasionally need to use local time instead, you can override this by using the command-line option: `ppl-calibrate -t LT`

---

## Variable stars in the reference catalog

When a reference catalog is created for an object or image using the **ppl-refcat** command, 
it is advisable to review the variables in the catalog. This is because photometry can produce incorrect results 
if not handled carefully due to various reasons.  

The following situations may lead to inaccurate results:  

- The variable star is too close to a bright star, where the brighter star's disk obscures the variable or falls within the aperture.  
- The variable star is located within a nebulous object, such as a supernova near the galaxy core, the central star of a planetary nebula, or variable stars in nebulae.  

In such cases, treat the results with caution.  

If the brightness of these variables is not required, you can comment out their entries in the reference catalog file 
by adding a `#` character at the beginning of the respective line.

---

## Observing more object in one night

If multiple objects are observed during a single night, it is advisable to structure the image file directories in a way that makes processing as straightforward as possible. It is recommended to include the date and the object's name in the directory names.  

For example, if all observations from January 1, 2020, are located in the `~/photometry/20200101` directory, the directory structure could look like this:  

```
.
├── 20200101
│   ├── Bias
│   ├── Dark
│   ├── Flat-Bias
│   ├── Flat-Dark
│   ├── Flat
├── 20200101_x_umi
│   ├── Light
├── 20200101_z_umi
│   ├── Light
└── 20200101_r_crb
    └── Light
```

The calibration images are located in a single directory, `20200101`.  
In this case, processing can be done using the following commands:  

```bash
cd ~/photometry/20200101
ppl-calibration -c all -e skip 20200101
ppl-colorize -m sqrt 20200101
ppl-refcat ???
ppl-photometry -c all -n ABC 20200101
```
---
## Standard photometry

![Static Badge](https://img.shields.io/badge/TBD-red)

---

## Types of the transient search
The **pmutil** tool supports multiple methods for searching transients. These different methods can be applied at various stages of image processing.  

### Transient search based on deviations from catalog data  
![Static Badge](https://img.shields.io/badge/TBD-red)  

### Transient search based on photometry in sequences or archived images  
![Static Badge](https://img.shields.io/badge/TBD-red)  

### Transient search using image subtraction in sequences or archived images  
![Static Badge](https://img.shields.io/badge/TBD-red)
