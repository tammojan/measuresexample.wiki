## Convert zenith at a position to RA-DEC

```
from casacore.measures import measures
dm=measures()
dm.do_frame(dm.observatory("LOFAR"))
dm.do_frame(dm.epoch("UTC", "2016-06-28 19:54"))
dm.measure(dm.direction("AZEL","0deg","90deg"),"J2000")
```
The result is a dict with the RA (`m0`) and DEC (`m1`):
```
{'m0': {'unit': 'rad', 'value': -2.3985058444832084},
 'm1': {'unit': 'rad', 'value': 0.9246192654339855},
 'refer': 'J2000',
 'type': 'direction'}
```