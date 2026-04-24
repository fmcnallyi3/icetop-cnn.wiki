## Install
this guide is not written yet, though there is a project in the works for a better install guide on the main page so it will be here shortly.
## How to Use the Project
This project is designed to use IceCube computing resources for training models. To gain access to the computing cluster, you must be sure that you are on a *submitter* node. To access a submitter node from a *cobalt* node, you may use the following command:
```bash
ssh submit
```
If you have [configured your SSH](#configuring-ssh) as given by this guide, you may access a submitter node directly from your home terminal with the same command.

Remember to load your environment:
```bash
icetop-cnn
```

Your entry point to this program is going to be [submit.py](#submitpy). This program is meant to be called from the command line.

The first model that new users are recommended to train is a baseline model. This model will serve as a point of comparison when assessing all future models.

**From the submitter with your tensorflow environment activated**, you may train a baseline energy reconstruction with the following command:
```bash
./submit.py -c phof -e 50 -m baseline -n energy_baseline -p energy
```
a baseline composition reconstruction with the following command:
```bash
./submit.py -c phof -e 50 -m baseline -n comp_baseline -p comp
```
and a baseline direction reconstruction model with the following command:
```bash
./submit.py -c phof -e 50 -m baseline -n dir_baseline -p x_dir y_dir z_dir
```

You may check on the progress of your jobs with the following command:
```bash
condor_q
```

Once your jobs have completed training, you may open the appropriate assessment notebook and evaluate your model's performance.


## Project Infrastructure
For users that have never worked on a moderately-sized project before, having interactions between multiple files can be overwhelming at first. This section of the guide will describe each component.

### architectures
This folder is designed to hold various model architecture files. All architecture files follow the same format:
- The file name is an arbitrary name for the model architecture of your choosing. It should ideally allow for you to easily identify notable properties of the model.
- The files contain a single function, *get_architecture()*, with parameters *inputs* and *prep*. These are the inputs to the model and the dictionary of preparatory arguments, respectively.
- The function *get_architecture()* should return a list of model output layers.
Feel free to look at the existing architecture files for inspiration.

### tutorial
This is a space designed for users completely new to machine learning. The included notebook breaks down the machine learning process into basic steps using the MNIST dataset. Users that are learning are encouraged to run each cell individually to get an idea for what is accomplished in each step.

### config.py
Used by [trainer.py](#trainerpy). Contains all of the different training options that may change between models. Feel free to edit the options and experiment with the different outcomes.

### loss_grapher.py
Used by [trainer.py](#trainerpy). Creates graphs of loss over epochs for all trained models. Can be called as a standalone script with the following command:
```bash
./loss_grapher.py [MODEL_NAME ...]
```

### model.py
Used by [trainer.py](#trainerpy). Contains a single function, *get_compiled_model()*, whose only responsibility is to return a TensorFlow model based on the provided model architecture/design that has been compiled.

### submit.py
This is the entry point for the entire project. This script is responsible for creating the submission file and all necessary directories to run the training script on the computing cluster.
There are several command-line arguments that either can or must be supplied. For a complete list and more information, run the script with the help flag, as shown below:
```bash
./submit.py -h
```

### trainer.py
Invoked by [submit.py](#submitpy). The trainer script is responsible for preparing the training/assessment datasets, creating/loading a model, training the model, and assessing it on the entire assessment dataset. Additionally, the training script will call upon [loss_grapher.py](#loss_grapherpy) to generate graphs for loss during training.
<table align="center">
  <tr><td>
    <p align="center">
      <b>NOTE</b><br>
      While it is possible, it is discouraged to run <b>trainer.py</b> directly as an executable.<br>
      For debugging off the cluster, simply run <b>submit.py</b> with the <b>-t</b> flag.
    </p>
  </td></tr>
</table>

### utils.py
Used by [trainer.py](#trainerpy) and all [assessment notebooks](#assessment-notebooks). Contains many functions that are useful across different parts of the project. It is *not* recommended to edit this file unless you know what you are doing.


## Assessment Notebooks
Assessment of models is done using interactive notebooks. The current setup allows for any combination of models of the appropriate output (composition, energy, etc.) to be assessed together.

To assess your models, look for the variable **MODEL_NAMES_AND_NUCLEI**. Each key of the dictionary should be the name of a model you wish to assess and its corresponding value should be the nuclei that you wish to assess on, as a string.

We currently have the following assessment notebooks:
- energy.ipynb
- composition.ipynb
- direction.ipynb


## Configuring SSH
<table align="center">
  <tr><td>
    <p align="center">
      :warning:<b>WARNING</b>:warning:<br>
      Cobalt has 8 nodes to choose from, 1-8. It is VERY important that you choose one of the latter four nodes, 5-8.<br>
      This is because the former nodes use an older CPU architecture that is incompatable<br>
      with our machine learning library, <a target="_blank" rel="noopener noreferrer" href="https://www.tensorflow.org/versions/r2.14/api_docs">TensorFlow</a>.
    </p>
  </td></tr>
</table>

New users are recommended to take the time to edit the config file in their .ssh. It is also highly recommended to set up an authentication key. This avoids the need to enter your password each time you log in. If you are unfamiliar with how to do that, [here](https://www.ssh.com/academy/ssh/keygen) is a link to help get you started.

Below is an example configuration file, complete with entries for an authentication key.

```
# ~/.ssh/config:

# ICECUBE PUBLIC
Host pub
  HostName pub.icecube.wisc.edu
  User jdoe

# COBALT
# Note: this syntax will allow you to let IceCube decide which machine 
# you log in to ("ssh cobalt") or choose a specific one (e.g., "ssh cobalt-11")
Host cobalt*
  User jdoe
  ProxyCommand ssh pub nc %h %p

# SUBMITTER
Host submit*
  HostName npx-submitter
  User jdoe
  ProxyCommand ssh pub nc %h %p
```
