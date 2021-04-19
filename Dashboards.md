Temporary recipe to serve dashboards:

```
sudo docker pull smithara/swarm-vre-testing
git clone https://github.com/Swarm-DISC/Swarm_notebooks.git
cd Swarm_notebooks/
git checkout staging
export VIRES_TOKEN_STAGINGDISC="****"
export VIRES_TOKEN="****"
sudo docker run --rm -it \
  -p 5006:5006 \
  -v ~/Swarm_notebooks:/home/jovyan \
  -u jovyan \
  -e VIRES_TOKEN=$VIRES_TOKEN \
  -e VIRES_TOKEN_STAGING_DISC=$VIRES_TOKEN_STAGINGDISC \
  smithara/swarm-vre-testing bash -c \
    "
    pip install --upgrade viresclient && \
    viresclient set_token https://vires.services/ows $VIRES_TOKEN && \
    viresclient set_token https://staging.viresdisc.vires.services/ows $VIRES_TOKEN_STAGING_DISC && \
    viresclient set_default_server https://vires.services/ows && \
    panel serve \
      dashboards/00_Product-Availability.ipynb \
      dashboards/02_GVO-Geomagnetic-Virtual-Observatories.ipynb \
      --allow-websocket-origin=* \
    "
```
Since credentials are already stored at `Swarm_notebooks/.viresclient.ini`, next time you can just run:
```
sudo docker run --rm -it \
  -p 5006:5006 \
  -v ~/Swarm_notebooks:/home/jovyan \
  -u jovyan \
  smithara/swarm-vre-testing bash -c \
    "
    pip install --upgrade viresclient && \
    panel serve \
      dashboards/00_Product-Availability.ipynb \
      dashboards/02_GVO-Geomagnetic-Virtual-Observatories.ipynb \
      --allow-websocket-origin=* \
    "
```

Check https://panel.holoviz.org/user_guide/Deploy_and_Export.html#launching-a-server-on-the-commandline for `panel serve` options. In particular:
```
  --index INDEX         Path to a template to use for the site index
  --num-procs N         Number of worker processes for an app. Using 0 will
                        autodetect number of cores (defaults to 1)
  --warm                Whether to execute scripts on startup to warm up the server.
```