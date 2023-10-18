# Summary

This repository also contains an earlier Python script we've developed call "regrid_ExactExtract.py" which essentially highlights how to implement a rasterization tool executable called [ExactExtract](https://github.com/isciences/exactextract) (https://github.com/isciences/exactextract) to calculate lumped meteorological forcings into NextGen formatted forcing files. The assumption for this script is that a given user has already pre-compiled an ExactExtract executable on their given Linux environment for a given user to execute a Python script and utilize the ExactExtract executable directly to regrid AORC[AORC](https://hydrology.nws.noaa.gov/aorc-historic/Documents/AORC-Version1.1-SourcesMethodsandVerifications.pdf) reanalysis data from a given hydrofabric geojson file into NextGen configured catchment csv files or a single netcdf file. These output files can be directly ingested into the NextGen model engine forcings provider to utilize as lumped meteorological forcings for a NextGen formulation configuration. This script was a preliminary method to the NextGen lumped forcings driver.

# Example Python code to execute the Python script

python regrid_ExactExtract.py -i ./input -o ./output -a ./AORC_data_pathway -w ./weight_files/ -f ./forcing_output_files/ -e_csv ./forcing_output_files/csv_files/ -c ./VPU12.geojson -e ./pathway/to/exactextract/executable -j 10

# Explanation of Python function user arguments

"-i", dest="input_root", type=str, required=True, help="The input directory with csv files"
"-o", dest="output_root", type=str, required=True, help="The output file path"
"-a", dest="aorc_netcdf", type=str, required=True, help="The input aorc directory containing netcdf files"
"-w", dest="weight_files", type=str, required=True, help="The output weight files sub directory"
"-f", dest="forcing", type=str, required=True, help="The output forcing files sub directory"
"-c", dest="catchment_source", type=str, required=True, help="The hydrofabric catchment geojson file or data source"
"-e_csv", dest="ExactExtract_csv_files", type=str, required=True, help="The output sub directory for ExactExtract csv files created from each AORC file"
"-e", dest="ExactExtract_executable", type=str, required=True, help="The pathway pointing to the ExactExtract executable"
"-j", dest="num_processes", type=int, required=False, default=96, help="The number of processes to run in parallel"
