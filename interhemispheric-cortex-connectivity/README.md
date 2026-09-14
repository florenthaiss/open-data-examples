# Interhemispheric Cortex Connectivity Microscopy Dataset

## Overview

This dataset contains high-resolution light-sheet microscopy volumes of mouse brains, acquired using ExA-SPIM (Expansion-Assisted Selective Plane Illumination Microscopy) to map interhemispheric cortical connectivity. The data captures callosal projection neurons and their axonal arbors spanning both brain hemispheres.

The dataset is hosted on the [Registry of Open Data on AWS](https://registry.opendata.aws/interhemispheric-cortex-connectivity/) through the AWS Open Data Sponsorship Program.

A companion tutorial notebook is available: [`get-to-know-a-dataset.ipynb`](get-to-know-a-dataset.ipynb).

## Data Access

All data is stored in a public Amazon S3 bucket in the `eu-west-3` (Paris) region:

```
s3://haisslab
```

No AWS account is required to browse or download data — all access is anonymous:

```bash
# List all data assets
aws s3 ls --no-sign-request s3://haisslab/

# Download a specific data asset
aws s3 sync --no-sign-request s3://haisslab/exaSPIM_123456_2025-11-28_18-23-50/ ./local_copy/
```

> **Tip:** the OME-Zarr volume is the recommended entry point for analysis and can be streamed directly from S3 without downloading (see below). Each asset also contains the raw Imaris `.ims` acquisition file, which is very large (~843 GB) and generally not needed.

## Imaging Platform

| Parameter | Value |
|-----------|-------|
| Microscope | ExA-SPIM (Expansion-Assisted Selective Plane Illumination Microscopy) |
| Acquisition software | [`voxel`](https://github.com/AllenNeuralDynamics/voxel) (Allen Institute for Neural Dynamics) |
| Camera | Vieworks VP-151MX (14-bit mono, binning 1) |
| Available laser lines | 488 nm, 561 nm, 639 nm (Coherent Genesis MX) |
| Voxel size (full resolution) | 0.748 µm × 0.748 µm (XY) × 1.0 µm (Z) |
| Expansion factor | [to be filled by the data provider] |
| Effective optical resolution | [to be filled by the data provider] |
| Detection objective | [to be filled by the data provider] |
| File format | OME-Zarr (OME-NGFF v0.4), plus raw Imaris `.ims` |

## Sample Preparation

[To be filled by the data provider:]
- Species: *Mus musculus*
- Strain: [e.g., C57BL/6J]
- Labeling strategy: [e.g., viral tracing with AAV-GFP / transgenic reporter]
- Target cell population: [e.g., callosal projection neurons in cortical layers II/III and V]
- Tissue clearing/expansion protocol: [e.g., expansion microscopy with X× gel, reference protocol]

## Bucket Organization

Following the [AIND data organization model](https://allenneuraldynamics.github.io/data.html), the bucket is organized as a flat list of data assets. Each data asset is a self-contained directory with the following naming convention:

```
exaSPIM_<subject-id>_<acquisition-date>_<acquisition-time>/
```

### Example structure

```
s3://haisslab/
    exaSPIM_123456_2025-11-28_18-23-50/
        acquisition.json                          # Acquisition metadata (aind-data-schema)
        tile_000000_ch_639_z60_2500.ome.zarr/    # Multiscale OME-Zarr volume
            .zattrs
            .zgroup
            0/                                    # Full resolution (2441 × 10640 × 14192)
            1/                                    # 2× downsampled
            2/                                    # 4× downsampled
            ...
            7/                                    # 128× downsampled
        derivatives/
            acquisition_config.yaml               # Acquisition software configuration
            instrument_config.yaml                # Microscope hardware configuration
            output_2025-11-28_17-50-54_experiment.log
        exaSPIM/
            tile_000000_ch_639.ims                # Raw Imaris acquisition (~843 GB)
            Snapshots/                            # Preview PNGs
```

## Metadata

Each data asset includes an **`acquisition.json`** file conforming to the [aind-data-schema](https://github.com/AllenNeuralDynamics/aind-data-schema/) `acquisition` model (schema version 1.0.4). It records:

- Subject / specimen identifier
- Session start and end time
- Experimenters
- Tile layout, per-tile coordinate transformations (scale and translation)
- Channel information: excitation wavelength and power, detector, filter wheel index
- **Anatomical axis orientation** — for this dataset the array axes map as:
  - `Z` (dim 0) = left → right
  - `Y` (dim 1) = inferior → superior
  - `X` (dim 2) = anterior → posterior
- Chamber immersion medium and refractive index

The `derivatives/` directory additionally contains the raw acquisition-software (`acquisition_config.yaml`) and instrument (`instrument_config.yaml`) configuration files, and the acquisition log.

## Data Format: OME-Zarr

Imaging data is stored in [OME-Zarr](https://ngff.openmicroscopy.org/) format (OME-NGFF v0.4). The array is 5-D with axes **`(t, c, z, y, x)`** — a single time point and a single channel — so index `[0, 0]` to obtain the 3-D `(z, y, x)` volume. Eight pyramid levels (`0`–`7`) are provided, each downsampling by 2× in every spatial axis.

- **Multiscale access**: browse a ~23 MB overview (level `5`) before touching full-resolution data
- **Cloud-native streaming**: compatible with tools like Neuroglancer, napari, BigDataViewer
- **Chunked storage**: level `0` uses `16 × 2048 × 2048` chunks, optimized for partial reads over the network

### Viewing data remotely

You can view OME-Zarr data directly from S3 without downloading:

```python
# Using napari with the napari-ome-zarr plugin
import napari

viewer = napari.Viewer()
viewer.open("s3://haisslab/exaSPIM_123456_2025-11-28_18-23-50/tile_000000_ch_639_z60_2500.ome.zarr",
            plugin="napari-ome-zarr")
napari.run()
```

```python
# Using Python with zarr, s3fs and dask (anonymous access)
import s3fs, zarr
import dask.array as da

fs = s3fs.S3FileSystem(anon=True)
store = s3fs.S3Map(
    root="haisslab/exaSPIM_123456_2025-11-28_18-23-50/tile_000000_ch_639_z60_2500.ome.zarr/5",
    s3=fs,
)
z = zarr.open(store, mode="r")
data = da.from_zarr(z)[0, 0]   # (z, y, x)
print(f"Shape: {data.shape}, Dtype: {data.dtype}, Chunks: {data.chunksize}")
```

## License

This dataset is released under the [Creative Commons Attribution 4.0 International License (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/).

## Citation

If you use this dataset, please cite:

> [Haiss et al. (YEAR). TITLE. JOURNAL. DOI: XXXX]

Additionally, please include the following data availability statement:

> Data are available at https://registry.opendata.aws/interhemispheric-cortex-connectivity/.

## Contact

- **Florent Haiss** — florent.haiss@pasteur.fr
- **Institut Pasteur** — https://www.pasteur.fr

## Acknowledgements

This dataset is hosted through the [AWS Open Data Sponsorship Program](https://aws.amazon.com/opendata/open-data-sponsorship-program/).
