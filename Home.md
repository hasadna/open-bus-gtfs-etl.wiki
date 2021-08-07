# Installation
1. Clone both repositories: open-bus-gtfs-etl and open-bus-stride-db:

    * `git clone https://github.com/hasadna/open-bus-gtfs-etl.git`

    * `git clone https://github.com/hasadna/open-bus-stride-db.git`

1. Create virtual environs and activate it:

    * `python3.8 -m venv open-bus-gtfs-etl/venv`

    * `. open-bus-gtfs-etl/venv/bin/activate`

1. Install requirement packages and install open-bus-stride-db package 

    * `python -m pip install -r open-bus-stride-db/requirements.txt`

    * `python -m pip install -r open-bus-gtfs-etl/requirements.txt`

    * `python -m pip install -e open-bus-stride-db`

1. Create .env file with database connection string: 

    * `echo "export SQLALCHEMY_URL=postgresql://postgres:123456@localhost" > open-bus-gtfs-etl/.env`

# Prepare environment
before executing the app, you need to activate the virtual environment and the .env file:

`. venv/bin/activate`

``. .env``

# Executing the app using CLI
`python -m open_bus_gtfs_etl.cli --help`


    Usage: python -m open_bus_gtfs_etl.cli [OPTIONS] COMMAND [ARGS]...

    Options:

      --help  Show this message and exit.

    Commands:

      `analyze-gtfs-stat`       Analyze GTFS files into stat route and trips

      `create-gtfs-metadata`   Create metadata file of existed GTFS files

      `download-gtfs`           Download GTFS file from MOT FTP server

      `upload-gtfs-stat-to-db`  Main endpoint for GTFS ETL.
