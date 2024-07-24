## How to Use the Project
This project is designed to use IceCube computing resources for training models. To gain access to the computing cluster, you must be sure that you are on a *submitter* node. To access a submitter node from a *cobalt* node, you may use the following command:
```bash
ssh submit
```
If you have [configured your SSH](#configuring-ssh) as given by this guide, you may access a submitter node directly from your home terminal with the same command.

Your entry point to this program is going to be **submit.py**. This program is meant to be called from the command line.\
To learn more about this program, you may print its help page by running it with the **-h** flag.
```bash
./submit.py -h
```
<table align="center">
  <tr><td>
    <p align="center">
      <b>NOTE</b><br>
      While it is possible, it is discouraged to run <b>trainer.py</b> directly as an executable.<br>
      For debugging off the cluster, simply run <b>submit.py</b> with the <b>-t</b> flag.
    </p>
  </td></tr>
</table>


## Project Infrastructure
The model architecture that gets used is stored in **model.py**, and the configuration options for a model are stored in **config.py**.\
You are free to edit these files to test different model architectures and configurations.

Both **submit.py** and **trainer.py** offer the full range of features available with this project without any necessary modifications.\
As new functionality is added to the project, the scripts will need to be updated.\
For first-time users, it is encouraged to spend some time experimenting with existing functionality.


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
