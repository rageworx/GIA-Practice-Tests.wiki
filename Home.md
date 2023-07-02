# How to do ?

## Install Homebrew if you don't have,

If you don't have, see [here](https://docs.brew.sh/Installation).

## Install Python 3

Install by `brew install python`

### Notice: Dependency hell !

Python is full of dependency, it's like hell.

You need solve yourself if package incompatible issue occurred. 

Maybe you need to install `virtualenv` for solve conflicting libraries hell.

### Aliasing

Make some alias in `~/.zshrc`
```
alias python="python3"
alias pip="pip3"
```
And apply changes by `source ~/.zshrc`

## Python TK

Install by `brew install python-tk`

## Python packages

### 𝘍𝘗𝘋𝘍2

Install by `pip install fpdf`

### 𝘕𝘶𝘮𝘱𝘺

Install by `pip install hypothesis wrapt numphy`

### 𝘗𝘪𝘭𝘭𝘰𝘸
Install by `pip install pillow`

## TTF symlink.

If you have failure screen on Spatial Visualization, you need make a symlink DejavuSansMono.ttf to repo-root.

```
ln -s resources/DejavuSansMono.ttf DejavuSansMono.ttf
```

## Run a main.py

```
python main.py
```