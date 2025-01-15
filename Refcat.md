# Creating Reference Catalog for the Photometry

Creates a photometry reference catalog for a specific object, coordinates, or based on a given image.  

### Command-Line Options  
Command-line switches can be viewed using the command: `ppl-refcat --help`  

```
ppl-refcat, version 1.2.0 
Create reference catalog for photometry.

Usage: ppl-refcat [OPTIONS]... FOLDER_NAME

Mandatory arguments to long options are mandatory for short options too.
  -o,  --object object_name     object (variable star) name
  -c,  --coords ra,decl         coordinates of the center of reference frame, valid format is 12:34:56.7,-12:34:56.7
  -n,  --field-name field_name  standard field name
  -i,  --image filename         image file name
  -f,  --field size             field size in arcmin, default is 60 arcmin
  -a,  --all                    collect all variables ; if not set, collect variables having AUID only
  -r,  --field-stars            collect field stars
  -l,  --limit                  magnitude limit for field star selection
  -u,  --update                 update catalog file, if exists
  -w,  --overwrite              overwrite catalog file, if exists
  -h,  --help                   print this page 
```
    
### Functionality  
The `ppl-refcat` program generates a photometry reference catalog and saves it with a specified filename.  
The objects in the catalog are determined by two primary factors: the center of the field and its size. The center can be specified by:  
- The `-c` option with coordinates.  
- The `-o` option with the name of the object at the center (e.g., a variable star).  
- The `-n` option with the name of a photometric standard field.  
- The `-i` option with an image file, using its center coordinates.  

### Details of Command-Line Options  
- `-o`, `--object`  
  Name of the object at the center of the field, typically a variable star. If the name contains spaces, enclose it in quotation marks or replace spaces with underscores.  
- `-c`, `--coords`  
  Coordinates for the center of the field in `12:34:56.7,-12:34:56.7` format.  
- `-n`, `--field-name`  
  Name of a photometric standard field.  
- `-i`, `--image`  
  Use the center coordinates of the specified image file.  
- `-f`, `--field`  
  Size of the field in arcminutes.  
- `-a`, `--all`  
  Include all variables in the catalog. If this option is not provided, only variables with an AUID identifier are included.  
- `-r`, `--field-stars`  
  Include field stars in the catalog.  
- `-l`, `--limit`  
  Brightness lower limit for selecting field stars. Default values can be configured (see the [Configuration](./Configuration) section). Only valid with the `-r` option.  
- `-u`, `--update`  
  Updates the catalog if it exists. User modifications (comments, added objects) are preserved.  
- `-w`, `--overwrite`  
  Overwrites the catalog file if it exists, removing prior user modifications.  

### Catalog Contents  
The catalog includes three types of objects:  
1. **Variable stars**: Data obtained from the AAVSO VSX catalog.  
2. **Comparison stars**: Obtained from the AAVSO VSP photometry table or photometric standard star tables.  
3. **Field stars**: Data fetched from the selected star catalog (currently defaults to UCAC-4). The brightness lower limit for field stars can be specified.

For more informations about reference catalog file structure see [Photometry Reference Catalog File Structure](./FileStructure#photometry-reference-catalog-file-structure).

