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

and that’s it, you are ready to use Sibilla. You can try yourself at [the following link](https://colab.research.google.com/drive/12dahL97HbtxPltdEqw1Fu2yRjQcYHqZa?usp=sharing), which considers a [Population Model](https://github.com/quasylab/sibilla/wiki/Population-Model)