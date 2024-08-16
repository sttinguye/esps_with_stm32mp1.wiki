# Fetching Linux kernel sources


## Setup


```
mkdir $HOME/embedded-linux-labs/kernel
```


```
cd $HOME/embedded-linux-labs/kernel
```


## Cloning the mainline Linux tree 


```
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux
```


```
cd linux
```


## Accessing stable releases


```
git remote add stable https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux
```


```
git fetch stable
```


```
git branch -a
```