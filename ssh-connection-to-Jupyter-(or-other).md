# General Format
### Open a Terminal
ssh user@hostname 

cd directory_to_work

module load anaconda3

jupyter notebook --port=8889 --no-browser

### Open new terminal on your computer
ssh -N -f -L localhost:8888:localhost:8889 user@hostname

### You can now open a browser and type localhost:8888, which will connect you

# Extra
### If you are a lazy typer/ssh-er, you might want to create a config file
This allows you to only type in "ssh your-alias"

Here is how the file should look:

https://www.youtube.com/watch?v=bO9eX5JIHdE

the appropriate directory of this file will depend on your operating system, so use google.





