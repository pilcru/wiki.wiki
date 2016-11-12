##Warning
Running numpy natively in Grasshopper is quite tricky. The only things that works currently is to use the packages from Enthought built for IronPython 32 bits. That means you have to run a 32 bit version of Rhino, which can slow down some Rhino/Grasshopper operations quite significantly (mostly surfaces joins/intersects, and potentially anything that you repeat a sufficient number of times). numpy itself will be a lot slower than the classic version, because Enthought ported the original C/Fortran code to C# -- this can be problematic if your code relies on inverting large matrices or creates a lot of objects.

Scipy suffers from the same limitations. On top of that, the only packages available are: constants, fftpack, integrate, linalg, misc, ndimage, ODR, optimize, signal, special and stats. Enthought will not port more packages to IronPython. See also the list of known bugs in the [release notes](https://store.enthought.com/repo/.iron/NumPySciPyforDotNet.pdf), some of which include large numerical errors in scipy, without warning.

Things might change with the next major release of Rhino, if something better than IronPython is used, but not before that.

**To use Python in GH, you need [ghpython](http://www.food4rhino.com/project/ghpython?ufh). Rhino has python out of the box.**

##Installation
If you still want to do that, this is how I did it: (it's mostly adapted from https://stevebaer.wordpress.com/2011/06/27/numpy-and-scipy-in-rhinopython/)

1. Install IronPython 2.7.5 from https://github.com/IronLanguages/main/releases/tag/ipy-2.7.5 -- the newer versions break Rhino
2. Register with [Enthought](https://store.enthought.com/accounts/login/), and login
3. Download to some folder ironpkg-1.0.0-1.egg, numpy-2.0.0-1.egg and scipy-1.0.0-2.egg from their [repo](https://store.enthought.com/repo/.iron/eggs/) -- if you are not logged in it will say "page not found"
4. Download [IronPython_numpy_scipy.py](https://github.mit.edu/gist/pcuvil/0b06fbb1b9ff263b7baf#file-ironpython_numpy_scipy-py) (right-click on "raw", top-right corner, and "Save as") to the same folder
5. Open a command line in that folder. (Open the start menu, type `cmd.exe` and press enter. Then in the command, type something like `cd %HOMEPATH%/Downloads`, if you downloaded to your Downloads folder.) On Windows 10, you need an administrative command line: type `cmd.exe` in the start menu, right-click and select `Run as administrator`.
6. Run the command

    `"C:\Program Files (x86)\IronPython 2.7\ipy.exe" IronPython_numpy_scipy.py`

7. In Rhino 32 bit, run `_EditPythonScript`, go to Tools/Options, and:
    1. in the "Files" tab, add `C:\Program Files (x86)\IronPython 2.7\DLLs` and `C:\Program Files (x86)\IronPython 2.7\Lib\site-packages` to the search paths
    2. in the "Script Engine" tab, activate the "frames enabled" option
8. In a python script in Rhino or Grasshopper, this should work now:
```python
import clr
clr.AddReference("mtrand")
import numpy as np

print np.eye(3)
```

**The "mtrand" reference is needed in all your scripts that import numpy.**

##Other ways out of this
It's a bit complicated, but that's the only way that's certain to work. If you need to be able to use a faster numpy (i.e. in Python, not IronPython) or Rhino 64 bit, I have had some success recently by linking together a regular python instance on my computer with an IronPython server run by Rhino. The regular python can run numpy/scipy normally, and calls IronPython/Rhino to get access to all the python functions available in Rhino. The problem with that is that it's not interactive (Rhino is locked by the IronPython server), so you can only run automated scripts. In theory, you should be able to do it the other way around, by calling an external python server with numpy from IronPython/Rhino (so that Rhino is interactive again), but I've never done it. Let me know if you'd like to try that, I will send you what I have so far.

The other way out of numpy in GH is to use C#, and their Math.NET library. Renaud is doing that, but I have no idea how good/bad it is, and if it works in the scripting component in GH or if you need to build compiled components.