# General Format
### Open a Terminal
ssh user@hostname -p8889

cd directory_to_work

module load anaconda3

jupyter lab/notebook --port=8889 --no-browser

### Open new terminal
ssh -N -f -L localhost:8888:localhost8889 user@hostname -p9999

### You can now open a browser and type localhost:8888, which will connect you





