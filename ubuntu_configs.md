# **Ubuntu configurations**

This is a compilation of some useful configurations and extensions for Ubuntu and bash terminal.

## Bash terminal configurations

To shorten the file address displayed when the terminal is opened, just make a change to the **bashrc** file. To access this file the following command is used:

```text
nano ~/.bashrc
```
Then add the following to the end of the file:

```text
export PS1='[\[\033[01;32m\]\h\[\033[00m\]:\[\033[01;36m\]\W\[\033[00m\]]\$ '

```

And to finish you just have to save the changes and restart the terminal.

## Extensions

* **clang**: sudo apt install clang
* **cpplint**: sudo apt install python3-pip; pip3 install cpplint
* **kcachegrind**: sudo apt-get install kcachegrind
* **valgrind**: sudo apt install valgrind
* **vscode**: sudo snap install --classic code