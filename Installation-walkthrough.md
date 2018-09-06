To get becca installed for development there are a few steps at the command line.

```python
mkdir becca_project
cd becca_project
```

#### Meet dependencies

If you don't already have them:

```python
pip install numpy
pip install numba
pip install matplotlib
```

#### Clone the repositories

```python
git clone https://github.com/brohrer/becca.git
git clone https://github.com/brohrer/becca_test.git
git clone https://github.com/brohrer/becca_toolbox.git
git clone https://github.com/brohrer/becca_viz.git
```

#### Install them locally

Order matters here, since everything depends on `becca_toolbox` and `becca` depends on everything.

```python
pip install -e becca_toolbox
pip install -e becca_viz
pip install -e becca_test
pip install -e becca
```

And you're good to go.

###
```python
python3
>>> import becca_test.test as test
>>> test.suite()
```