# **Ubuntu configurations**

This is a compilation of some useful configurations and extensions for Ubuntu and bash terminal.

## Bash terminal configurations

To shorten the file address displayed when the terminal is opened, just make a change to the **bashrc** file. To access this file the following command is used:

```text
nano ~/.bashrc
```
Then add the following to the end of the file:

```text
export PS1='\[\e[0m\][\[\e[0;2;38;5;36m\]\h\[\e[0m\]|\[\e[0;2;38;5;38m\]\W\[\e[0m\]]\[\e[0m\]\$ \[\e[0m\]'
```

This script was just an example, you can create your own scripts with some generator like https://scriptim.github.io/bash-prompt-generator/. To finish you just have to save the changes and use the following command to see the changes:

```text
source ~/.bashrc
```

## Extensions

### clang

```text
sudo apt-get install clang
```

### cpplint

```text
sudo apt-get install python3-pip
pip3 install cpplint
```

### doxygen

```text
sudo apt install doxygen
```

### git

```text
sudo apt-get install git
```

### kcachegrind

```text
sudo apt-get install kcachegrind
```

### openmpi

```text
sudo apt install openmpi-bin
```

### valgrind

```text
sudo apt install valgrind
```

### vscode

```text
sudo snap install --classic code
```