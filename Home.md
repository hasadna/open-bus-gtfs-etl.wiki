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