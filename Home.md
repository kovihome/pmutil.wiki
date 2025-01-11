Welcome to the pmutil wiki!

# Installation

## Prerequisites
Before using pmutil, ensure that the following external applications are installed on your system:
- **[FITSH 0.9.3+](https://fitsh.net/)**
- **[Astrometry.net 0.81+](http://astrometry.net/)**
- **[SExtractor 2.19.5+](https://www.astromatic.net/software/sextractor)**
- **[ExifTool 10.82+](https://sourceforge.net/projects/exiftool/)**

Executing pmutil requires **python** 3.8+ with the following python packages:
**astropy** 5.0+, **astroquery** 0.4+, **matplotlib** 3.1+, **numpy** 1.18+, **pillow** 5.3+, **photutils** 0.7+,
**rawpy** 0.17+, **regions** 0.5+, **scipy** 1.4+, **xmltodict** 0.12+

For detailed installation instructions see the page [Install external packages](./InstallExternalPackages).

## Install pmutil
1. Clone the pmutil repository:
   ```bash
   git clone https://github.com/kovihome/pmutil.git
   ```
2. Navigate to the pmutil directory and install pmutil commands:
   ```bash
   cd pmutil/pmutil/src/main
   ./configure
   ```
## Configuration
After installation pmutil's configuration files resides in the `~/.pmlib` folder. Files that have to be modified are:

- **ppl.cfg**: pmutil configuration and default values, including file name convention.
- **astrometry.cfg**: astrometry.net configurations.
- **sex.cfg**: source-extractor configurations.

For detailed instructions to modify these files see [Configuration](./Configuration) page.

# How to use pmutil

## Conventions
The operation of `pmutil` assumes certain conventions regarding the directory structure and file naming.

These conventions can be overriden by modifying `~/.pmlib/ppl.cfg` configuration file.

More on conventions see [Conventions](./Conventions) page.

## Photometric Processing Workflow
The complete photometry pipeline are performed by several command line scripts.
1. `ppl-calibration`: [Calibrate and stack raw images](./Calibration).
2. `ppl-refcat`: [Create reference catalog of variables and comparison starts for the photometry](./Refcat).
3. `ppl-photometry`: [Do astrometry and photometry on calibrated images, make report of the results](./Photometry).
4. `ppl-transient`: [Search transient objects in the photometry result](./TransientSearch).
5. `ppl-colorize`: [Create color image for demonstration purposes](./Colorize).
6. `ppl-clean`: [Clean up folders and archive results](./Clean).

# Tips and Tricks
- [Saving and reusing command line](./TipsAndTricks#saving-and-reusing-command-line)
- [Managing image creation time](./TipsAndTricks#managing-image-creation-time)
- [Variable stars in the reference catalog](./TipsAndTricks#variable-stars-in-the-reference-catalog)
- [Observing more object in one night](./TipsAndTricks#observing-more-object-in-one-night)
- [Standard photometry](./TipsAndTricks#standard-photometry)
- [Types of the transient search](./TipsAndTricks#types-of-the-transient-search)

# Structure of files used or created by pmutil
- `refcat`: [Photometry Reference Catalog File Structure](./FileStructure#photometry-reference-catalog-file-structure)
- `*.cmb`: [Combined Photometry File Structure](./FileStructure#combined-photometry-file-structure)
- `*.extended.aavso`: [AAVSO Report File Structure](./FileStructure#aavso-report-file-structure)

---
For additional help, visit the [pmutil GitHub page](https://github.com/kovihome/pmutil).

