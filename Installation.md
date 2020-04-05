The package can be installed as usual:

```bash
python3 -m pip install safrs
```

To run the [examples](https://github.com/thomaxxl/safrs/tree/master/examples), you should clone the repository and install the dependencies (from the examples/requirements.txt), for example with virtualenv:

```bash
virtualenv safrs_test
source safrs_test/bin/activate
git clone https://github.com/thomaxxl/safrs
cd safrs
pip3 install -r examples/requirements.txt
```

then you can run the examples like this:

```bash
PYTHONPATH=. python3 examples/demo_pythonanywhere_com.py 192.168.1.16
```
