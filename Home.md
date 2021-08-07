# Installation

`git clone https://github.com/hasadna/open-bus-gtfs-etl.git`

`git clone https://github.com/hasadna/open-bus-stride-db.git`

`python3.8 -m venv venv`

`. venv/bin/activate`

`python -m pip install -r open-bus-stride-db/requirements.txt`

`python -m pip install -r open-bus-gtfs-etl/requirements.txt`
`python -m pip install -e open-bus-stride-db`

`echo "export SQLALCHEMY_URL=postgresql://postgres:123456@localhost" > open-bus-gtfs-etl/.env`