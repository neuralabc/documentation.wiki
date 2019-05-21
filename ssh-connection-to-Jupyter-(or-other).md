# General Format
### Open a Terminal
ssh user@hostname -p9999

cd directory_to_work

module load anaconda3

jupyter lab/notebook --port=8889 --no-browser

### Open new terminal
ssh -N -f -L localhost:8888:localhost:8889 user@hostname -p9999

### You can now open a browser and type localhost:8888, which will connect you

# Extra
### If you are a lazy typer/ssh-er, you might want to create a config file
This allows you to only type in "ssh your-alias"

Here is how the file should look:

https://www.youtube.com/watch?v=bO9eX5JIHdE

the appropriate directory of this file will depend on your operating system, so use google.





