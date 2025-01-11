# Configurate pmutil

The configuration files used by pmutil are located in the `~/.pmlib` folder. 

## `ppl.cfg` - pmutil configuration file
This is the configuration file of pmutil, containing convention setup and user info values. 

| Parameter               | Current value               | Explanation                                                                               |
|-------------------------|-----------------------------|-------------------------------------------------------------------------------------------|
| PMLIB                   | "$HOME/.pmlib"              | The path of the pmutil configuration files                                                |
| DARKLIB                 | "$PMLIB/dark"               | The path of the master dark library (not used)                                            |
| FLATLIB                 | "$PMLIB/flat"               | The path of the master flat library                                                       |
| COEFFLIB                | "$PMLIB/coeff"              | The path for the standard coefficient files (not used)                                    |
| ARCHLIB                 | "$PMLIB/archive"            | The path of the archived photometry results                                               |
| AST_BIN_FOLDER          | "/usr/local/astrometry/bin" | The path of the astrometry.net binaries (not used in version 1.2 or above)                |
| SEXTRACTOR              | "source-extractor"          | The name of the source-extractor, before version 2.25.0, it must be changed to sextractor |
| CONFIG_FOLDER           | "$PMLIB"                    | Config folder of pmutil                                                                   |
| BIAS_FOLDER_NAME        | "Bias"                      | The name of the subfolder for bias raw images                                             |
| DARK_FOLDER_NAME        | "Dark"                      | The name of the subfolder for dark raw images                                             |
| FLAT_BIAS_FOLDER_NAME   | "Flat-Bias"                 | The name of the subfolder for flat bias raw images                                        |
| FLAT_DARK_FOLDER_NAME   | "Flat-Dark"                 | The name of the subfolder for flat dark raw images                                        |
| FLAT_FOLDER_NAME        | "Flat"                      | The name of the subfolder for flat raw images                                             |
| LIGHT_FOLDER_NAME       | "Light"                     | The name of the subfolder for light raw images                                            |
| CALIB_FOLDER_NAME       | "Calibrated"                | The name of the subfolder for calibrated images                                           |
| SEQ_FOLDER_NAME         | "Sequence"                  | The name of the subfolder for stacked images                                              |
| PHOT_FOLDER_NAME        | "Photometry"                | The name of the subfolder for photometry data                                             |
| BIAS_FILE_PREFIX        | "Bias_"                     | File name prefix for bias images                                                          |
| DARK_FILE_PREFIX        | "Dark_"                     | File name prefix for dark images                                                          |
| FLAT_FILE_PREFIX        | "Flat_"                     | File name prefix for flat images                                                          |
| LIGHT_FILE_PREFIX       | "Light_"                    | File name prefix for light images                                                         |
| SEQ_FILE_PREFIX         | "Seq_"                      | File name prefix for sequence images                                                      |
| MASTER_BIAS_FILE        | "master-bias"               | File name for master bias image                                                           |
| MASTER_DARK_FILE        | "master-dark"               | File name for master dark image                                                           |
| MASTER_FLAT_FILE        | "master-flat"               | File name for master flat image                                                           |
| DEF_NAMECODE            | "NNN"                       | Observer code for reporting results                                                       |
| DEF_CAMERA              | "Generic Camera"            | Name of the camera                                                                        |
| DEF_TELESCOPE           | "Generic Telescope"         | Name of the telescope                                                                     |
| DEF_FIELD_STAR_MG_LIMIT | 17.0                        | Magnitude limit of field stars in reference catalog                                       |

## `astrometry.cfg` - astrometry.net configuration file
The configuration file of the astrometry.net application.

After [downloading astrometry index files](./InstallExternalPackages#astrometrynet), You have to set up the path of these files in this config file.

In the section `# In which directories should we search for indices?` add the following line:
```
# In which directories should we search for indices?
add_path /usr/share/astrometry
```

## `sex.cfg` - source-extractor configuration file
This configuration file is used by source-extractor holding its configuration values.

Two parameters can be modified before using pmutil scripts:

| Parameter       | Current value               | Explanation                                                                                                                                               |
|-----------------|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| PARAMETERS_NAME | /home/user/.pmlib/sex.param | Path of the source-extractor parameters file. Change the user name to your own.                                                                           |
| SATUR_LEVEL     | 16380.0                     | Level (in ADUs) at which arises saturation. The default value is for 14 bit dynamic range, if your camera operates in different range, change this value. |


## `sex.param` - source-extractor parameter file

Don't modify any parameter value in this file, this can cause errors in the photometry process!
