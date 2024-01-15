---
title: Install SciPy on Windows
slug: install-scipy-on-windows
author: Haozhe Xie
type: post
date: 2017-03-04T11:40:51+00:00
readingTime: 5
categories:
  - Programming
tags:
  - Python
  - SciPy
---

In this tutorial, you will be setting up a numerical Python development environment for Windows 10. As you might have already realized, Python is rather simple to set up on a Linux/macOS box but as with many open source-based projects getting up and running on Windows is never trivial.

Good solutions for Windows are [Enthought Canopy][1]{.reference.external}, [Anaconda][2]{.reference.external} (which both provide binary installers for Windows, OS X, and Linux), and Python (x, y). Both of these packages include Python, NumPy, and many additional packages. However, you can still install these packages manually.

### Prerequisites

Before you start, I assume that you have installed Python with `pip` on your Windows correctly. You need to download the following packages:

  * [Microsoft Visual C++ Compiler for Python 2.7](https://www.microsoft.com/en-sg/download/details.aspx?id=44266)
  * [Source Code of Numerical Python (NumPy)](https://sourceforge.net/projects/numpy/files/NumPy/1.11.2/numpy-1.11.2.zip)
  * [Source Code of Scientific Library for Python (SciPy)](https://sourceforge.net/projects/scipy/files/scipy/0.16.1/)

### Install Visual C++ Compiler Package for Python

First of all, we need to install Microsoft Visual C++ Compiler Package for Python 2.7. If you're using Python 3, according to [StackOverflow][3], there's no package called Microsoft Visual C++ Compiler Package for Python 3. You need to install Visual Studio Community 2015 or compile the source code of Python.

![Visual-C-for-Python-Installtion][4] 

### Install NumPy

After you download the source code of NumPy, please run the following command to install it:

```bash
python setup.py install
```

![NumPy-Installation][5] 

### Install SciPy

You can install SciPy easily by running the executable file:

![SciPy-Installation][6] 

### Test Your Installation

After you finish installation, you can test them in Python's interactive shell:

```python
import numpy
import scipy
```

You can also install other packages normally using `pip`:

```bash
pip install scikit-learn
```

![Test-Installation][7]

 [1]: https://www.enthought.com/products/canopy/
 [2]: http://continuum.io/downloads.html
 [3]: http://stackoverflow.com/questions/29909330/microsoft-visual-c-compiler-for-python-3-4/32824219
 [4]: /2017/03/Visual-C-for-Python-Installtion.png
 [5]: /2017/03/NumPy-Installation.png
 [6]: /2017/03/SciPy-Installation.png
 [7]: /2017/03/Test-Installation.png