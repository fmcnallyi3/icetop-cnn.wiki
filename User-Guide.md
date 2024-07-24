## How to Use the Project
This project is designed to use IceCube computing resources for training models. To gain access to the computing cluster, you must be sure that you are on a *submitter* node. To access a submitter node from a *cobalt* node, you may use the following command:
```bash
ssh submit
```
If you have [configured your SSH](#configuring-ssh) as given by this guide, you may access a submitter node directly from your home terminal with the same command.

Your entry point to this program is going to be [submit.py](#submitpy). This program is meant to be called from the command line.\

## Project Infrastructure
For users that have never worked on a moderately sized project before, having interactions between multiple files can be overwhelming at first. This section of the guide will describe each component.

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

### config.py
Used by [trainer.py](#trainerpy). Contains all of the different training options that may change between models. Feel free to edit the options and experiment with the different outcomes.

### model.py
Used by [trainer.py](#trainerpy). Contains a single function, *get_compiled_model()*, whose only responsibility is to return a TensorFlow model that has been compiled. You are free to edit this file to experiment with different model architectures.

### utils.py
Used by [trainer.py](#trainerpy) and all [assessment notebooks](#assessment-notebooks). Contains many functions that are useful across different parts of the project. It is *not* recommended to edit this file unless you know what you are doing.

### loss_grapher.py
Used by [trainer.py](#trainerpy). Creates graphs of loss over epochs for all trained models. Can be called as a standalone script with the following command:
```bash
./loss_grapher.py [MODEL_NAME ...]
```


## Assessment Notebooks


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
  IdentityFile ~/.ssh/id_rsa

# COBALT
Host cobalt
  HostName cobalt06.icecube.wisc.edu
  User jdoe
  IdentityFile ~/.ssh/id_rsa
  ProxyJump jdoe@pub.icecube.wisc.edu

# SUBMITTER
Host submit
  HostName submitter.icecube.wisc.edu
  User jdoe
  IdentityFile ~/.ssh/id_rsa
  ProxyJump jdoe@pub.icecube.wisc.edu
```


## Linux
If this is your first time using Linux, it is a good idea to check out some of the [most popular Linux commands](https://www.geeksforgeeks.org/basic-linux-commands/).
