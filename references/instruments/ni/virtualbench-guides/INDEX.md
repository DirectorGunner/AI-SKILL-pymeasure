# Toggle a VirtualBench digital line

The PyMeasure `VirtualBench` driver uses [armstrap/pyvirtualbench](https://github.com/armstrap/armstrap-pyvirtualbench) to call the VirtualBench C-API. Install that wrapper and its documented NI driver dependencies, and connect your device before running this example.

Replace `VB8012-3057E1C` with your device name and select the digital line you intend to drive. Acquire the DIO module once per session, then pass the line string and an ordered list of Boolean values to `vb.dio.write`: `True` drives high and `False` drives low.

```python
from time import sleep

from pymeasure.instruments.ni import VirtualBench

line = 'dig/2'
vb = VirtualBench(device_name='VB8012-3057E1C')
try:
    vb.acquire_digital_input_output(line, reset=False)
    vb.dio.write(line, [True])
    sleep(1000)
    vb.dio.write(line, [False])
finally:
    vb.shutdown()
```

This example drives `dig/2` high, waits 1000 seconds, then drives it low. [`time.sleep`](https://docs.python.org/3/library/time.html#time.sleep) takes seconds; choose the hold duration your operation requires. The `finally` block releases the VirtualBench library if acquisition or a later operation raises an exception. It does not guarantee that the output has returned low if execution stops before the second write.

See the [PyMeasure VirtualBench API](https://pymeasure.readthedocs.io/en/stable/api/instruments/ni/virtualbench.html) for supported line strings, module methods and the distinction between releasing a session and changing an output state.
