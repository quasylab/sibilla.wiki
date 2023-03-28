Sibilla provides a Python front end that permits interacting with Sibilla back end from Python programs. The use of this front end permits using many of the available Python libraries likes, for instance, Matplotlib that simplifies data visualisation. Moreover, Sibilla can be used within a web-based IDE such as Jupyter notebook/lab and in Google Colaboratory.

# Start Sibilla Python on Google Colaboratory

The Python front end can be easily used via Google Colaboratory or via Jupyter Notebook. To use Google Colaboratory you don’t need to install anything, you just need any browser. You just need to log in to your Google account and then create a new notebook. In the notebook enter these commands in a new cell and run them to install everything is needed for Sibilla.

```
!git clone https://github.com/quasylab/sibilla
!cd sibilla && ./gradlew build -x test && ./gradlew installDist
!cp -a sibilla/shell/src/dist/scripts/sibilla_py .
!cd sibilla_py && pip install .
```

In a second cell enter the next lines of code and run them too.

```
import os
os.environ["SSHELL_PATH"]="/content/sibilla/shell/build/install/sshell/"
import sibilla
```

and that’s it, you are ready to use Sibilla. You can try yourself at [the following link](https://colab.research.google.com/drive/12dahL97HbtxPltdEqw1Fu2yRjQcYHqZa?usp=sharing), which considers a [Population Model](https://github.com/quasylab/sibilla/wiki/Population-Model).

# Start Sibilla Python on your Machine

Eventually you can install the Sibilla Python package in your own machine. To do that follow that, after the framework installation, the user should go via CLI into the folder `shell/build/install/sshell/scripts/sibilla_py` and type:

```
pip install .
```

It is important to set the environment variable SSHELL PATH as follows

```
export SSHELL_PATH=/path/repository/sibilla/shell/build/install/sshell
```

for *nix Systems,

```
setx SSHELL_PATH "\path\repository\sibilla\shell\build\install\sshell" /M
```

for Windows Systems.

Below is a simple example of a python script where the seir model is simulated.
```
import sibilla

sr = sibilla.SibillaRuntime()
sr.load_module("population")
sr.load_from_file("seir.pm")
sr.set_configuration("initial_2")
sr.add_all_measures()
sr.set_deadline(20)
sr.set_dt(0.5)
sr.set_replica(100)
sim_res = sr.simulate("test")
```

# Use Sibilla Python

In the following table, a detailed list of methods that are provided:

| Command Name                                                         | Description                                                                                                                                                                                                                                                                           |
|----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `get_modules()` | Return an array with the names of all enabled modules.
| `load_module()` | Load the module with the given name.
| `load_from_file()` | Load a specification from file.

