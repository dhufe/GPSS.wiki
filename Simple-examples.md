## Circular shaped sources 

Circular shaped sources are very usual for planar transducers and/or speakers and so on. The full example code for booth propagation planes can be found [here](https://github.com/dhufe/GPSS/blob/master/examples/simple/2D_simple_circ_xz.py) (XZ plane) and [here](https://github.com/dhufe/GPSS/blob/master/examples/simple/2D_simple_circ_yz.py) (YZ plane). Since a circle is symmetrical, the resulting soundfield is also symmetrical and the results for the XZ and YZ plane are identical.

### Code and explanation of the highlights

At first we have to define some properties like the centre frequency $fm$, the speed of sound of our propagation media $c$.  

``` python
# centre frequency of the pulse source 
fm = 250e3
c = 343 
# spatial resolution (should be at least a fifth of the wavelength)
ds = (c/fm)/5
```
The next step is to define our caluclation area and building our two-dimensional computation grid. 

``` python
X = np.arange ( -20e-3, 20e-3, ds)
Y = np.arange ( -20e-3, 20e-3, ds)
Z = np.arange ( 0, 200e-3, ds )

# build mesh
Xmesh, Zmesh = np.meshgrid(X , Z )
Ymesh = np.zeros ( Xmesh.shape )

# resulting pressure field
p = np.zeros ( shape=Ymesh.shape, dtype=np.double )
```

Since we want to build a circular shaped source, we can use the built-in funcion _BuildCircularSource_, which only requires the radius and our defined spatial resolution. The code below defines a radius of 10 mm and weidghts each calclation element.

``` python
# build acoustical source 
Xs, Ys, Zs = GPSS.BuildCircularSource(ds, 10e-3 )
# amplitude weighting 
I0 = 1 / Xs.size 
# Calculating the resulting two-dimensional complex field
Is = np.ones ( Xs.shape ) * I0
```

Every computation element has the same phase dependecy, it's just a field of zeros. 

``` python 
# Phase shifting of each simulation source is zero
Phs = np.zeros ( Xs.shape )
```
So we are ready to run the calculation.

``` python 
# run the calculation
p = GPSS.run_calc_2d(Xs, Ys, Zs, Phs, fm, Xmesh, Ymesh, Zmesh, Is )
```

### Results

[[https://github.com/dhufe/GPSS/blob/master/images/exam_circular_shaped_XZ.png|alt='Resulting image']]

## Rectangular shaped sources 

### Code and explanation of the highlights

### Results

[[https://github.com/dhufe/GPSS/blob/master/images/exam_rectangular_shaped_XZ.png|alt='Resulting image XZ']]

[[https://github.com/dhufe/GPSS/blob/master/images/exam_rectangular_shaped_YZ.png|alt='Resulting image YZ']]


## Rectangular shaped and spherical curved sources 

### Code and explanation of the highlights

### Results

[[https://github.com/dhufe/GPSS/blob/master/images/exam_circular_shaped_spherical_curved_XZ.png|alt='Resulting image']]