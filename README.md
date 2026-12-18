# math

Small Python script that finds the area between a quadratic curve and the x-axis, and plots it.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat-square)

## What it is

A one-file maths exercise (`area.py`). Given `a`, `b`, `c` of `y = ax^2 + bx + c`, it computes the area of the region that lies below the x-axis and draws the curve with that region shaded. It is an early learning project, not a library.

## Technologies

- Python 3
- SciPy (`scipy.integrate.quad`) for numerical integration
- NumPy for the x values and `inf` limits
- Matplotlib for the plot

## What it does

- `quadratic_function(x, a, b, c)` evaluates the polynomial.
- `area_below_x_axis(a, b, c)` integrates `abs(f(x))` where `f(x) < 0` (and 0 elsewhere) from minus infinity to plus infinity, and returns the area and the integrator's error estimate.
- `plot_quadratic_with_shading(a, b, c)` plots the curve for x from -10 to 10 and shades the part under the axis.
- The coefficients are hard-coded at the bottom of the file: `a, b, c = 1, -1, -72`.

Output with those values (I ran it):

```
Area below x-axis: 818.83
Error estimate: 3.86e-06
```

Cross-check by hand: for a parabola with a > 0 and two real roots the area between curve and axis is `(b^2 - 4ac)^(3/2) / (6a^2)` = 289^1.5 / 6 = 818.83, which matches.

## How it was built

I wrote the formula as a Python function, wrapped it in SciPy's `quad`, and used `abs(f(x))` with a condition so only the negative part counts. The plot labels and some comments are in Russian (my first language for notes).

## What I learned

- Numerical integration with `scipy.integrate.quad`, including infinite limits.
- Shading regions with `fill_between(..., where=...)`.
- Checking a numeric answer against a closed-form formula.

## How it could be improved

- Take `a`, `b`, `c` from command-line arguments or `input()` instead of editing the file.
- Integrate only between the two roots (solve the quadratic) instead of using infinite limits; handle the no-real-roots and `a < 0` cases explicitly.
- Wrap the script in `if __name__ == "__main__":` so importing it does not run it and open a window.
- Add a `requirements.txt`.

## How to run

```
pip install numpy scipy matplotlib
python area.py
```

A matplotlib window opens and the area is printed in the terminal. (There is no requirements file in the repo; the packages above are what the imports need.)

## Demo

![Plot of x^2 - x - 72 with the area under the x-axis shaded](docs/media/plot.png)

The image is the real plot from `area.py`, saved to PNG by running it headless.
