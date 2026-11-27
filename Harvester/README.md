# Harvester

The Harvester downloads AIS data, subsamples vessel positions, and appends weather data. Run the shell commands below from the [repository root](../README.md).

## Requirements

Install the [Harvester dependencies](../requirements.harvester.txt) in your Python environment.

```sh
python3 -m pip install -r requirements.harvester.txt
```

## Usage

The script requires accounts for the following webservices:

- [CMEMS](https://resources.marine.copernicus.eu/?option=com_csw&task=results?option=com_csw&view=account)
- [RDA](https://rda.ucar.edu/index.html?hash=data_user&action=register)

The credentials of these services MUST be entered into `EnvironmentalData/.env.secret` as outlined here:

   ```sh
   UN_CMEMS=
   PW_CMEMS=
   UN_RDA=
   PW_RDA=
   ```

Start harvesting with the following command:

```sh
PYTHONPATH=. python3 Harvester/main.py --year=2019 --minutes=30 --dir="$PWD/data"
```

- `year`: the year(s) to download AIS-data. Expected input a year 'YYYY' , a range of years 'YYYY-YYYY' or multiple years 'YYYY,YYYY,YYYY'.

- `minutes`: is the sub-sampling interval in minutes.

- `dir`: the absolute path where to keep data. The example writes beneath the current directory.

- **optional** arguments:

  - `step`: starts the script at a specific step:

    1. Download,
    2. Subsample,
    3. Appending weather data.

    If `step` equals `0` (default value), the script runs all steps starting from step 1.

  - `clear`: clears files of `year` ONLY after step 2 is done.

  - `--depth-first`: processes one file at a time.

## Docker

You can use the [Dockerfile](../Dockerfile.harvester) to build a docker image and run the script in its own isolated environment. It is recommended to provide a volume to persist the data between each run. You can specify all arguments including the optional ones as environment variables when creating/starting the container as outlined in the following. The labels used are following the [Image And Container Label Specification](https://wiki.52north.org/Documentation/ImageAndContainerLabelSpecification) of 52°North.

1. Build:

   ```sh
   docker build \
      --build-arg GIT_COMMIT=$(git rev-parse -q --verify HEAD) \
      --build-arg BUILD_DATE=$(date -u +"%Y-%m-%dT%H:%M:%SZ") \
      --file Dockerfile.harvester \
      -t 52north/mari-data_harvester:1.0.0 .
   ```

   Ensure, that the version of the image tag is matching the version in the Dockerfile, here: `1.0.0`.

1. Create named volume:

   ```sh
   docker volume create \
      --label org.52north.contact=dev-opser+mari-data_harvester@example.org \
      --label org.52north.context="MariData Project: Data Harvesting Script" \
      --label org.52north.end-of-life=$(date -d "+365 days" -u +"%Y-%m-%dT%H:%M:%SZ") \
      mari-data-harvester_data
   ```

1. Run:

   ```sh
   docker run \
      --label org.52north.contact=dev-opser+mari-data_harvester@example.org \
      --label org.52north.context="MariData Project: Data Harvesting Script" \
      --label org.52north.end-of-life=$(date -d "+365 days" -u +"%Y-%m-%dT%H:%M:%SZ") \
      --label org.52north.created='$(date -u +"%Y-%m-%dT%H:%M:%SZ")' \
      --volume mari-data-harvester_data:/mari-data/data \
      --volume "$PWD/EnvironmentalData/.env.secret":/mari-data/EnvironmentalData/.env.secret:ro \
      --env-file docker.env \
      --name=mari-data_harvester \
      --detach \
      52north/mari-data_harvester:1.0.0 \
      && docker logs --follow mari-data_harvester
   ```

   with `docker.env` containing the following information:

   ```sh
   YEAR=2015-2021
   MINUTES=5
   DATA_DIR=/mari-data/data
   STEP=0
   DEPTH_FIRST=--depth-first
   CLEAR=--clear
   ```
